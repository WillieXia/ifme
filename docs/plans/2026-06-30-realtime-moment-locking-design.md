# Real-Time Collaborative Moment Editing with Locking — Design

**Date:** 2026-06-30
**Status:** Validated (brainstorming complete); pre-implementation
**Repo:** ifme (Rails 7 + react_on_rails + Pusher)

## Goal

Allow a Moment to be edited collaboratively by more than one user, while
guaranteeing only one person edits at a time. When an editor clicks **Edit**,
they acquire an exclusive lock; observers viewing the Moment see, in real time,
that it is "being edited right now" and cannot edit until the lock is released.

## Requirements (decisions from brainstorming)

- **Who can edit (Q2 → B):** Owner opt-in per Moment via a new `collaborative`
  boolean (mirrors the existing `comment` boolean). When enabled, the owner **and
  any user in the Moment's `viewers` array** may edit. When disabled, behavior is
  identical to today (owner-only, no lock UI). The serialized `viewers` array is
  **kept** — no ACL join-table refactor.
- **Lock release (Q3 → C, corrected — NO time-based expiry):** A lock is released
  only by:
  1. **The original editor** — via Save, Cancel, or an explicit release from any
     of their own sessions/tabs/devices (release is keyed on user id, not session).
  2. **The Moment owner** — via a "Break lock" override.
  There is **no automatic/TTL expiry** and **no other viewer can steal** a lock.
- **Realtime transport (Approach 1):** Reuse the existing **Pusher** integration
  with a **presence channel** per Moment. The database is the source of truth;
  Pusher events are only nudges to update observer UIs.

### Accepted consequence

With no TTL, if the original editor abandons the lock (e.g., closes their laptop)
**and** the owner never clicks Break lock, the Moment stays locked to other
collaborators indefinitely. If the **owner** is the one who abandoned the lock,
only they can clear it (from another login). This is intentional per the chosen
rule.

## Architecture

### 1. Data model & migrations

Lock state lives on the `moments` table (one editor at a time ⇒ no separate
table). Migration adds:

- `collaborative` — `boolean, null: false, default: false` — owner opt-in flag.
- `locked_by_id` — `bigint, null: true`, FK → `users`, indexed — current lock holder (null = unlocked).
- `locked_at` — `datetime, null: true` — when the lock was taken. **Informational only** ("editing since 3:42pm"); not used for expiry.

New `Moment` methods:

- `editable_by?(user)` → `owned_by?(user) || (collaborative? && viewer?(user))`.
  Single authority for "may this person edit at all"; reuses `viewer?` from the
  `Viewer` concern. Replaces the current owner-only check in `#edit`/`#update`.
- `locked?` → `locked_by_id.present?` (no staleness concept).
- `locked_by` → `User.find_by(id: locked_by_id)`.
- `lock_for!(user)` / `release_lock!` → set/clear the columns (atomic; see §5).

Unchanged: serialized `viewers` array, `destroy_viewer`, ally-removal cleanup,
CSV export.

### 2. Server-side lock lifecycle

Routes (member block under `resources :moments`):

```ruby
resources :moments do
  member do
    post   :lock          # acquire (the "Edit" click)
    delete :lock          # release (Save/Cancel/explicit) — original editor
    post   :break_lock    # owner override
    get    :lock_status   # initial state + polling fallback
  end
end
```

`MomentLock` service (`app/services/moment_lock.rb`) holds the logic; controller
stays thin:

- `acquire(moment, user)` → authorize `editable_by?`, then atomically claim
  (see §5). Returns `:acquired` / `:reacquired` (same user) / `:already_locked`.
- `release(moment, user)` → clears only if `locked_by_id == user.id`.
- `break!(moment, owner)` → owner-only forced clear.

Controller actions (each triggers the matching Pusher event on success):

- `#lock` → `MomentLock.acquire`; on `:already_locked` render **409** with
  `{ locked_by, locked_at }`.
- `#unlock` (DELETE) → release; broadcast `lock_released`.
- `#break_lock` → guard `@moment.owned_by?(current_user)`; broadcast
  `lock_released { broken: true }`.
- `#lock_status` → current lock JSON.

Enforcement (server is the source of truth, not button state):

- `#edit` → redirect to show with a flash if `locked?` by someone else.
- `#update` → re-check `editable_by?` **and** `locked_by_id == current_user.id`;
  otherwise **409**, reject the save. On successful save, release the lock.

### 3. Real-time wiring (Pusher presence)

- **Channel:** `presence-moment-<moment.id>`. Owner + viewers on the show page
  subscribe; presence roster also gives "who's here" for free.
- **Extend `PusherController#auth`** — presence channels require `channel_data`,
  which the current action does not send. Add a branch:

  ```ruby
  if params[:channel_name].start_with?('presence-moment-')
    moment = Moment.friendly.find(id_from(params[:channel_name]))
    head :forbidden and return unless moment.viewer?(current_user) || moment.owned_by?(current_user)
    response = Pusher.authenticate(params[:channel_name], params[:socket_id],
                 user_id: current_user.id.to_s,
                 user_info: { name: current_user.name })
    render json: response
  else
    # existing private-channel path unchanged
  end
  ```

  This both authorizes the channel and prevents presence leaking to non-viewers.
- **Events** (server → `presence-moment-<id>`):
  - `lock_acquired` → `{ locked_by_id, locked_by_name, locked_at }`
  - `lock_released` → `{ broken: bool }`
  Uses the existing `Pusher[channel].trigger(event, payload)` mechanism.
- **Client construction:** add `authEndpoint: '/pusher/auth'` + CSRF header to
  `Utils.getPusher()` options so presence/private subscribes authenticate.
- **Authoritative vs live:** on subscribe, client calls `GET /lock_status` once
  for correct initial state; a low-frequency poll (~20s) is a fallback if Pusher
  is down. (Note: with no TTL, the banner only flips to "unlocked" on an actual
  release/break event, never on a timer.)

### 4. Frontend (React on show + edit pages)

Editing spans two server-rendered pages (show → `/moments/:id/edit`), so the lock
lives across both.

**Show page — new `MomentLock` widget** (registered in
`startup/registration.js`, mounted from `show.html.erb`, replaces the owner-only
edit link in `StoryActions`):

- On mount: subscribe to `presence-moment-<id>` + one `GET /lock_status`.
- Three live states:
  - Unlocked & `editable_by?` → **Edit** button.
  - Locked by someone else → banner "{name} is editing this moment right now";
    owner also sees **Break lock**.
  - Locked by you → "You're editing this in another tab" + Resume/Release.
- `bind('lock_acquired' | 'lock_released')` updates the banner instantly.
- **Edit click** POSTs `/moments/:id/lock` via `fetchWrapper`; on 200 → navigate
  to edit page; on 409 → Toast "being edited by {name}" and stay.

**Edit page — `MomentEditGuard`:**

- Subscribes to the presence channel; on `lock_released { broken: true }` (or lock
  otherwise lost) → disable the `Form`, Toast "your editing access was ended",
  route back to show.
- **Cancel** → `DELETE /lock` then navigate back.
- **Save** → existing `Form` POST to `#update`; server releases lock on success.
- **Tab close / navigate away** → `beforeunload` fires
  `navigator.sendBeacon` best-effort release. **Not relied upon** (a missed beacon
  simply means the lock persists until editor/owner clears it — per the chosen
  model).

Reuses `fetchWrapper`, `Utils.getPusher`, `Toast`, i18n patterns — no new libs.

### 5. Edge cases & failure handling

- **Acquire race (two Edit clicks at once):** single conditional UPDATE, not
  read-then-write:

  ```ruby
  rows = Moment.where(id: moment.id)
               .where('locked_by_id IS NULL OR locked_by_id = ?', user.id)
               .update_all(locked_by_id: user.id, locked_at: Time.current)
  # rows == 1 → acquired/re-acquired ; rows == 0 → someone else holds it → 409
  ```

  The DB row lock serializes concurrent requests; exactly one wins.
- **Abandoned lock:** persists until the **original editor** releases (from any of
  their sessions) or the **owner** breaks it. No timer. `beforeunload` beacon is a
  convenience only.
- **Update after lock lost:** `#update` re-checks holder; if the owner broke the
  lock or permissions changed, save is rejected with 409 (no silent overwrite).
- **Pusher down / missed event:** DB authoritative; `GET /lock_status` on mount +
  ~20s poll self-correct the banner. Banner never flips on a timer, only on real
  release/break.
- **Permission change mid-edit:** if owner disables `collaborative` or removes the
  editor from `viewers`, `#update`'s `editable_by?` re-check rejects the save.
- **Non-collaborative Moments:** entirely inert — no channel, no lock UI,
  identical to today.

### 6. Testing

Matches the repo's stack (RSpec + FactoryBot; Jest + Flow; CI runs both).

- **Model specs:** `editable_by?` truth table (owner / viewer+collaborative /
  viewer+non-collaborative / stranger); `locked?` toggling.
- **Service specs (`moment_lock_spec`):** `acquire` → `:acquired` /
  `:already_locked` / `:reacquired`; **the race test** (two acquires, exactly one
  gets `rows == 1`); `release` only when caller holds it; `break!` owner-only.
- **Request specs:** `POST /lock` 200 vs 409; `#update` 409 when caller no longer
  holds the lock / after `collaborative` toggled off / viewer removed;
  `#break_lock` forbidden for non-owner; `PusherController#auth` for
  `presence-moment-*` → 403 for non-viewer, includes `channel_data` for a viewer
  (**stub Pusher** — no live calls in CI).
- **Frontend (Jest):** `MomentLock` renders each state; simulate bound
  `lock_acquired`/`lock_released` → banner flips, owner-override kicks editor to
  read-only (**mock `Utils.getPusher()`**); Edit-click branches 200 vs 409.
- **Manual/integration:** two browser sessions on a shared collaborative Moment —
  live banner, block, break-lock, tab-close release.

## Key decisions log

| # | Decision | Choice | Why |
|---|----------|--------|-----|
| Q1 | Editing model | Real collaborative (owner + others) | Feature requires multiple potential editors |
| Q2 | Edit eligibility | Owner opt-in `collaborative` flag; all viewers when on | Keeps `viewers` array; mirrors existing `comment` boolean; small blast radius |
| Q3 | Lock release | Original editor **or** owner only; **no TTL/auto-expiry** | User's explicit rule; simplest predictable ownership of the lock |
| Approach | Realtime transport | Pusher presence channel + DB lock columns | Pusher already wired; DB authoritative; smallest new surface |

## Out of scope (YAGNI)

- Operational-transform / CRDT concurrent co-editing (this is a single-writer lock).
- Heartbeat presence / automatic stale-lock expiry (explicitly declined).
- Per-viewer view-vs-edit ACLs (would require replacing the `viewers` array).
- ActionCable (Pusher reused instead).
