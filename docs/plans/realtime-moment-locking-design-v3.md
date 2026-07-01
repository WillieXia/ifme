# Real-Time Collaborative Moment Editing with Locking — Design (v3)

**Date:** 2026-07-01
**Status:** Revised after review-2 (APPROVED); narrowed collaborator scope; pre-implementation
**Repo:** ifme (Rails 7 + react_on_rails + Pusher)
**Supersedes:** `realtime-moment-locking-design-final.md` (v2)

## Changes from previous version (v3)

This revision **narrows the non-owner collaborator's editable set** and, in doing
so, closes a subtle data-wipe hazard that the narrowing itself would otherwise
introduce. Every claim below was re-verified against the current source.

- **Narrowed collaborator scope.** A non-owner collaborator may now edit **only**:
  `name`, `why`, `fix` (narrative text), and `strategy` — where `strategy` is a
  **toggle of the owner's existing strategies only** (no creating new strategies).
  A collaborator may **NOT** edit `category` (moods/tags), `mood`, `viewers`,
  `collaborative`, `comment`, publishing/`published_at`, `bookmarked`,
  `resource_recommendations`, or secret share. All of those are owner-only. The
  owner still edits everything, exactly as today. Non-collaborative moments are
  unchanged.
- **This removes `:comment`, `category`, and `mood` from v2's
  `COLLABORATOR_FIELDS`.** v2 let collaborators edit comment/category/mood; v3
  does not. `COLLABORATOR_FIELDS` is now `[:name, :why, :fix, { strategy: [] }]`.
- **CRITICAL new guard — do not wipe the owner's categories & moods on a
  collaborator save.** Because collaborators no longer submit `category` or
  `mood`, those virtual `attr_accessor`s are `nil` on the collaborator `#update`
  path. `Moment`'s `before_save` runs
  `elements_array_data(%w[category mood strategy])`
  (`app/models/concerns/common_methods.rb:17-29`), which, when the virtual attr is
  **not** an `Array`, sets the association to `klass.none` — i.e. **erases** the
  owner's categories and moods. v3 fixes this on the collaborator path by
  pre-seeding the virtual attrs from the existing associations before save so they
  are re-persisted unchanged (see §1 / §2). `strategy` still comes from submitted
  params.
- **Strategy-only owner-scoping (reverts v2's broad rewrite).** v2 rewrote **all**
  option lists (`@categories`, `@moods`, `@strategies`) to build from
  `@moment.user` (the owner). Since collaborators no longer edit category/mood,
  v3 **reverts** that for category/mood (they can stay `current_user`-based —
  only the owner edits them, and on that path `current_user == @moment.user`) and
  scopes the owner-rewrite to **STRATEGY ONLY**. This keeps selectable == writable
  for strategy (the one field a collaborator toggles) without needlessly changing
  the owner's own category/mood pickers.
- **Form rendering narrowed.** For a non-owner collaborator, render **only** the
  text inputs (name/why/fix) + a **toggle-only** strategy input (no strategy
  quick-create / "create new" affordance). Hide category, mood, viewers,
  `collaborative`, comment, publishing, bookmarked, resource-recommendations for
  non-owners. Owner sees the full form incl. the owner-only `moment_collaborative`
  switch (kept from v2).
- **Folded in two still-valid follow-ups from review-2:**
  - **Autosave draft preservation on a rejected save.** The `Form` clears its
    localStorage draft on submit, before the server confirms
    (`client/app/components/Form/index.jsx` — `clearSavedData()` runs in
    `onSubmit` once validation passes). Since the save is a native POST that may be
    rejected server-side (lost lock → redirect to show), **defer** the draft clear
    until confirmed success (clear on the show page when a success flash/flag is
    present), so a rejected save preserves the collaborator's typed draft. See §4/§5.
  - **`render :edit` on validation failure re-populates pickers.** `render :edit`
    (via `shared.rb`) does not re-run `set_association_variables!`, so the
    redrawn form loses `@categories`/`@moods`/`@strategies`. Make
    `set_association_variables!` run for `:update` too (a `before_action` on
    new/edit/update, or invoked in the failure branch) so the re-rendered edit form
    is complete. See §2.
- **Everything else from v2 is carried forward unchanged** where the narrowed
  scope does not touch it: the lock lifecycle §2 endpoints, the private-channel
  Pusher wiring §3, the `MomentLock`/`MomentEditGuard` frontend §4, the atomic
  acquire race + no-TTL + no-beacon §5, and the testing approach §6. The v2
  "Changes from previous version" (C1–C8, resolving review-1) remain valid history
  and are not repeated in full here.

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
- **What a non-owner may edit (v3, narrowed):** `name`, `why`, `fix`, and
  toggling the **owner's existing** strategies. Nothing else. See §1/§2.
- **Lock release (Q3 → C, NO time-based expiry):** A lock is released only by:
  1. **The original editor** — via Save, Cancel, or an explicit release from any
     of their own sessions/tabs/devices (release is keyed on user id, not session).
  2. **The Moment owner** — via a "Break lock" override.
  There is **no automatic/TTL expiry** and **no other viewer can steal** a lock.
- **Realtime transport (Approach 1):** Reuse the existing **Pusher** integration.
  The database is the source of truth; Pusher events are only nudges to update
  observer UIs.

### Accepted consequence (stuck lock — restated)

With no TTL **and no `beforeunload` beacon** (dropped in v2), if the original
editor navigates away without hitting Save or Cancel (closes the tab, crashes,
loses network), the Moment stays locked to other collaborators **indefinitely**
until either:

- the original editor returns and releases it (Save/Cancel/explicit Release from
  any of their sessions), or
- the **owner** clicks **Break lock**.

If the **owner** is the abandoner, only the owner (from any of their logins) can
clear it. This is intentional per the chosen rule. Because there is no beacon,
the "tab close silently releases" convenience does not exist — **Break lock is the
primary recovery path** and must be prominent in the owner UI (see §4).

## Architecture

### 1. Data model, migrations & the category/mood-preservation guard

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
(see below) and the UI degrades gracefully. (Existing app columns like `user_id`
are plain integers without FK constraints, so this matches convention.)

New `Moment` methods:

- `editable_by?(user)` → `owned_by?(user) || (collaborative? && viewer?(user))`.
  Single authority for "may this person edit at all". Reuses `viewer?`
  (`app/models/concerns/viewer.rb:6-9`, accepts a User or int) and `owned_by?`
  (`moment.rb:90-92`). Replaces the current owner-only check in `#edit`/`#update`
  (`moments_controller.rb:44`).
- `locked?` → `locked_by_id.present?` (no staleness concept).
- `locked_by` → `User.find_by(id: locked_by_id)` — returns **nil** if the holder
  was deleted while the row still shows a dangling id. Callers and the UI banner
  must handle `locked? == true && locked_by == nil`.
- `lock_for!(user)` / `release_lock!` → set/clear the columns (atomic; see §5).

Add `:collaborative` to `USER_DATA_ATTRIBUTES` (`moment.rb:30-45`) so it is
serialized/exported consistently with `comment`. **Do not** add `locked_by_id` /
`locked_at` to `USER_DATA_ATTRIBUTES` — they are transient runtime state.

Unchanged: serialized `viewers` array, `destroy_viewer`, ally-removal cleanup,
CSV export shape (aside from the new `collaborative` column).

#### CRITICAL — preventing the owner's categories & moods from being wiped

**Verified hazard.** `Moment#before_save` runs
`elements_array_data(%w[category mood strategy])` (`moment.rb:50-52`). The concern
(`app/models/concerns/common_methods.rb:17-29`) does, for each element:

```ruby
if send(element).is_a?(Array)
  element_ids = send(element).collect(&:to_i)
  send("#{associated_elements}=", klass.where(user_id:, id: element_ids))
else
  send("#{associated_elements}=", klass.none)   # <-- WIPES the association
end
```

`category`, `mood`, `strategy` are virtual `attr_accessor`s on `Moment`
(`moment.rb:77`). If the submitted params omit `category` and `mood`, those
accessors are `nil` (not an `Array`), so the `else` branch runs and the Moment's
`categories`/`moods` associations are set to `klass.none` — **erasing the owner's
categories and moods**. In v3, a non-owner collaborator's `#update` deliberately
omits `category` and `mood` (they are not in `COLLABORATOR_FIELDS` and the form
does not render them), so **without a guard, every collaborator save would wipe
the owner's categories and moods.**

**Fix (collaborator path only).** Before `#update` calls `shared_update`
(which triggers the before_save chain), pre-seed the virtual attrs from the
current associations so `elements_array_data` re-persists them unchanged:

```ruby
# collaborator path only — re-seed the fields the collaborator can't touch
@moment.category = @moment.category_ids.map(&:to_s)
@moment.mood     = @moment.mood_ids.map(&:to_s)
# @moment.strategy is NOT re-seeded here — it comes from the submitted params
```

Verified: `category_ids` / `mood_ids` are the standard `has_many` id readers
(`has_many :categories`, `has_many :moods` — `moment.rb:60-62`) and reflect the
current associations. Feeding them back as string arrays makes
`elements_array_data` take the `is_a?(Array)` branch and re-write exactly the same
owner-scoped rows (`klass.where(user_id:, id:)`, where `user_id` is the owner) —
a no-op preservation. `strategy` is left to flow from the collaborator's submitted
params (that is the one association they may change).

Owner path is unchanged: the owner's form still submits `category`/`mood`/
`strategy`, so their accessors are Arrays and the existing behavior holds.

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

All moment actions already run behind `if_not_signed_in`, so these inherit
authentication; per-Moment **authorization** is added explicitly below.

`MomentLock` service (`app/services/moment_lock.rb`) holds the logic:

- `acquire(moment, user)` → authorize `editable_by?`, then atomically claim
  (see §5). Returns `:acquired` / `:reacquired` (same user) / `:already_locked`.
- `release(moment, user)` → clears only if `locked_by_id == user.id`.
- `break!(moment, owner)` → owner-only forced clear.

Lock endpoints (JSON — called from React via `fetchWrapper`, which already sets
`X-CSRF-Token`):

- `#lock` → `MomentLock.acquire`; on `:already_locked` render **409** with
  `{ locked_by_id, locked_by_name, locked_at }`.
- `#unlock` (DELETE `/lock`) → release; broadcast `lock_released`.
- `#break_lock` → guard `@moment.owned_by?(current_user)`; broadcast
  `lock_released { broken: true }`.
- `#lock_status` → current lock JSON (nil-safe for a deleted holder).

**Edit / Update enforcement — native form flow (from v2).** The moment form is a
native HTML POST (`Form/index.jsx`) and `shared_update` is an HTML redirect flow
(`shared.rb:87-100`), so there is no JSON 409 the client can catch. Enforce
server-side with redirect-and-flash:

- `#edit` (`moments_controller.rb:43-46`): replace
  `unless @moment.user_id == current_user.id` with
  `unless @moment.editable_by?(current_user)`; **additionally** redirect to `show`
  with a flash if `@moment.locked?` by someone other than `current_user`.
- `#update` (`moments_controller.rb:56-64`): before `shared_update`, re-check
  **both** `@moment.editable_by?(current_user)` **and**
  `@moment.locked_by_id == current_user.id`. If either fails, **do not save** —
  `redirect_to moment_path(@moment)` with a flash. On successful save, release the
  lock (`MomentLock.release`) and broadcast `lock_released`.

**Field-level authorization (narrowed in v3).** `moment_params`
(`moments_controller.rb:130-135`) is split by role:

```ruby
def moment_params
  permitted = OWNER_ONLY_FIELDS.dup
  permitted = COLLABORATOR_FIELDS.dup unless @moment&.owned_by?(current_user)
  params.require(:moment).permit(*permitted)
end

# owner (and #create, where current_user IS the owner): full set incl. :collaborative
OWNER_ONLY_FIELDS = [
  :name, :why, :fix, :comment, :draft, :bookmarked,
  :resource_recommendations, :collaborative,
  { category: [], mood: [], viewers: [], strategy: [] }
].freeze

# non-owner collaborator (v3): narrative text + toggle owner's existing strategies ONLY.
# NO :comment, NO category, NO mood, NO viewers, NO collaborative,
# NO resource_recommendations, NO publishing/bookmarked.
COLLABORATOR_FIELDS = [
  :name, :why, :fix, { strategy: [] }
].freeze
```

Notes:

- **v3 change:** `:comment`, `category: []`, and `mood: []` are **removed** from
  `COLLABORATOR_FIELDS` (they were present in v2). A collaborator can now change
  only `name`, `why`, `fix`, and toggle the owner's existing strategies.
- `:collaborative`, `viewers`, `resource_recommendations`, `bookmarked`,
  publishing remain owner-only in `OWNER_ONLY_FIELDS`.
- `#create` always uses `OWNER_ONLY_FIELDS`: `@moment` is nil during
  `moment_params` (built after, in `create`), so `@moment&.owned_by?`
  short-circuits to the owner set — and the creator is the owner. Correct.

**Category/mood preservation on the collaborator path (§1).** In `#update`, on the
collaborator path only, pre-seed the virtual attrs before `shared_update`:

```ruby
def update
  if (publishing? && !@moment.published?) || saving_as_draft?
    @moment.published_at = !saving_as_draft? && Time.zone.now
  end

  if @moment.owned_by?(current_user)
    empty_array_for :viewers, :mood, :strategy, :category
  else
    # collaborator: re-seed the fields they cannot edit so before_save
    # (elements_array_data) does not wipe the owner's categories/moods.
    @moment.category = @moment.category_ids.map(&:to_s)
    @moment.mood     = @moment.mood_ids.map(&:to_s)
    # strategy flows from submitted params (the one association they may change)
  end

  shared_update(@moment, moment_params)
end
```

**viewers wipe guard (from v2, confirmed).** `empty_array_for`
(`moments_concern.rb:18-22`) nils an attribute only when the param is absent
**and** `@moment.has_attribute?(symbol)` is true. That is true for the real column
`viewers` and false for the virtual `category`/`mood`/`strategy` accessors (so
calling it on those is a no-op). `viewers` is not in `COLLABORATOR_FIELDS`, so a
collaborator's `#update` never receives it; running `empty_array_for :viewers` on
that path would **erase the owner's viewer list**. Therefore `empty_array_for`
must run on the **owner path only** (as shown above) — this matches v2's
owner-only `empty_array_for` note and is preserved unchanged.

**Re-render pickers on validation failure (folded-in fix 6b).** `render :edit` on
an update validation failure (`shared.rb:95`) does **not** re-run
`set_association_variables!`, so the redrawn form would lose
`@categories`/`@moods`/`@strategies`. Add `set_association_variables!` to the
`:update` path — e.g. a `before_action :set_association_variables!, only: %i[new
edit update]`, or call it in the failure branch — so the re-rendered edit form is
complete. (For the collaborator, only the strategy picker + text inputs render;
those still need `@strategies` populated.)

Form helper (owner-only `moment_collaborative`, kept from v2): add
`moment_collaborative` mirroring `moment_comment` (`moments_form_helper.rb:91-95`):

```ruby
def moment_collaborative
  switch_input_props('collaborative', 'moments.form.collaborative_question',
                     checked: @moment.collaborative,
                     info: t('moments.form.collaborative_info'))
end
```

Rendering is covered in §4 (owner vs collaborator). New i18n keys:
`moments.form.collaborative_question`, `moments.form.collaborative_info`.

### 3. Real-time wiring (Pusher **private** channel — from v2)

Carried forward unchanged from v2 (the narrowed scope does not touch it).

- **Channel:** `private-moment-<moment.id>` — **numeric** id (not slug). Owner +
  viewers on the show page subscribe.
- **Channel-name parsing** (replaces the undefined `id_from`): the id is the
  substring after the `private-moment-` prefix, numeric. Defined inline in
  `PusherController` — no friendly-id lookup (`:finders` is not enabled), just
  `Moment.find_by(id:)`:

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
    moment_id = channel.delete_prefix(MOMENT_LOCK_PREFIX)
    return head(:bad_request) unless moment_id.match?(/\A\d+\z/)
    moment = Moment.find_by(id: moment_id.to_i)
    return head(:not_found) unless moment
    unless moment.owned_by?(current_user) || moment.viewer?(current_user)
      return head(:forbidden)
    end
    render json: Pusher[channel].authenticate(params[:socket_id])
  end
  ```

  This is the same `Pusher[channel].authenticate(socket_id)` call the current
  action already uses (`pusher_controller.rb:23`), gated by per-Moment
  authorization. Private channels take **no** `channel_data`.
- **Events** (server → `private-moment-<id>`), using the established
  `Pusher[channel].trigger(event, payload)` pattern:
  - `lock_acquired` → `{ locked_by_id, locked_by_name, locked_at }`
  - `lock_released` → `{ broken: bool }`
- **Client construction:** **no change** to `Utils.getPusher()`
  (`client/app/utils/index.js:22-36`). It already omits `authEndpoint`; Pusher
  defaults it to `/pusher/auth` (matching `routes.rb:144`), exactly how
  `Notifications` private channels authenticate today. Do **not** add an
  `authEndpoint` and do **not** inject CSRF into the Pusher client
  (`PusherController` already does `protect_from_forgery except: :auth`).
- **Authoritative vs live:** on subscribe, the client calls `GET /lock_status`
  once for correct initial state; a low-frequency poll (~20s) is a fallback if
  Pusher is down. The banner only flips on a real release/break event (or poll),
  never on a timer.

### 4. Frontend (React on show + edit pages)

Editing spans two server-rendered pages (show → `/moments/:id/edit`). Both use
`Utils.getPusher()` + `fetchWrapper` + `Toast` + i18n — no new libs.

**Show page — view restructuring + `MomentLock` widget (from v2).**
Today `show.html.erb:76` wraps the entire actions box in
`<% if @moment.owned_by?(current_user) %>`, so a non-owner never sees
`StoryActions`. Restructure:

- Render the lock/edit affordance **outside** the owner-only block, gated on
  `@moment.collaborative? && @moment.editable_by?(current_user)`:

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

- The existing owner-only actions box stays for the owner's Delete / secret-share
  / viewers list. For collaborative moments, remove/hide the `edit:` action from
  the owner's `StoryActions` (the owner edits via the lock widget) to avoid a
  duplicate Edit link. Non-collaborative moments: nothing changes.

`MomentLock` widget behavior (unchanged from v2):

- On mount: `Utils.getPusher()`, `subscribe('private-moment-<id>')`, one
  `GET /lock_status`.
- States: Unlocked & eligible → **Edit**; Locked by someone else → banner (generic
  fallback if `locked_by` is nil; owner also sees **Break lock**); Locked by you →
  "You're editing this in another tab" + Resume / Release.
- `bind('lock_acquired' | 'lock_released')` updates the banner instantly.
- **Edit click** POSTs `/moments/:id/lock` via `fetchWrapper` (JSON, so 409 is
  catchable): 200 → navigate to `editPath`; 409 → `Toast` and stay on show.

**Edit page — form rendering (owner vs collaborator, narrowed in v3).**

The moment form is rendered from `moment_form_inputs`
(`moments_form_helper.rb:117-132`), which currently always emits every input.
Split rendering by role:

- **Owner (or `@moment.new_record?`):** full form — name, why, fix, category, mood,
  strategy (with quick-create), viewers, comment, publishing, bookmarked,
  resource-recommendations, **and** the owner-only `moment_collaborative` switch.
- **Non-owner collaborator:** render **only**:
  - `moment_name`, `moment_why`, `moment_fix` (narrative text), and
  - a **toggle-only** strategy input — the owner's existing strategies as
    checkboxes, with the **quick-create / "create new" affordance hidden**.
  Omit category, mood, viewers, `collaborative`, comment, publishing, bookmarked,
  resource-recommendations entirely (matching the stripped `COLLABORATOR_FIELDS`,
  so there is nothing extra to submit).

Implementation note on the toggle-only strategy input: `moment_strategy`
currently returns a `quickCreate`-type input (`moments_form_helper.rb:87-89`).
For a collaborator, emit a plain checkbox/toggle group (reuse `checkboxes_for(@strategies)`
without the `quickCreate` form-props / create affordance) so no new
`Strategy` can be created from the collaborator's form.

**`MomentEditGuard`** (thin wrapper mounted alongside the existing `Form`; the
`Form` itself is unchanged and still does its native POST):

- Subscribes to `private-moment-<id>`; on `lock_released { broken: true }` or any
  loss of the lock → disable/overlay the form, `Toast`, route back to show.
- **Cancel** → `DELETE /moments/:id/lock` via `fetchWrapper`, then navigate back.
- **Save** → the existing `Form` native POST to `#update`. The server releases the
  lock on successful save and broadcasts `lock_released`. If the lock was lost,
  `#update` redirects to show with a flash instead of saving (no client 409).
- **No `beforeunload` / `sendBeacon`** — dropped (can't send CSRF/DELETE). Closing
  the tab mid-edit leaves the lock held until the editor returns and releases or
  the owner Breaks it.

**Autosave draft preservation on a rejected save (folded-in fix 6a).** The `Form`
clears its localStorage draft in `onSubmit` (`clearSavedData()`) as soon as
client-side validation passes — **before** the server decides whether to accept
the save. Because a collaborator's save can be rejected server-side (lost lock →
redirect to show), clearing the draft on submit loses their typed work on a
rejected save. Fix: **defer the draft clear until confirmed success** — do not
clear in `onSubmit`; instead clear on the **show page** when a success
flash/flag is present (e.g. a data attribute set after a successful
`shared_update` redirect, read by a small mount-time hook). On a rejected save the
user lands back on show with the lost-lock flash and their draft **intact**, so
re-opening the editor restores it.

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
- **Abandoned lock:** persists until the original editor releases or the owner
  breaks it. No timer, no beacon. Break lock is the recovery path.
- **Update after lock lost / stale tab:** `#update` re-checks holder +
  `editable_by?`; if the owner broke the lock, permissions changed, or a stale tab
  submits after the lock moved, the save is rejected via **redirect-to-show +
  flash**, never a silent overwrite.
- **Category/mood wipe guard (v3):** because a collaborator omits `category`/`mood`
  and `elements_array_data` wipes an association whose virtual attr is not an
  Array, the collaborator `#update` path pre-seeds `@moment.category` /
  `@moment.mood` from `category_ids` / `mood_ids` so the owner's tags survive the
  save (see §1/§2). A test asserts a collaborator save does not change the owner's
  categories/moods.
- **Strategy scoping (v3):** the collaborator's strategy checkboxes come from the
  **owner's** strategies (`set_association_variables!`/`associated_strategies`
  built from `@moment.user`), so selectable == the owner-scoped writable set
  (`elements_array_data` writes `Strategy.where(user_id: <owner>, id:)`). A
  collaborator cannot attach a non-owner strategy (a foreign id in the payload is
  dropped by the owner-scoped write).
- **Deleted lock holder:** `locked?` may be true while `locked_by` is nil. UI shows
  a generic "being edited" banner; owner can still Break lock;
  `lock_status` returns `locked_by_name: null`.
- **Pusher down / missed event:** DB authoritative; `GET /lock_status` on mount +
  ~20s poll self-correct the banner.
- **Permission change mid-edit:** if the owner disables `collaborative` or removes
  the editor from `viewers`, `#update`'s `editable_by?` re-check redirects the save
  to show with a flash (no partial write).
- **Autosave on rejected save (v3):** draft clear is deferred to confirmed success
  (§4), so a rejected/lost-lock save preserves the collaborator's typed draft.
  `MomentEditGuard` also clears the saved draft when it disables the form on
  `lock_released { broken: true }` to avoid confusing resurfacing after a break.
- **Two-tab same-user semantics:** the lock is keyed on user id only. "Resume" is
  "navigate to edit again"; a stale second tab's Save can still succeed while that
  user legitimately holds the lock (same-user, no cross-user overwrite risk).
- **Non-collaborative Moments:** entirely inert — `collaborative? == false` ⇒ no
  widget renders, no channel subscribe, owner-only edit exactly as today.

### 6. Testing

Matches the repo's stack (RSpec + FactoryBot; Jest + Flow; CI runs both).

- **Model specs:** `editable_by?` truth table (owner / viewer+collaborative /
  viewer+non-collaborative / stranger); `locked?` toggling; `locked_by` nil when
  holder deleted.
- **Service specs (`moment_lock_spec`):** `acquire` → `:acquired` /
  `:already_locked` / `:reacquired`; the race test (two acquires, exactly one gets
  `rows == 1`); `release` only when caller holds it; `break!` owner-only.
- **Request specs:**
  - `POST /lock` 200 vs 409 (JSON).
  - `#edit` redirects with flash when locked by another / when not `editable_by?`.
  - `#update` redirects-to-show-with-flash (no save) when caller no longer holds
    the lock / after `collaborative` toggled off / viewer removed.
  - **Category/mood wipe (v3, CRITICAL):** a **collaborator `#update` that omits
    `category` and `mood` does NOT wipe the owner's categories/moods** — assert the
    owner's `categories`/`moods` associations are unchanged after the save.
  - **Param scoping (v3):** a non-owner `#update` payload containing `category`,
    `mood`, `viewers`, `collaborative`, `comment`, `resource_recommendations`, or
    `bookmarked` leaves all of those **unchanged** on the record (params stripped);
    the owner `#update` **can** change them.
  - **Strategy toggle (v3):** a collaborator **can toggle the owner's existing
    strategies** (add/remove owner-owned strategy ids → persisted).
  - **Non-owner strategy rejected (v3):** a collaborator submitting a strategy id
    owned by a **non-owner** → that strategy is **not attached** (owner-scoped
    write drops it); the option list is built from the owner, not `current_user`.
  - **Autosave preserved on rejected save (v3):** a collaborator save rejected for
    a lost lock lands on show with the flash and the localStorage draft **intact**
    (draft clear deferred to confirmed success).
  - **Edit re-render populates pickers (v3):** on `#update` validation failure,
    `render :edit` re-runs `set_association_variables!` so the re-rendered form has
    `@strategies` (and for the owner, `@categories`/`@moods`) populated.
  - `#break_lock` forbidden for non-owner; broadcasts `lock_released`.
  - `PusherController#auth` for `private-moment-*` → 403 for non-viewer, 400 for
    non-numeric suffix, 404 for missing moment, authenticates for a viewer (stub
    Pusher).
- **Frontend (Jest):** `MomentLock` renders each state incl. nil-holder fallback;
  `lock_acquired`/`lock_released` flip the banner; owner-Break kicks editor to
  read-only (mock `Utils.getPusher()`); Edit-click branches 200 vs 409;
  `MomentEditGuard` disables form + clears autosave on `broken: true`; a
  collaborator's edit form renders only name/why/fix + a toggle-only strategy
  input (no category/mood/viewers/quick-create).
- **Manual/integration:** two browser sessions on a shared collaborative Moment —
  live banner, block, break-lock; confirm a collaborator save preserves the
  owner's categories/moods; confirm tab-close leaves lock held; Break lock
  recovers it.

## Key decisions log

| # | Decision | Choice | Why |
|---|----------|--------|-----|
| Q1 | Editing model | Real collaborative (owner + others) | Feature requires multiple potential editors |
| Q2 | Edit eligibility | Owner opt-in `collaborative` flag; all viewers when on | Keeps `viewers` array; mirrors existing `comment` boolean; small blast radius |
| Q3 | Lock release | Original editor **or** owner only; **no TTL/auto-expiry** | User's explicit rule; simplest predictable ownership of the lock |
| V3-1 | **Narrowed collaborator scope** | Collaborator edits **only** `name`/`why`/`fix` + **toggle owner's existing** strategies; everything else owner-only | Least-privilege; category/mood/viewers/collaborative/comment/publishing are owner data |
| V3-2 | **Category/mood-preservation guard** | On the collaborator `#update` path, pre-seed `@moment.category`/`@moment.mood` from `category_ids`/`mood_ids` before save | `elements_array_data` wipes an association whose virtual attr is nil; omitting the fields would erase the owner's tags |
| V3-3 | Strategy-only owner-scoping | Build the **strategy** option list from `@moment.user` (owner); **revert** v2's category/mood owner-rewrite | Only strategy is collaborator-editable, so only it needs selectable == writable; category/mood stay `current_user`-based (owner-only edit) |
| C1 | Tag scoping (superseded by V3-3) | Owner-scoping now applies to **strategy only** | Collaborators no longer edit category/mood, so those pickers don't need owner-scoping |
| C2 | Save-conflict handling | Native form submit + **server-side redirect-to-show + flash** on lost lock | `Form` does native POST; JSON 409 uncatchable client-side |
| C3/C5 | Field-level authorization | Non-owner restricted permitted-params (`OWNER_ONLY_FIELDS` vs narrowed `COLLABORATOR_FIELDS`) | Prevents privilege escalation via `viewers`/`collaborative`/publishing/category/mood |
| C4 | `collaborative` plumbing | Permit (owner-only) + owner-only form switch | Opt-in flag must be saveable and rendered |
| C5 | Realtime channel | **Private** `private-moment-<numeric id>`; explicit prefix parsing, `Moment.find_by(id:)` | Presence roster unused; private matches existing pattern |
| C6 | Pusher client | **No change** to `getPusher`; rely on default `authEndpoint`; no CSRF injection | authEndpoint already defaults to `/pusher/auth`; `auth` is CSRF-exempt |
| C7 | Tab-close release | **Drop** `beforeunload`/`sendBeacon` | Can't send CSRF/DELETE; Break lock is recovery |
| C8 | Show-page surfacing | Render lock widget **outside** the owner-only block, gated on `editable_by?` | Non-owner collaborators must see the widget |
| V3-4 | Autosave on rejected save | **Defer** draft clear until confirmed success (clear on show, not in `onSubmit`) | Native save may be rejected server-side; clearing early loses a collaborator's draft |
| V3-5 | Re-render pickers on failure | Run `set_association_variables!` for `:update` too | `render :edit` otherwise loses the pickers on validation failure |

## Out of scope (YAGNI)

- Operational-transform / CRDT concurrent co-editing (this is a single-writer lock).
- Heartbeat presence / automatic stale-lock expiry (explicitly declined).
- Live viewer roster ("who's here").
- Per-viewer view-vs-edit ACLs (would require replacing the `viewers` array).
- **Collaborators editing `category` (moods/tags) or `mood`** — owner-only in v3.
- **Collaborators creating brand-new strategies** — the strategy input is
  toggle-only for non-owners; they may only toggle the owner's existing strategies.
- Collaborators editing `viewers`, `collaborative`, `comment`, publishing/
  `published_at`, `bookmarked`, `resource_recommendations`, or secret share —
  all owner-only.
- **Ally-shared-strategy quirk (pre-existing, NOT fixed here):**
  `associated_strategies` (`moments_controller.rb:164-173`) also folds in
  ally-shared strategies via `@viewers`. With the strategy option list built from
  `@moment.user` and the owner-scoped write (`Strategy.where(user_id: <owner>)`),
  any ally-shared (non-owner) strategy offered in the list would be dropped on
  write. We do not attempt to reconcile this here; the owner-scoped strategy list
  is the source of truth for collaborative edit.
- Converting the moment `Form` to fetch/AJAX submit (rejected in favor of C2's
  server-side redirect).
- ActionCable (Pusher reused instead).
