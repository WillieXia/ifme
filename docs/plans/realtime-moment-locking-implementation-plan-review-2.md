VERDICT: APPROVED

## Summary Assessment

The v2 revision fixes all five round-1 critical issues, and every fix is code-grounded against the real source (not just prose). The two functional defects that would have shipped broken — the collaborator strategy toggle submitting nothing (C1) and autosave clear targeting a non-existent key (C2) — are now correct: C1 adds an explicit per-checkbox `name: 'moment[strategy][]'` matching the verified `InputCheckboxGroup.jsx` behavior and the `groups_form_helper.rb` precedent, and C2 derives the key exactly as `useAutoSave.js` does (`ifme_autosave_moments`) and drops the bogus per-moment `autosaveKey` prop. The factory/spec-hygiene issues (C3, C4) and the `FormInput#to_h` shape assumption (C5) are all verified accurate. No new critical issues, regressions, or parallel-group file conflicts were introduced. Everything the round-1 review verified as correct remains intact. Steps retain complete failing→implement→passing→commit cycles (or a concrete verification where no unit test is meaningful).

## Round-1 Issues — Fix Verification

### C1 — collaborator strategy toggle checkbox `name` — FIXED
Round-1 defect: `moment_strategy_toggle` used `checkboxes_for(@strategies)`, which returns `{ id:, label:, value:, checked: }` with **no `name`**, so each checkbox rendered `name=undefined` and posted nothing.

Verified against real code:
- `app/helpers/moments_form_helper.rb:134-138` — `checkboxes_for` returns exactly `{ id: item.slug, label: item.name, value: item.id, checked: ... }`, no `:name` key. Confirmed.
- `client/app/components/Input/InputCheckboxGroup.jsx:36-47` — the group maps each checkbox to `<InputCheckbox ... name={checkbox.name} ... />`; the name comes from **each checkbox object**, not the group. Confirmed.
- `app/helpers/groups_form_helper.rb:48-57` — the cited precedent sets `name: 'group[leader][]'` on **each** pushed checkbox, plus a group-level `name: 'group[leader]'`, `type: 'checkboxGroup'`. Confirmed.

v2 fix (Step 8c #2, plan lines 1003-1012): adds `strategy_toggle_checkboxes` that does `checkboxes_for(@strategies).map { |cb| cb.merge(name: 'moment[strategy][]') }`, and `moment_strategy_toggle` builds `base_input_props('strategy', 'checkboxGroup', 'strategies.plural', group: true).with_attributes(checkboxes: strategy_toggle_checkboxes, dark: true)`. `base_input_props(..., group: true)` yields group `name: 'moment[strategy][]'` and `id: 'moment_strategy'` (verified `moments_form_helper.rb:18-25`). The Step 8 test (plan lines 969-971) asserts each `cb[:name]` equals `'moment[strategy][]'`. This is correct and now actually posts. FIXED.

Minor note (non-blocking): the group-level `name` from `base_input_props(group: true)` is `moment[strategy][]` (double bracket), whereas `groups_form_helper` uses group `name: 'group[leader]'` (single). Harmless — `InputCheckboxGroup` ignores the group-level name entirely (it only reads per-checkbox `name`). No action needed.

### C2 — autosave localStorage key — FIXED
Round-1 defect: plan used `autosave:/moments/42`; real scheme is `ifme_autosave_<first-path-segment>`.

Verified against real code:
- `client/app/utils/useAutoSave.js:4,9-12,27,53-59` — `AUTOSAVE_PREFIX = 'ifme_autosave_'`; `formTypeKey` = prefix + `action.split('/').filter(Boolean)[0]`; `/moments`, `/moments/123`, `/moments/123/edit` all collapse to segment `moments` ⇒ key `ifme_autosave_moments`; `clearSavedData()` does `localStorage.removeItem(storageKey)`. Confirmed exactly.

v2 fix:
- Step 11c (plan lines 1417-1423): `MomentEditGuard` defines `AUTOSAVE_PREFIX = 'ifme_autosave_'` and `autosaveKeyFor(path)` = prefix + first path segment — a faithful mirror of `useAutoSave.js`. Step 11 test (line 1388) asserts `removeItem` is called with the literal `'ifme_autosave_moments'` (not a vacuous "called at all"), and the plan flags the jsdom pathname caveat with a concrete fix (line 1478).
- Step 14c (plan lines 1626-1637): the `autosaveKey` prop is dropped from the `MomentEditGuard` mount — the key is segment-scoped, not id-scoped. Confirmed.
- Step 15 (plan lines 1652-1682): the eager `clearSavedData()` is removed from `Form/index.jsx` `onSubmit`; the plan picks the single deterministic approach and explicitly drops the `clearAutosaveOnShow` marker/hook. Confirmed.

The shared-key side effect (clearing `ifme_autosave_moments` also clears the new-moment draft) is acknowledged in Steps 11 & 15 and in the "Changes from previous version" (line 16). FIXED.

### C3 — singular factory files + required `user:` associations — FIXED
Verified against real code:
- Factory files are **singular**: `spec/factories/moment.rb`, `category.rb`, `mood.rb`, `strategy.rb` all exist and are singular. Confirmed.
- `spec/factories/moment.rb` — no default `user` (only `trait :with_user`); accepts `user:`/`viewers:`/`collaborative:` inline; `serialize :viewers, Array` confirmed at `app/models/moment.rb:48`, so `viewers: [id]` works. Confirmed.
- `spec/factories/category.rb` and `mood.rb` — **no default `user`**, only a `:with_user` trait ⇒ `user:` (or `user_id:`) required. Confirmed.
- `spec/factories/strategy.rb` — defaults `user { create(:user1) }`; accepts explicit `user:` and `visible` is a real column. Confirmed.

v2: the plan's environment notes (lines 33-37) now correctly state singular filenames and the required/optional user rules; all spec snippets use `create(:category, user: owner)` / `create(:mood, user: owner)` / `create(:strategy, user: owner, visible: true)` (e.g. Step 5 lines 478-479, 509). The wasteful `:with_user` + reassign pattern is gone. FIXED.

### C4 — append to existing `moments_form_helper_spec.rb` — FIXED
Verified against real code:
- `spec/helpers/moments_form_helper_spec.rb` exists, 1206 lines, opens with `describe MomentsFormHelper do` and a top `before` assigning `@moment/@viewers/@categories/@moods/@strategies`, `params[:controller] = 'moments'`, and `allow_to_receive(:current_user, user)`. The custom `allow_to_receive` helper is defined at the bottom (lines 1203-1205) as `allow_any_instance_of(MomentsFormHelper).to receive(method).and_return(result)`, after a `private` at line 1201. Per-context specs use `allow(controller).to receive(:action_name)` and a `let(:moment)`. Confirmed.

v2: Step 8 (plan lines 907-975, and the explicit C4 callout at lines 910-911) instructs nesting the new `describe 'collaborative rendering'` **inside** the existing `describe`, before the trailing `private`, reusing the top `before` and `allow_to_receive`, and defining a `let(:moment)` per context — matching the file's real conventions. It does not recreate the file or redeclare the top-level describe. The nested tests use `allow(controller).to receive(:action_name).and_return('edit')` consistent with existing contexts. FIXED.

One accuracy check: the top `before` calls `allow_to_receive(:current_user, user)` where `user = create(:user2, :with_allies)`. Step 8's owner context sets `let(:owner) { user }` and `let(:moment) { create(:moment, user: owner, ...) }`, and the collaborator context sets `let(:moment) { create(:moment, user: collab_owner, viewers: [owner.id], ...) }`. Since `moment_form_inputs` branches on `@moment.owned_by?(current_user)` (current_user == `user`), owner vs collaborator resolve correctly. Sound.

### C5 — `FormInput#to_h` shape — FIXED
Verified against real code:
- `app/forms/form_input.rb:10-11,28-30` — `initialize` sets `@attributes = { id:, type:, name:, label: }.merge(attributes)`; `to_h` returns `@attributes`. Every input hash therefore always has a `:name` key (nil-safe). `with_attributes` preserves id/type/name/label. Confirmed.
- `switch_input_props` (`moments_form_helper.rb:33-51`) returns `[hidden, switch]`; both carry `name: "moment[<field>]"` (the switch may override via `attrs[:name]`, only used for `publishing`). So `moment_collaborative` flattens to two hashes both with `name: 'moment[collaborative]'`. Confirmed.

v2: Step 8 tests index `[:name]`, `[:type]`, `[:checkboxes]` on `moment_form_inputs(...)` output, which ends `inputs.flatten.map(&:to_h)` — each element is a Hash with a `:name` key. The owner positive assertion (`include 'moment[collaborative]'`), the collaborator negative assertions, and the switch `[:checked]`/`[:type]` reads all hold. FIXED.

## New Critical Issues (if any)

None.

Checks performed for regressions / contradictions:
- **`moment_collaborative` requires `@moment` to respond to `.collaborative`** — after Step 1 adds the column and Step 8 depends on Group A (Step 1) via the dependency table, `create(:moment, ...)` in Step 8 has the column. No ordering violation.
- **Existing `#new_moment_props`/`#edit_moment_props` fixtures** — Step 8c #3 (plan line 1050) explicitly warns that adding `moment_collaborative` to the owner form changes those two exact-match `eq(...)` fixtures and instructs updating them, with Step 8d running the whole file to catch it. This is a real consequence and is correctly surfaced rather than hidden. No silent breakage.
- **`moment_form_inputs` role split** uses `@moment.new_record? || @moment.owned_by?(current_user)` (plan line 1019). `owned_by?` verified at `moment.rb:90`; `new_record?` covers `#create`. `current_user` is available in the helper (stubbed in specs, real in views). Consistent with controller's `moment_params` owner detection (`@moment&.owned_by?(current_user)`, plan line 605). No contradiction.
- **TDD cycle integrity** — each of Steps 1-14 has failing-test → implement → passing-test → commit. Wiring-only Steps 9 (i18n), 12 (registration), 15 (Form edit) use a concrete verification (`rails runner` i18n check; `yarn build:test`/`yarn test`; jest `components/Form`) where a meaningful failing unit test isn't possible. Consistent with round-1's accepted approach.
- **Parallel-group file conflicts** — the dependency table (plan lines 54-67) still serializes the shared files (`app/models/moment.rb` A/B; `moments_controller.rb` F; `spec/requests/moments_spec.rb` F). New Step 8 (Group G) touches `moments_form_helper.rb` + its spec — disjoint from all other groups. No new overlap introduced by the revision.

## Suggestions (non-blocking)

- **Group-level `name` on the strategy toggle is `moment[strategy][]` (double bracket)** via `base_input_props(group: true)`, versus the single-bracket group name in `groups_form_helper`. It is inert (the renderer ignores group-level name), so no fix is needed; noting only so the code reviewer isn't surprised by the asymmetry.
- **Step 8 collaborator test** could additionally assert the strategy group's `id` (`moment_strategy`) to lock the shape, but the current `name`/`type`/`checkboxes` assertions are sufficient.
- **Step 11 jsdom pathname caveat** (plan line 1478) is correctly flagged; recommend the test explicitly set `window.location = { pathname: '/moments/42/edit', href: '' }` rather than relying on hardcoding, to keep `autosaveKeyFor` exercised on a realistic path.

## Verified Claims (re-confirmed intact from round-1)

- **Category/mood pre-seed anti-wipe on collaborator `#update`** — `before_save { elements_array_data(%w[category mood strategy]) }` at `moment.rb:50-52`; `attr_accessor :mood, :category, :strategy` at `moment.rb:77`. Step 5c #5 (plan lines 640-643) pre-seeds `@moment.category = @moment.category_ids.map(&:to_s)` / `mood` on the collaborator branch, and the Step 5 test (lines 486-493) asserts the owner's categories/moods survive. Intact.
- **Owner-only `empty_array_for :viewers`** — Step 5c #5 gates `empty_array_for :viewers, :mood, :strategy, :category` to the owner branch only (plan lines 636-644); the collaborator branch never calls it, preventing viewer erasure. Note at plan line 661 restates the hazard. Intact.
- **Atomic `update_all` acquire race** — Step 3c (plan lines 312-318): `Moment.where(id:).where('locked_by_id IS NULL OR locked_by_id = ?', user.id).update_all(...)` returning row count; race test (lines 263-267) asserts exactly one of `[:acquired, :already_locked]`. Intact.
- **Redirect+flash (not 409) on the form save path** — Step 5c #5 `#update` rejects a lost-lock save with `redirect_to_path(moment_path(@moment))` + `flash[:alert]` (plan lines 626-630); the JSON 409 is only on the `/lock` acquire endpoint (Step 5 `#lock`, lines 686-687). Intact.
- **Pusher `#auth` private-moment branch preserving the generic `private-<user_id>` path** — Step 6c (plan lines 802-830): `start_with?(MOMENT_LOCK_PREFIX)` routes to `authorize_moment_lock_channel`; otherwise the original generic branch (`Pusher[params[:channel_name]].authenticate(...)`) is unchanged. Intact.
- **`docker-compose.test.yml` RSpec command** — used consistently for all RSpec steps (plan lines 25-29); `maintain_test_schema!` hazard note (line 30) enforces Step 1 migrate first. Intact.
- **Jest `testRegex` vs file locations** — widget specs at `client/app/widgets/<Name>/__tests__/<Name>.spec.jsx` (Steps 10a, 11a) match the `./app/.*.spec\.jsx?$` regex; fast path `NODE_PATH=./app jest widgets/MomentLock` (line 44). Intact.
- **Migration + routes verification commands** — Step 1 `rails g migration` + `db:migrate` + schema confirmation (lines 105-122); Step 4d `rails routes | grep -E "lock|break_lock"` (line 388); `delete :lock, action: :unlock` disambiguation (line 375). Intact.
- **`FormInput#to_h` / `switch_input_props` two-element pair** — re-verified above under C5.

Bottom line: all five round-1 critical issues are FIXED and code-grounded; no new critical issues, regressions, or file-conflicts introduced; previously-verified items intact.
