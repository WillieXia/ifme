# Real-Time Collaborative Moment Editing with Locking — Design (v2)

**Date:** 2026-07-01
**Status:** Revised after review-1 (NEEDS_REVISION); pre-implementation
**Repo:** ifme (Rails 7 + react_on_rails + Pusher)
**Supersedes:** `2026-06-30-realtime-moment-locking-design.md`

## Changes from previous version

This revision resolves every Critical Issue from
`realtime-moment-locking-design-review-1.md`, each verified against the real
source files. Summary of what changed and why:

- **C1 — `elements_array_data` data-loss (data-loss bug).** `Moment#before_save`
  runs `elements_array_data(%w[category mood strategy])`, which scopes the tag
  lookup with `klass.where(user_id:, ...)` i.e. `self.user_id` = the **owner**
  (`app/models/concerns/common_methods.rb:24`). Meanwhile `#edit` builds the tag
  option lists from `current_user` (`app/controllers/moments_controller.rb:137-158`).
  A non-owner editor would be shown their own categories/moods/strategies, pick
  some, and have them silently dropped — or wipe the owner's tags. **Fix:**
  collaborative editing operates only on the **owner's** tag universe.
  `set_association_variables!` is changed to build option lists from
  `@moment.user` (the owner), not `current_user`, so a collaborator can only ever
  select/deselect owner-owned tags. This keeps `elements_array_data`'s
  owner-scoped write correct and makes the form and the persistence agree. See
  §1 and §Ripple effects.
- **C2 — React `Form` does a native HTML POST, so a JSON 409 is uncatchable.**
  `client/app/components/Form/index.jsx:362-368` renders
  `<form method="post" action={action}>`; `onSubmit` (238-261) only validates,
  then lets the browser do a full-page POST. `shared_update` responds with
  `format.html { redirect_to path }` / `render :edit`
  (`app/controllers/concerns/shared.rb:87-100`). **Fix:** adopt review option
  (a) — keep the native submit and enforce the lock **server-side**, redirecting
  back to `show` with a flash on conflict (mirrors the existing `#edit` guard at
  `moments_controller.rb:44`). No fetch/AJAX conversion of the moment form. See §2/§4.
- **C3 — privilege escalation via `viewers`/owner-only fields.** `moment_params`
  permits `viewers: []` (`moments_controller.rb:130-135`); once `editable_by?`
  admits a viewer to `#update`, that viewer could rewrite the viewer list,
  `resource_recommendations`, publishing, etc. **Fix:** field-level scoping —
  non-owners get a restricted permitted-params set (`name`, `why`, `fix`,
  `comment`, `category`, `mood`, `strategy`); all owner-only fields are stripped
  for non-owners in `moment_params`. See §2.
- **C4 — `collaborative` not permitted / not rendered.** Added `:collaborative` to
  `moment_params` (owner-only, per C3) and a `moment_collaborative` switch in
  `moments_form_helper.rb` (rendered owner-only). See §1/§2.
- **C5 — undefined `id_from(...)`; presence unjustified.** The v1 auth snippet
  called a nonexistent `id_from`. Also `friendly_id` uses `:slugged` but **not**
  `:finders` (`config/initializers/friendly_id.rb:43` commented, `:50` slugged).
  **Fix:** switch from a **presence** channel to a **private** channel
  `private-moment-<numeric id>` (review suggestion — the presence roster was never
  consumed for correctness). Channel-name parsing is defined explicitly; lookup
  uses numeric `Moment.find`. See §3.
- **C6 — `getPusher()`/authEndpoint/CSRF claims wrong.** `getPusher`
  (`client/app/utils/index.js:22-36`) constructs `new Pusher(key, { cluster })`
  with **no** `authEndpoint`; Pusher defaults it to `/pusher/auth` which already
  matches `config/routes.rb:144` and is how `Notifications` private channels work
  today. `PusherController` already does `protect_from_forgery except: :auth`
  (`pusher_controller.rb:5`). **Fix:** make **no** change to the shared
  `getPusher`; do not add authEndpoint or CSRF headers. Private channel auth works
  as-is. See §3/§6-note.
- **C7 — `beforeunload`/`sendBeacon` release can't send CSRF or DELETE.** **Fix:**
  drop the beacon entirely; rely on original-editor/owner release only. The
  stuck-lock consequence is restated explicitly. See §4/§5.
- **C8 — `show.html.erb` gates all edit actions on `owned_by?`.** The whole
  actions box is inside `<% if @moment.owned_by?(current_user) %>`
  (`show.html.erb:76`), so a non-owner never sees `StoryActions`. **Fix:** render
  the new lock/edit widget **outside** that owner-only block, gated on
  `editable_by?`. View restructuring specified. See §4.
- Incorporated review suggestions: private-vs-presence simplification (C5),
  `locked_by_id` on-delete / nil-holder UI handling (§1), autosave-draft caveat
  and two-tab semantics (§5).

## Goal

Allow a Moment to be edited collaboratively by more than one user, while
guaranteeing only one person edits at a time. When an editor clicks **Edit**,
they acquire an exclusive lock; observers viewing the Moment see, in real time,
that it is "being edited right now" and cannot edit until the lock is released.

## Requirements (decisions from brainstorming — unchanged)

- **Who can edit (Q2 → B):** Owner opt-in per Moment via a new `collaborative`
  boolean (mirrors the existing `comment` boolean). When enabled, the owner **and
  any user in the Moment's `viewers` array** may edit. When disabled, behavior is
  identical to today (owner-only, no lock UI). The serialized `viewers` array is
  **kept** — no ACL join-table refactor.
- **Lock release (Q3 → C, NO time-based expiry):** A lock is released only by:
  1. **The original editor** — via Save, Cancel, or an explicit release from any
     of their own sessions/tabs/devices (release is keyed on user id, not session).
  2. **The Moment owner** — via a "Break lock" override.
  There is **no automatic/TTL expiry** and **no other viewer can steal** a lock.
- **Realtime transport (Approach 1):** Reuse the existing **Pusher** integration.
  The database is the source of truth; Pusher events are only nudges to update
  observer UIs.

### Accepted consequence (stuck lock — restated, now stronger)

With no TTL **and no `beforeunload` beacon** (dropped per C7), if the original
editor navigates away without hitting Save or Cancel (closes the tab, crashes,
loses network), the Moment stays locked to other collaborators **indefinitely**
until either:

- the original editor returns and releases it (Save/Cancel/explicit Release from
  any of their sessions), or
- the **owner** clicks **Break lock**.

If the **owner** is the abandoner, only the owner (from any of their logins) can
clear it. This is intentional per the chosen rule. Because we removed the beacon,
the "tab close silently releases" convenience no longer exists — this is the
honest, predictable behavior and it means **Break lock is the primary recovery
path** and must be prominent in the owner UI (see §4).

## Architecture

### 1. Data model & migrations

Lock state lives on the `moments` table (one editor at a time ⇒ no separate
table). Migration adds:

- `collaborative` — `boolean, null: false, default: false` — owner opt-in flag.
- `locked_by_id` — `bigint, null: true`, indexed — current lock holder
  (null = unlocked).
- `locked_at` — `datetime, null: true` — when the lock was taken. **Informational
  only** ("editing since 3:42pm"); not used for expiry.

`locked_by_id` is a **plain indexed bigint, not a DB-level FK with a cascade**.
If a lock holder's account is deleted, we do not want the delete to fail or the
Moment to be force-unlocked as a side effect; instead `locked_by` resolves to nil
(see below) and the UI degrades gracefully. (Existing app columns like
`user_id` are plain integers without FK constraints, so this matches convention.)

New `Moment` methods:

- `editable_by?(user)` → `owned_by?(user) || (collaborative? && viewer?(user))`.
  Single authority for "may this person edit at all". Reuses `viewer?`
  (`app/models/concerns/viewer.rb:6-9`, accepts a User or int) and `owned_by?`
  (`moment.rb:90-92`). Replaces the current owner-only check in `#edit`/`#update`
  (`moments_controller.rb:44`).
- `locked?` → `locked_by_id.present?` (no staleness concept).
- `locked_by` → `User.find_by(id: locked_by_id)` — returns **nil** if the holder
  was deleted while the row still shows a dangling id. Callers and the UI banner
  must handle `locked? == true && locked_by == nil` (show a generic "This moment
  is being edited" / owner can still Break lock).
- `lock_for!(user)` / `release_lock!` → set/clear the columns (atomic; see §5).

Add `:collaborative` to `USER_DATA_ATTRIBUTES` (`moment.rb:30-45`) so it is
serialized/exported consistently with `comment`. **Do not** add `locked_by_id` /
`locked_at` to `USER_DATA_ATTRIBUTES` — they are transient runtime state, not
user content, and should not appear in CSV export.

Unchanged: serialized `viewers` array, `destroy_viewer`, ally-removal cleanup,
CSV export shape (aside from the new `collaborative` column).

#### Ripple effects of the C1 fix

The core C1 fix is: **collaborative editing only ever touches the owner's tags**,
which we enforce on BOTH sides so form and persistence agree:

- **Write side (unchanged code, now correct):**
  `elements_array_data` keeps `klass.where(user_id:, id: element_ids)` where
  `user_id` = the Moment's owner (`common_methods.rb:24`). This is already
  owner-scoped; we deliberately do **not** change it to `current_user`, because
  Moment tag associations belong to the owner's data namespace and a
  collaborator's private categories/moods/strategies must never be attached to
  someone else's Moment.
- **Read side (changed):** `set_association_variables!`
  (`moments_controller.rb:137-158`) currently builds `@categories`, `@moods`,
  `@strategies` from `current_user`. Change it to build them from the Moment's
  **owner** (`@moment.user`) so a collaborator sees exactly the tag set the write
  side can persist. Concretely, replace `current_user.categories.is_visible`
  with `@moment.user.categories.is_visible`, `current_user.moods.is_visible`
  with `@moment.user.moods.is_visible`, and in `associated_strategies` replace
  `current_user.strategy_ids` / `Strategy.where(user: @viewers)` logic with the
  owner's strategies. For the owner-editing-their-own-Moment case this is a
  no-op (`@moment.user == current_user`), so existing behavior is preserved.
- **`load_viewers`** (`moments_controller.rb:160-162`) builds `@viewers` from
  `current_user.allies_by_status(:accepted)` for the viewers picker. Since the
  viewers input is now **owner-only** (C3/C5), for a non-owner editor the viewers
  input is not rendered at all, so `@viewers` is only consumed for the owner
  path; no change needed beyond the form-helper gating in §2.
- **Consequence to document:** a collaborator cannot introduce a brand-new
  category/mood/strategy of their own onto the owner's Moment. Quick-create in the
  form is owner-scoped too. This is the correct and intended semantics for
  single-owner data with collaborative edit — collaborators edit the narrative
  (name/why/fix) and toggle among the owner's existing tags.

### 2. Server-side lock lifecycle & field-level authorization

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

All moment actions already run behind `if_not_signed_in`
(`application_controller.rb`), so these inherit authentication; per-Moment
**authorization** is added explicitly below.

`MomentLock` service (`app/services/moment_lock.rb`) holds the logic; controller
stays thin:

- `acquire(moment, user)` → authorize `editable_by?`, then atomically claim
  (see §5). Returns `:acquired` / `:reacquired` (same user) / `:already_locked`.
- `release(moment, user)` → clears only if `locked_by_id == user.id`.
- `break!(moment, owner)` → owner-only forced clear.

Lock endpoints (JSON — these are called from React via `fetchWrapper`, which
already sets `X-CSRF-Token`; confirmed in `utils/fetchWrapper.js`):

- `#lock` → `MomentLock.acquire`; on `:already_locked` render **409** with
  `{ locked_by_id, locked_by_name, locked_at }`. The React widget catches this
  (it is a `fetchWrapper` call, not a form submit — see §4).
- `#unlock` (DELETE `/lock`) → release; broadcast `lock_released`.
- `#break_lock` → guard `@moment.owned_by?(current_user)`; broadcast
  `lock_released { broken: true }`.
- `#lock_status` → current lock JSON (nil-safe for a deleted holder).

**Edit / Update enforcement — native form flow (C2).** Because the moment form is
a native HTML POST (`Form/index.jsx:362-368`) and `shared_update` is an HTML
redirect flow (`shared.rb:87-100`), there is **no JSON 409 the client can
catch**. So we enforce entirely server-side with redirect-and-flash, exactly like
the existing `#edit` guard:

- `#edit` (`moments_controller.rb:43-46`): replace
  `unless @moment.user_id == current_user.id` with
  `unless @moment.editable_by?(current_user)`; **additionally** redirect to `show`
  with a flash if `@moment.locked?` by someone other than `current_user`
  (`locked_by_id.present? && locked_by_id != current_user.id`). This is where the
  "you can't open the editor, X is editing" flash comes from.
- `#update` (`moments_controller.rb:56-64`): before `shared_update`, re-check
  **both** `@moment.editable_by?(current_user)` **and**
  `@moment.locked_by_id == current_user.id`. If either fails (owner broke the
  lock, permissions changed, or a stale tab tries to save), **do not save** —
  `redirect_to moment_path(@moment)` with a flash ("this moment is no longer
  available for you to edit / your editing session ended"). No 409, no silent
  overwrite, no raw error page. On successful save, release the lock
  (`MomentLock.release`) and broadcast `lock_released`.

**Field-level authorization (C3/C4/C5).** `moment_params`
(`moments_controller.rb:130-135`) is split by role so a non-owner can never mutate
owner-only fields:

```ruby
def moment_params
  permitted = OWNER_ONLY_FIELDS.dup
  permitted = COLLABORATOR_FIELDS.dup unless @moment&.owned_by?(current_user)
  params.require(:moment).permit(*permitted)
end

# owner (and #create, where current_user IS the owner): full set incl. new :collaborative
OWNER_ONLY_FIELDS = [
  :name, :why, :fix, :comment, :draft, :bookmarked,
  :resource_recommendations, :collaborative,
  { category: [], mood: [], viewers: [], strategy: [] }
].freeze

# non-owner collaborator: narrative + owner's existing tags only.
# NO viewers, NO collaborative, NO resource_recommendations, NO publishing/bookmarked.
COLLABORATOR_FIELDS = [
  :name, :why, :fix, :comment,
  { category: [], mood: [], strategy: [] }
].freeze
```

Notes:
- `:collaborative` is now permitted (C4) but **owner-only** (C3) — it lives only
  in `OWNER_ONLY_FIELDS`.
- `viewers` and `resource_recommendations` (and publishing/`bookmarked`) are
  stripped for non-owners (C5). Even though `empty_array_for :viewers`
  (`moments_concern.rb:18-22`) runs in `#update`, it only nils an attribute when
  the param is absent; with `viewers` not permitted for a collaborator, a
  collaborator's `#update` never receives it, so `empty_array_for` must **not** be
  applied to `viewers` on the collaborator path (otherwise it would erase the
  owner's viewer list). Fix: in `#update`, call
  `empty_array_for(*(@moment.owned_by?(current_user) ? %i[viewers mood strategy category] : %i[mood strategy category]))`
  so `viewers` is only emptied on the owner path.
- `#create` always uses `OWNER_ONLY_FIELDS` because the creator is the owner
  (`current_user.moments.build`, `moments_controller.rb:51`). `@moment` is nil at
  that point, so the `@moment&.owned_by?` short-circuit falls through to the owner
  set — correct.

Form helper (C4): add `moment_collaborative` mirroring `moment_comment`
(`moments_form_helper.rb:91-95`):

```ruby
def moment_collaborative
  switch_input_props('collaborative', 'moments.form.collaborative_question',
                     checked: @moment.collaborative,
                     info: t('moments.form.collaborative_info'))
end
```

Render it **owner-only** in `moment_form_inputs`
(`moments_form_helper.rb:117-132`): include `moment_collaborative` **and** the
`get_viewers_input(...)` line only when `@moment.owned_by?(current_user)` (or
`@moment.new_record?`, i.e. create). For a non-owner collaborator these inputs are
omitted from the rendered form entirely, matching the stripped params above so
there is nothing to submit. New i18n keys:
`moments.form.collaborative_question`, `moments.form.collaborative_info`.

### 3. Real-time wiring (Pusher **private** channel — C5/C6)

Switched from presence to a **private** channel. The DB is the source of truth,
`lock_status` gives initial state, and nothing consumes the presence roster for
correctness — so presence's `channel_data`/`user_info` machinery is unnecessary
complexity (review suggestion). A private channel also matches the existing
`private-<user_id>` pattern used by `widgets/Notifications/index.jsx:90`.

- **Channel:** `private-moment-<moment.id>` — **numeric** id (not slug). Owner +
  viewers on the show page subscribe.
- **Channel-name parsing (replaces the undefined `id_from`, C5):** the id is the
  substring after the `private-moment-` prefix, and it is numeric. Define it
  inline in `PusherController` — no friendly-id lookup (the app does not enable
  `:finders`, `friendly_id.rb:43`), just `Moment.find`:

  ```ruby
  MOMENT_LOCK_PREFIX = 'private-moment-'

  def auth
    channel = params[:channel_name].to_s
    if channel.start_with?(MOMENT_LOCK_PREFIX)
      return authorize_moment_lock_channel(channel)
    end
    # existing generic private-channel path unchanged:
    #   Pusher[params[:channel_name]].authenticate(params[:socket_id])
  end

  def authorize_moment_lock_channel(channel)
    moment_id = channel.delete_prefix(MOMENT_LOCK_PREFIX)  # e.g. "42"
    return head(:bad_request) unless moment_id.match?(/\A\d+\z/)
    moment = Moment.find_by(id: moment_id.to_i)
    return head(:not_found) unless moment
    unless moment.owned_by?(current_user) || moment.viewer?(current_user)
      return head(:forbidden)
    end
    # private channel: authenticate with socket_id ONLY (no channel_data)
    render json: Pusher[channel].authenticate(params[:socket_id])
  end
  ```

  This is the **same** `Pusher[channel].authenticate(socket_id)` call the current
  action already uses (`pusher_controller.rb:23`) — the review confirmed the
  `pusher` gem v1.3.3 (`Gemfile:40`) supports it — just gated by per-Moment
  authorization. Private channels take **no** `channel_data`, so there is no
  `user_id`/`user_info` shape to get wrong. This both authorizes the subscription
  and prevents lock events leaking to non-viewers.
- **Events** (server → `private-moment-<id>`), using the established broadcast
  pattern `Pusher[channel].trigger(event, payload)` (as in `comment.rb:113-114`,
  `group_notifier.rb:27-28`):
  - `lock_acquired` → `{ locked_by_id, locked_by_name, locked_at }`
  - `lock_released` → `{ broken: bool }`
- **Client construction (C6):** **no change** to `Utils.getPusher()`
  (`client/app/utils/index.js:22-36`). It already omits `authEndpoint`, and Pusher
  defaults it to `/pusher/auth`, which matches `routes.rb:144` and is exactly how
  `Notifications` private channels authenticate today. Do **not** add an
  `authEndpoint` option (redundant) and do **not** try to inject CSRF headers into
  the Pusher client (Pusher issues its own XHR and `PusherController` already does
  `protect_from_forgery except: :auth`, `pusher_controller.rb:5`). The new widget
  simply calls the shared `Utils.getPusher()` and subscribes to
  `private-moment-<id>` — no blast radius on Notifications/HeaderProfile.
- **Authoritative vs live:** on subscribe, the client calls `GET /lock_status`
  once for correct initial state; a low-frequency poll (~20s) is a fallback if
  Pusher is down. With no TTL, the banner only flips to "unlocked" on a real
  release/break event (or a poll that observes it), never on a timer.

### 4. Frontend (React on show + edit pages)

Editing spans two server-rendered pages (show → `/moments/:id/edit`), so the lock
lives across both. Both use `Utils.getPusher()` + `fetchWrapper` + `Toast` + i18n
— no new libs, no change to shared utils.

**Show page — view restructuring (C8) + new `MomentLock` widget.**
Today `show.html.erb:76` wraps the entire actions box in
`<% if @moment.owned_by?(current_user) %>`, so a non-owner never sees
`StoryActions` at all. Restructure:

- Move the lock/edit affordance **out** of the owner-only block into a new block
  gated on `@moment.editable_by?(current_user)`:

  ```erb
  <% if @moment.collaborative? && @moment.editable_by?(current_user) %>
    <div class="gridItemBoxDark smallMarginTop">
      <%= react_component('MomentLock', props: {
        momentId: @moment.id,
        channel: "private-moment-#{@moment.id}",
        isOwner: @moment.owned_by?(current_user),
        editPath: edit_moment_path(@moment)
      }) %>
    </div>
  <% end %>
  ```

- The existing owner-only actions box (`show.html.erb:76-106`) stays for the
  owner's Delete / secret-share / viewers list. For collaborative moments, the
  owner's **Edit** affordance is served by `MomentLock` (which also renders Break
  lock); to avoid a duplicate Edit link, remove/hide the `edit:` action from the
  owner's `StoryActions` when `@moment.collaborative?` (the owner edits via the
  lock widget). For non-collaborative moments nothing changes — the owner sees the
  classic `StoryActions` edit link and no widget renders.

`MomentLock` widget behavior (registered in `startup/registration.js`, mounted
from `show.html.erb`):

- On mount: `Utils.getPusher()`, `subscribe('private-moment-<id>')`, and one
  `GET /lock_status` for authoritative initial state.
- Three live states:
  - Unlocked & eligible → **Edit** button.
  - Locked by someone else → banner "{name} is editing this moment right now"
    (falls back to a generic "being edited" if `locked_by` is nil due to a deleted
    holder); the **owner also sees Break lock**.
  - Locked by you → "You're editing this in another tab" + Resume / Release.
- `bind('lock_acquired' | 'lock_released')` updates the banner instantly.
- **Edit click** POSTs `/moments/:id/lock` via `fetchWrapper` (this IS a JSON
  call, so 409 is catchable here — unlike the form save): on 200 → navigate to
  `editPath`; on 409 → `Toast` "being edited by {name}" and stay on show.

**Edit page — `MomentEditGuard`** (thin wrapper mounted alongside the existing
`Form` in `edit.html.erb`; the `Form` itself is unchanged and still does its
native POST):

- Subscribes to `private-moment-<id>`; on `lock_released { broken: true }` (owner
  broke the lock) or any loss of the lock → disable/overlay the form, `Toast`
  "your editing access was ended", route back to show.
- **Cancel** → `DELETE /moments/:id/lock` via `fetchWrapper`, then navigate back.
- **Save** → the existing `Form` native POST to `#update`. The server releases the
  lock on successful save and broadcasts `lock_released` (§2). No client-side 409
  handling on save (C2) — if the lock was lost, `#update` redirects to show with a
  flash instead of saving.
- **No `beforeunload` / `sendBeacon`** (C7). We do not attempt a best-effort
  release on tab close: `sendBeacon` can only issue a header-less POST, so it
  cannot set `X-CSRF-Token` or use the `DELETE` verb, and would always fail
  silently against `delete :lock`. Rather than add a CSRF-exempt beacon endpoint
  (extra attack surface for a convenience we explicitly de-scoped), we drop it.
  Consequence: closing the tab mid-edit leaves the lock held until the editor
  returns and releases or the owner Breaks it (see Accepted consequence). This is
  called out to the user in the widget copy ("Others can't edit until you Save,
  Cancel, or Release — or the owner breaks the lock").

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
  their sessions) or the **owner** breaks it. No timer, **no beacon** (C7). Break
  lock is the recovery path.
- **Update after lock lost / stale tab (C2):** `#update` re-checks holder +
  `editable_by?`; if the owner broke the lock, permissions changed, or a stale
  second tab (same user still holds a valid user-id lock) submits after the lock
  moved, the save is rejected via **redirect-to-show + flash**, not a 409 page and
  never a silent overwrite.
- **Deleted lock holder (review nit):** `locked?` may be true while `locked_by` is
  nil. UI shows a generic "being edited" banner; owner can still Break lock;
  `lock_status` JSON returns `locked_by_name: null` — the widget handles nil.
- **Pusher down / missed event:** DB authoritative; `GET /lock_status` on mount +
  ~20s poll self-correct the banner. Banner never flips on a timer, only on real
  release/break/poll.
- **Permission change mid-edit:** if the owner disables `collaborative` or removes
  the editor from `viewers`, `#update`'s `editable_by?` re-check redirects the save
  to show with a flash (no partial write).
- **C1 tag scoping mid-edit:** because the form and `elements_array_data` both key
  off the **owner's** tags, a collaborator can never silently drop or wipe tags —
  the selectable set is exactly the writable set.
- **Autosave draft caveat (review nit):** the `Form` has a localStorage
  autosave/restore (`Form/index.jsx:186-217`). If a collaborator is kicked to
  read-only by a Break lock, their autosaved draft can resurface on a later
  legitimate edit. `MomentEditGuard` should call the form's `clearSavedData` path
  when it disables the form on `lock_released { broken: true }` to avoid confusing
  resurfacing.
- **Two-tab same-user semantics (review nit):** the lock is keyed on user id only
  (no session/tab token). "Resume" is simply "navigate to edit again"; a stale
  second tab's Save can still succeed while that user legitimately holds the lock.
  Documented as acceptable — same-user, so no cross-user overwrite risk.
- **Non-collaborative Moments:** entirely inert — `collaborative? == false` ⇒ no
  widget renders (§4), no channel subscribe, owner-only edit exactly as today.

### 6. Testing

Matches the repo's stack (RSpec + FactoryBot; Jest + Flow; CI runs both).

- **Model specs:** `editable_by?` truth table (owner / viewer+collaborative /
  viewer+non-collaborative / stranger); `locked?` toggling; `locked_by` nil when
  holder deleted.
- **Service specs (`moment_lock_spec`):** `acquire` → `:acquired` /
  `:already_locked` / `:reacquired`; **the race test** (two acquires, exactly one
  gets `rows == 1`); `release` only when caller holds it; `break!` owner-only.
- **Request specs:**
  - `POST /lock` 200 vs 409 (JSON).
  - `#edit` redirects with flash when locked by another / when not
    `editable_by?`.
  - `#update` redirects-to-show-with-flash (NOT 409 page, no save) when caller no
    longer holds the lock / after `collaborative` toggled off / viewer removed
    (C2).
  - **Param scoping (C3/C5):** non-owner `#update` with a `viewers`/`collaborative`
    /`resource_recommendations` payload → those fields **unchanged** on the record;
    owner `#update` **can** change them.
  - **C4:** owner `#update` with `collaborative: true` persists it; form renders
    the toggle for owner, omits it for non-owner.
  - **C1:** collaborator selects owner-owned tags → persisted; option lists built
    from owner not `current_user`; a collaborator's own private tag id in the
    payload is not attached (owner-scoped write).
  - `#break_lock` forbidden for non-owner; broadcasts `lock_released`.
  - `PusherController#auth` for `private-moment-*` → 403 for non-viewer, 400 for
    non-numeric suffix, 404 for missing moment, authenticates for a viewer
    (**stub Pusher** — no live calls in CI).
- **Frontend (Jest):** `MomentLock` renders each state incl. nil-holder fallback;
  bound `lock_acquired`/`lock_released` flip the banner; owner-Break kicks editor
  to read-only (**mock `Utils.getPusher()`**); Edit-click branches 200 vs 409;
  `MomentEditGuard` disables form + clears autosave on `broken: true`.
- **Manual/integration:** two browser sessions on a shared collaborative Moment —
  live banner, block, break-lock; confirm tab-close leaves lock held (no beacon),
  and Break lock recovers it.

## Key decisions log

| # | Decision | Choice | Why |
|---|----------|--------|-----|
| Q1 | Editing model | Real collaborative (owner + others) | Feature requires multiple potential editors |
| Q2 | Edit eligibility | Owner opt-in `collaborative` flag; all viewers when on | Keeps `viewers` array; mirrors existing `comment` boolean; small blast radius |
| Q3 | Lock release | Original editor **or** owner only; **no TTL/auto-expiry** | User's explicit rule; simplest predictable ownership of the lock |
| C1 | Tag scoping for non-owner edit | Both form and `elements_array_data` key off **owner's** tags (change `set_association_variables!` to `@moment.user`) | Makes selectable set == writable set; prevents silent drop/wipe of owner tags |
| C2 | Save-conflict handling | Native form submit + **server-side redirect-to-show + flash** on lost lock | `Form` does native POST; JSON 409 uncatchable client-side; simplest honest fix |
| C3/C5 | Field-level authorization | Non-owner restricted permitted-params (`OWNER_ONLY_FIELDS` vs `COLLABORATOR_FIELDS`) | Prevents privilege escalation via `viewers`/`collaborative`/publishing |
| C4 | `collaborative` plumbing | Permit (owner-only) + owner-only form switch | Opt-in flag must be saveable and rendered |
| C5 | Realtime channel | **Private** `private-moment-<numeric id>` (not presence); explicit prefix parsing, `Moment.find` | Presence roster unused; private matches existing pattern; removes `id_from`/`channel_data` complexity |
| C6 | Pusher client | **No change** to `getPusher`; rely on default `authEndpoint`; no CSRF injection | authEndpoint already defaults to `/pusher/auth`; `auth` is CSRF-exempt; avoid blast radius |
| C7 | Tab-close release | **Drop** `beforeunload`/`sendBeacon` | Can't send CSRF/DELETE; keeps model honest; Break lock is recovery |
| C8 | Show-page surfacing | Render lock widget **outside** the owner-only block, gated on `editable_by?` | Non-owner collaborators must see the widget |

## Out of scope (YAGNI)

- Operational-transform / CRDT concurrent co-editing (this is a single-writer lock).
- Heartbeat presence / automatic stale-lock expiry (explicitly declined).
- Live viewer roster ("who's here") — the reason presence is not needed (C5).
- Per-viewer view-vs-edit ACLs (would require replacing the `viewers` array).
- Collaborators creating brand-new tags on the owner's Moment (owner-scoped by C1).
- Converting the moment `Form` to fetch/AJAX submit (rejected in favor of C2's
  server-side redirect).
- ActionCable (Pusher reused instead).
