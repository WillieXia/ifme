VERDICT: APPROVED

## Summary Assessment

All 8 round-1 critical issues are fixed with code-grounded, accurate reasoning verified against the real source files; the still-core mechanics (atomic `update_all` acquire, server-side `#update` lock enforcement over the native form POST, per-Moment private-channel auth-before-authenticate, and CSRF handling) are correct. Remaining items are non-blocking suggestions (a collaborator-facing quick-create wart and an autosave-clear-on-redirect data-loss nuance).

## Round-1 Issues — Fix Verification

### C1 — `elements_array_data` owner-scoped write vs `current_user` option lists (data-loss) — FIXED
Verified `common_methods.rb:17-29`: `klass.where(user_id:, id: element_ids)` where `user_id:` is `self.user_id` (the Moment owner). Verified `moments_controller.rb:137-158`: `set_association_variables!` builds `@categories`/`@moods` from `current_user.categories.is_visible` / `current_user.moods.is_visible`, and `associated_strategies` (164-173) from `current_user.strategy_ids`. The v2 fix — build the read-side option lists from `@moment.user` so the selectable set equals the owner-scoped writable set — correctly closes the drop/wipe path. For the owner-editing-own case `@moment.user == current_user`, so it is a genuine no-op. The line references in the doc are accurate. Sound.

### C2 — native HTML POST makes a JSON 409 uncatchable — FIXED
Verified `Form/index.jsx:361-369` renders `<form method="post" action={action}>` and `onSubmit` (238-261) only validates client-side then lets the browser do a full-page POST (no fetch on the moment save). Verified `shared.rb:87-100`: success is `format.html { redirect_to path }`, failure `render :edit` — an HTML flow, no JSON 409 the client can catch. The v2 fix adopts review option (a): keep native submit, enforce the lock server-side in `#update` with redirect-to-show + flash, mirroring the existing `#edit` guard at `moments_controller.rb:44`. This is the honest fix and matches reality. Sound.

Note (not blocking): `#update` currently calls `empty_array_for :viewers, :mood, :strategy, :category` at `moments_controller.rb:62` before `shared_update`. v2 explicitly rewrites this to only empty `viewers` on the owner path (§2), which is required and correct — without it a collaborator save would wipe the owner's viewer list. Good catch by the design.

### C3 — privilege escalation via `viewers`/owner-only fields — FIXED
Verified `moment_params` (`moments_controller.rb:130-135`) permits `viewers: []`, `resource_recommendations`, `bookmarked`, `draft`, etc. with no role split. The v2 `OWNER_ONLY_FIELDS` vs `COLLABORATOR_FIELDS` split, keyed on `@moment&.owned_by?(current_user)`, strips those from non-owners. The `#create` reasoning is correct: `@moment` is nil during `moment_params` (built after in `create`, line 51), so `@moment&.owned_by?` short-circuits to the owner set — and the creator is the owner. Sound.

### C4 — `collaborative` not permitted / not rendered — FIXED
Verified no `:collaborative` in current `moment_params` and no collaborative switch in `moments_form_helper.rb`. v2 adds `:collaborative` to `OWNER_ONLY_FIELDS`, a `moment_collaborative` helper mirroring `moment_comment` (`moments_form_helper.rb:91-95`, which the doc quotes accurately), rendered owner-only in `moment_form_inputs` (117-132), plus `USER_DATA_ATTRIBUTES` inclusion (`moment.rb:30-45` verified — `comment` is there, `collaborative` mirrors it; correctly excludes `locked_by_id`/`locked_at` as transient). Sound.

### C5 — undefined `id_from`; presence unjustified; friendly finders — FIXED
Verified `friendly_id.rb`: `config.use :finders` is commented (line 43), `config.use :slugged` active (line 50) — so bare `Moment.find('slug')` finders are NOT enabled; `set_moment` uses explicit `Moment.friendly.find` (`moments_controller.rb:125`). v2 correctly abandons `id_from`/`friendly.find` for the channel and uses a numeric `private-moment-<id>` with inline `delete_prefix` + `/\A\d+\z/` validation + `Moment.find_by(id:)`. Switching presence→private is justified: nothing consumed the roster. Sound.

### C6 — `getPusher`/authEndpoint/CSRF claims — FIXED
Verified `utils/index.js:22-36`: `getPusher` constructs `new Pusher(key, { cluster })` with NO `authEndpoint` (Pusher defaults to `/pusher/auth`, matching `routes.rb:144` `post 'pusher/auth'`). Verified `Notifications/index.jsx:91` subscribes to `private-${signed_in}` today over this exact path. Verified `pusher_controller.rb:5` `protect_from_forgery except: :auth`. v2's decision to make NO change to `getPusher` and NOT inject CSRF into the Pusher client is correct — Pusher issues its own XHR, and the auth action is intentionally CSRF-exempt. Sound.

### C7 — `beforeunload`/`sendBeacon` can't send CSRF or DELETE — FIXED
v2 drops the beacon entirely and restates the stuck-lock consequence, with Break lock as the primary recovery path. This is correct: `sendBeacon` is a header-less POST and cannot satisfy `X-CSRF-Token` or `delete :lock`. Removing it rather than adding a CSRF-exempt endpoint is the lower-attack-surface choice. Sound.

### C8 — `show.html.erb` gates all edit actions on `owned_by?` — FIXED
Verified `show.html.erb:76` wraps the entire actions box (76-106) in `<% if @moment.owned_by?(current_user) %>`, so a non-owner sees no `StoryActions`. v2 renders the new `MomentLock` widget in a separate block gated on `@moment.collaborative? && @moment.editable_by?(current_user)`, outside the owner block, and removes/hides the owner's duplicate `edit:` action from `StoryActions` for collaborative moments. The restructuring is specified concretely and matches the real markup. Sound.

## New Critical Issues (must fix)

None. I specifically checked for regressions in the revised areas:

- **Private-channel auth ordering** (§3): `authorize_moment_lock_channel` validates numeric suffix (400), existence (404), then `owned_by? || viewer?` (403) BEFORE calling `Pusher[channel].authenticate(socket_id)`. A non-viewer cannot subscribe to `private-moment-<id>`. `viewer?` accepts a User or int and checks the serialized array (`viewer.rb:6-9`); `owned_by?` compares ids (`moment.rb:90-92`) — both verified. Correct authorize-before-authenticate.
- **CSRF on lock endpoints**: the lock/unlock/lock_status calls go through `fetchWrapper`, whose `defaults.headers.common['X-CSRF-Token']` is populated by `Utils.setCsrfToken()` (`utils/index.js:14-20`), invoked in `BaseContainer` (line 37) and other widgets. `fetchWrapper.delete(url, headers)` and `post`/`get` all merge `defaults.headers.common` (fetchWrapper.js:41-62), so the token rides along. These endpoints stay under normal `protect_from_forgery` (only Pusher `#auth` is exempted) — correct.
- **Atomic acquire**: the single conditional `update_all` with `WHERE locked_by_id IS NULL OR locked_by_id = ?` is a correct atomic claim; `rows==1`/`rows==0` discrimination is valid.
- **`#update` enforcement over native POST**: re-checking `editable_by?` AND `locked_by_id == current_user.id` before `shared_update`, redirecting on failure, prevents the silent overwrite the native form would otherwise allow. Correct.

## Suggestions (nice to have)

- **Quick-create is still rendered to collaborators and is not actually "owner-scoped".** `moment_form_inputs` (`moments_form_helper.rb:117-132`) always includes `moment_category`/`moment_mood`/`moment_strategy` quick-create inputs. Quick-create creates a `Category`/`Mood`/`Strategy` owned by `current_user` (the collaborator), which `elements_array_data`'s owner-scoped write (`common_methods.rb:24`) will then silently NOT attach. §1's claim "Quick-create in the form is owner-scoped too" is aspirational — nothing in the current code scopes it. Either hide quick-create for non-owners or explicitly document that a collaborator's freshly quick-created tag will not attach (mild data-loss/confusion). Not a correctness break of the lock feature; worth a line.
- **Autosave is cleared on submit even when `#update` redirects without saving.** `onSubmit` calls `clearSavedData()` unconditionally once validation passes (`Form/index.jsx:259`), before the server decides to reject a lost-lock save and redirect to show (C2). The collaborator's in-progress draft is gone from localStorage and the write did not land. Consider having `MomentEditGuard` proactively block/warn before the native submit when the lock is already known-lost, or note this edge in §5 alongside the existing autosave caveat.
- **`associated_strategies` owner rewrite is under-specified.** §1 says replace `current_user.strategy_ids` / `Strategy.where(user: @viewers)` with "the owner's strategies," but `associated_strategies` (`moments_controller.rb:164-173`) also folds in ally-shared strategies via `@viewers`. Spell out the exact owner-scoped query so the implementer doesn't reintroduce a cross-user id into the option list that the owner-scoped write would then drop (same class of bug as C1).
- **On `#update` validation failure, `render :edit` does not re-run `set_association_variables!`.** This is pre-existing behavior (`shared.rb:95`), not introduced by v2, but combined with the C1 read-side change it's worth confirming the edit re-render still has `@categories`/`@moods`/`@strategies` populated (it relies on the `before_action` chain, which does not call `set_association_variables!` on `update`). Verify during implementation.

## Verified Claims

- `common_methods.rb:24` — `klass.where(user_id:, id: element_ids)` is owner-scoped (`self.user_id`). Confirmed.
- `moments_controller.rb:137-158` — `set_association_variables!` uses `current_user` for categories/moods and `current_user.strategy_ids` in `associated_strategies`. Confirmed; only called from `#new`/`#edit`.
- `Form/index.jsx:361-369` native `<form method="post">`; `onSubmit` 238-261 validate-only; `clearSavedData()` at 259. Confirmed.
- `shared.rb:87-100` — HTML redirect/render flow, no JSON 409. Confirmed.
- `moment_params` (`moments_controller.rb:130-135`) permits `viewers: []` and lacks `:collaborative`. Confirmed.
- `#update` (`moments_controller.rb:56-64`) calls `empty_array_for :viewers, :mood, :strategy, :category` at line 62 before `shared_update`. Confirmed — v2's owner-only-viewers rewrite is necessary.
- `friendly_id.rb` — `:finders` commented (43), `:slugged` active (50). Confirmed no bare finders.
- `pusher_controller.rb:5` `protect_from_forgery except: :auth`; `#auth` (16-28) uses `Pusher[params[:channel_name]].authenticate(params[:socket_id])` at line 23. Confirmed — v2 reuses this exact call.
- `utils/index.js:22-36` `getPusher` has no `authEndpoint`; `setCsrfToken` (14-20) sets `fetchWrapper.defaults.headers.common['X-CSRF-Token']`. Confirmed.
- `Notifications/index.jsx:84,91` — `setCsrfToken()` then `pusher.subscribe('private-<id>')` over the default `/pusher/auth`. Confirmed as the existing private-channel precedent.
- `fetchWrapper.js:41-62` — all verbs merge `defaults.headers.common`; `delete(url, headers)` supported. Confirmed CSRF rides on lock calls.
- `routes.rb:39` `resources :moments`, `144` `post 'pusher/auth'`. Confirmed.
- `show.html.erb:76-106` — actions box fully inside `owned_by?` block. Confirmed.
- `moments_form_helper.rb:91-95` `moment_comment` pattern; `117-132` `moment_form_inputs` list. Confirmed the `moment_collaborative` mirror is faithful.
- `moment.rb:30-45` `USER_DATA_ATTRIBUTES` includes `comment`; `owned_by?` (90-92); `viewer.rb:6-9` accepts User or int. Confirmed `editable_by?` composition is correct.
- `moments_concern.rb:18-22` `empty_array_for` only nils when param absent. Confirmed — supports v2's reasoning that omitting `viewers` from collaborator params requires the owner-path-only `empty_array_for` change.
