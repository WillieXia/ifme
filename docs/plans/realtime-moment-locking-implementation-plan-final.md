# Plan: Real-Time Collaborative Moment Editing with Locking (v2)

**Goal**: Let a Moment owner opt a Moment into collaborative editing so the owner and its viewers can edit it one-at-a-time behind an exclusive DB lock, with real-time "being edited now" feedback over Pusher and no time-based expiry.

**Architecture**: DB lock columns (`collaborative` bool, `locked_by_id` bigint indexed, `locked_at` datetime) live directly on `moments` (one editor ⇒ no lock table). Owner opts in per-Moment via a new `collaborative` boolean (mirrors the existing `comment` flag). A non-owner collaborator may edit **only** `name`/`why`/`fix` (narrative text) and **toggle the owner's existing strategies** — never category/mood/viewers/collaborative/comment/publishing/bookmarked/resource_recommendations. Locks are acquired by an atomic conditional `update_all` and released only by the original editor (keyed on user id — Save/Cancel/explicit release) or force-broken by the owner; **no TTL, no heartbeat, no `beforeunload` beacon**. Realtime is a Pusher **private** channel `private-moment-<numeric id>`; the DB is the source of truth and Pusher events are only nudges. Save conflicts on the native form POST are handled server-side with redirect-to-show + flash (no client-catchable 409 on the form save; the `/lock` acquire endpoint is JSON and *does* return 409).

**Tech Stack**: Ruby on Rails 7, RSpec + FactoryBot, react_on_rails + Webpacker (`client/`), Jest + Flow, Pusher.

---

## Changes from previous version

This v2 revises the v1 implementation plan to fix every critical issue (C1–C5) from `realtime-moment-locking-implementation-plan-review-1.md`, verified against the real source. Non-blocking suggestions are folded in where cheap. Everything the review verified as correct (category/mood pre-seed anti-wipe, owner-only `empty_array_for :viewers`, atomic `update_all` acquire race, redirect+flash-not-409 save flow, Pusher private-channel auth preserving the generic `private-<user_id>` path, docker RSpec/Jest/routes/migration commands, disjoint parallel groups) is preserved unchanged.

- **C1 — collaborator strategy toggle now actually posts `moment[strategy][]`.** v1's `moment_strategy_toggle` built a `checkboxGroup` with `checkboxes: checkboxes_for(@strategies)`. Verified: `checkboxes_for` (`app/helpers/moments_form_helper.rb:134-138`) returns `{ id:, label:, value:, checked: }` with **no `name`**, and `InputCheckboxGroup.jsx:39` renders `name={checkbox.name}` **per checkbox**, so those checkboxes would render `name=undefined` and submit nothing. Fix (Step 8): add a new `strategy_toggle_checkboxes` helper that reuses the `checkboxes_for` shape but adds an explicit `name: 'moment[strategy][]'` to every entry — mirroring the real precedent in `groups_form_helper.rb:48-57` (`name: 'group[leader][]'` per checkbox) and `medications_form_helper.rb`. The group-level input also carries `name: 'moment[strategy]'` and `type: 'checkboxGroup'` exactly like `group_leader`.
- **C2 — autosave now targets the real localStorage key.** v1 used `autosave:/moments/42`. Verified in `client/app/utils/useAutoSave.js:4,9-12,27,53-59`: the key is `AUTOSAVE_PREFIX + firstPathSegment` = `ifme_autosave_moments` (all of `/moments`, `/moments/123`, `/moments/123/edit` collapse to segment `moments`), and `clearSavedData()` does `localStorage.removeItem(storageKey)`. Fix (Steps 11 & 15): compute the key the same way (`ifme_autosave_` + first path segment) and drop the per-moment `autosaveKey` prop (the key is segment-scoped, not id-scoped). Steps 11 & 15 acknowledge the side effect: clearing `ifme_autosave_moments` on the show page also clears the shared new-moment draft — acceptable per design (draft is only cleared on **confirmed success**).
- **C3 — spec snippets use the real factories with required associations.** Verified factory files are **singular** (`spec/factories/moment.rb`, `user.rb`, `category.rb`, `mood.rb`, `strategy.rb`). Confirmed: `:moment` has **no default `user`** (only a `:with_user` trait) but accepts `user:`/`viewers:`/`collaborative:` inline; `:strategy` defaults `user { create(:user1) }` so pass `user:` explicitly; `:category`/`:mood` have **no default user** so `user:` (or `user_id:`) is **required**. Every spec snippet below uses `create(:category, user: owner)` / `create(:mood, user: owner)` (not the wasteful `:with_user` + reassign) and `create(:strategy, user: owner, visible: true)`. The environment notes no longer imply plural factory filenames.
- **C4 — Step 8 appends to the existing helper spec instead of creating it.** Verified `spec/helpers/moments_form_helper_spec.rb` exists (1206 lines) with `describe MomentsFormHelper do`, a top `before` assigning `@moment/@viewers/@categories/@moods/@strategies` + `params[:controller] = 'moments'` + a **custom** `allow_to_receive(:current_user, user)` helper (`allow_any_instance_of(MomentsFormHelper).to receive(...)`, defined at line 1203), and per-context `allow(controller).to receive(:action_name)`. Step 8 now **nests** new contexts inside that `describe`, reuses `allow_to_receive`, and does not redeclare the top-level describe or its `before`.
- **C5 — helper-spec assertions match the real `FormInput#to_h` shape.** Verified `app/forms/form_input.rb`: `to_h` returns `@attributes`, which is always `{ id:, type:, name:, label: }.merge(extra)` — so every input hash has a `:name` key (nil-safe). The existing spec already asserts on `name:` keys throughout (e.g. `name: 'moment[name]'`, `name: 'moment[category][]'`). Step 8's assertions therefore index `[:name]` on `to_h` output, which is valid. Switch/publishing/etc. return a 2-element `[hidden, switch]` array (`switch_input_props` lines 33-51) — both elements carry the field `name`, so `flatten.map(&:to_h)` yields hashes each with `:name`; positive/negative name assertions hold.

---

## Environment & command conventions (verified against this repo)

- **This repo has no local Ruby/bundle on PATH.** RSpec runs inside Docker. Use the test compose file:
  ```
  docker compose -f docker-compose.test.yml run --rm app bundle exec rspec <path>
  ```
  (`docker-compose.test.yml` runs `bundle exec rspec` against `postgres://postgres:password@db:5432/ifme_test`, `RAILS_ENV=test`.) The `db` service must be up; `run` brings up `depends_on` automatically. `ifme_test` is auto-created via `POSTGRES_DB`. All RSpec commands below use this wrapper.
  > **Schema hazard note:** `spec/spec_helper.rb:26` `maintain_test_schema!` auto-loads `db/schema.rb`, but against a stale persistent `postgres_volume` it raises `PendingMigrationError` until Step 1's `rails db:migrate` runs. The dependency table enforces Group A (Step 1) first, so **run Step 1's `db:migrate` before any other group's specs.**
- **There is no `spec/rails_helper.rb`.** `.rspec` is `--color --require spec_helper`; `spec/spec_helper.rb` boots Rails + `rspec/rails`. New specs do **not** need a `require`. Auth in request specs uses Warden's `sign_in user` (already used throughout `spec/requests/moments_spec.rb`).
- **Migrations & schema**: `docker compose -f docker-compose.test.yml run --rm app bundle exec rails g migration <Name> ...` then `... rails db:migrate`. Schema is `db/schema.rb`, currently `ActiveRecord::Schema[7.0].define(version: 2026_06_27_000001)`. `moments` table is at `db/schema.rb:152`.
- **Factories are singular files** (`spec/factories/<model>.rb`). Relevant facts (verified):
  - `:moment` (`spec/factories/moment.rb`) — no default `user`; pass `user:`, `viewers:`, `collaborative:` inline (`viewers` is `serialize :viewers, Array`, so `viewers: [id]` works).
  - `:user1`/`:user2`/`:user3` (`spec/factories/user.rb`) — distinct named users; `:user2` has a `:with_allies` trait.
  - `:category`/`:mood` — **require** a `user` (`create(:category, user: owner)`); no default.
  - `:strategy` — defaults `user { create(:user1) }`; pass `user:` explicitly for the owner; it accepts `visible:`.
- **Jest**: config in `client/package.json` (`"jest"` key). `testRegex` `./app/.*.spec\.jsx?$`, `NODE_PATH=./app`. Widget tests live in `client/app/widgets/<Name>/__tests__/<Name>.spec.jsx`. Full suite:
  ```
  cd client && yarn test
  ```
  Fast single-file inner loop (needs the i18n build once after Step 9):
  ```
  cd client && yarn build:i18n && NODE_PATH=./app jest widgets/MomentLock
  ```
  (`yarn test` runs `build:i18n && build:test && jest` — a full webpack build every run; the fast path skips `build:test`, fine for pure-Jest unit tests.)
- **Pusher client construction is unchanged** (`client/app/utils/index.js:22-38` — `Utils.getPusher()` omits `authEndpoint`, so Pusher defaults to `/pusher/auth`, matching `routes.rb:144`). In Jest, mock `Utils.getPusher` to return `{ subscribe }` returning a fake channel `{ bind, unbind }` (see Step 20/10).
- **git** (this repo uses git): work on branch `design/realtime-moment-locking`. Confirm with `git branch --show-current`. Commit after every step.

---

## Task Dependencies

| Group | Steps | Files Touched | Can Parallelize |
|-------|-------|---------------|-----------------|
| A. Data model | 1 (migration + schema + USER_DATA_ATTRIBUTES) | `db/migrate/*_add_locking_to_moments.rb`, `db/schema.rb`, `app/models/moment.rb` | No — everything depends on this |
| B. Model methods | 2 (editable_by?/locked?/locked_by/lock_for!/release_lock!) | `app/models/moment.rb`, `spec/models/moment_spec.rb` | After A; parallel with C |
| C. Service | 3 (`MomentLock` acquire/release/break! + race) | `app/services/moment_lock.rb`, `spec/services/moment_lock_spec.rb` | After A; parallel with B |
| D. Routes | 4 | `config/routes.rb` | After A; parallel with B/C |
| E. i18n | 9 | `config/locales/en.yml` | After A; parallel with everything |
| F. Controller | 5 (params split + enforcement + preseed + actions), 6 (Pusher auth), 7 (broadcasts) | `app/controllers/moments_controller.rb`, `app/controllers/pusher_controller.rb`, `spec/requests/moments_spec.rb`, `spec/requests/pusher_spec.rb` | After B, C, D |
| G. Form helper | 8 (`moment_collaborative` + role-based rendering + strategy toggle) | `app/helpers/moments_form_helper.rb`, `spec/helpers/moments_form_helper_spec.rb` | After E (keys) |
| H. Frontend widgets | 10 (MomentLock), 11 (MomentEditGuard), 12 (register) | `client/app/widgets/MomentLock/*`, `client/app/startup/registration.js` | After D |
| I. Views | 13 (show.html.erb), 14 (edit.html.erb) | `app/views/moments/show.html.erb`, `app/views/moments/edit.html.erb` | After G + H |
| J. Verification | 15 (autosave deferral), 16 (full suite + manual) | — | Last |

Serialize (do not parallelize) shared files: `app/models/moment.rb` (A, B), `app/controllers/moments_controller.rb` (F), `spec/requests/moments_spec.rb` (F). Everything else has disjoint files.

---

# Steps

## Step 1 — Migration: lock columns + schema + USER_DATA_ATTRIBUTES

**File(s)**: `db/migrate/<ts>_add_locking_to_moments.rb` (generated), `db/schema.rb`, `app/models/moment.rb`

**1a. Write failing test** — append to `spec/models/moment_spec.rb` inside the top-level `describe Moment do` block:

```ruby
context 'with locking columns' do
  it { is_expected.to respond_to(:collaborative) }
  it { is_expected.to respond_to(:locked_by_id) }
  it { is_expected.to respond_to(:locked_at) }

  it 'defaults collaborative to false and not null' do
    moment = create(:moment, :with_user)
    expect(moment.collaborative).to eq(false)
  end

  it 'includes collaborative but not lock runtime columns in USER_DATA_ATTRIBUTES' do
    expect(Moment::USER_DATA_ATTRIBUTES).to include('collaborative')
    expect(Moment::USER_DATA_ATTRIBUTES).not_to include('locked_by_id')
    expect(Moment::USER_DATA_ATTRIBUTES).not_to include('locked_at')
  end
end
```

**1b. Run to verify it fails**:
```
docker compose -f docker-compose.test.yml run --rm app bundle exec rspec spec/models/moment_spec.rb -e "with locking columns"
```

**1c. Write implementation** — generate & fill the migration:
```
docker compose -f docker-compose.test.yml run --rm app bundle exec rails g migration AddLockingToMoments
```
```ruby
# frozen_string_literal: true
class AddLockingToMoments < ActiveRecord::Migration[7.0]
  def change
    add_column :moments, :collaborative, :boolean, null: false, default: false
    add_column :moments, :locked_by_id, :bigint, null: true
    add_column :moments, :locked_at, :datetime, null: true
    add_index :moments, :locked_by_id
  end
end
```
Migrate the test DB (rewrites `db/schema.rb`):
```
docker compose -f docker-compose.test.yml run --rm app bundle exec rails db:migrate
```
Confirm `db/schema.rb` now has `t.boolean "collaborative", default: false, null: false`, `t.bigint "locked_by_id"`, `t.datetime "locked_at"`, and `t.index ["locked_by_id"], ...` inside `create_table "moments"`, and the schema `version:` bumped.

In `app/models/moment.rb`, add `collaborative` to `USER_DATA_ATTRIBUTES` (lines 30-45) right after `comment`. **Do not** add `locked_by_id` / `locked_at`.

**1d. Run to verify it passes**: same as 1b.

**1e. Commit**:
```
git add -A && git commit -m "Add collaborative + lock columns to moments; serialize collaborative"
```

---

## Step 2 — Moment model lock methods

**File(s)**: `app/models/moment.rb`, `spec/models/moment_spec.rb`

**2a. Write failing test** — append a new context to `spec/models/moment_spec.rb`:

```ruby
describe 'collaborative locking' do
  let(:owner)    { create(:user1) }
  let(:viewer)   { create(:user2) }
  let(:stranger) { create(:user3) }
  let(:moment)   { create(:moment, user: owner, viewers: [viewer.id], collaborative: true) }

  describe '#editable_by?' do
    it 'is true for the owner' do
      expect(moment.editable_by?(owner)).to be true
    end

    it 'is true for a viewer when collaborative' do
      expect(moment.editable_by?(viewer)).to be true
    end

    it 'is false for a viewer when not collaborative' do
      moment.update!(collaborative: false)
      expect(moment.editable_by?(viewer)).to be false
    end

    it 'is false for a stranger' do
      expect(moment.editable_by?(stranger)).to be false
    end
  end

  describe '#locked? / #locked_by / #lock_for! / #release_lock!' do
    it 'toggles locked state' do
      expect(moment.locked?).to be false
      moment.lock_for!(viewer)
      expect(moment.locked?).to be true
      expect(moment.locked_by).to eq(viewer)
      expect(moment.locked_at).to be_present
      moment.release_lock!
      expect(moment.locked?).to be false
      expect(moment.locked_by).to be_nil
    end

    it 'returns nil from locked_by when the holder was deleted' do
      moment.update!(locked_by_id: 999_999)
      expect(moment.locked?).to be true
      expect(moment.locked_by).to be_nil
    end
  end
end
```

**2b. Run to verify it fails**:
```
docker compose -f docker-compose.test.yml run --rm app bundle exec rspec spec/models/moment_spec.rb -e "collaborative locking"
```

**2c. Write implementation** — add to `app/models/moment.rb` (public section, after `owned_by?` ~line 92):

```ruby
  def editable_by?(user)
    owned_by?(user) || (collaborative? && viewer?(user))
  end

  def locked?
    locked_by_id.present?
  end

  def locked_by
    User.find_by(id: locked_by_id)
  end

  def lock_for!(user)
    update!(locked_by_id: user.id, locked_at: Time.current)
  end

  def release_lock!
    update!(locked_by_id: nil, locked_at: nil)
  end
```
(`viewer?` accepts a User or int — `app/models/concerns/viewer.rb:6-9`; `collaborative?` is the Rails boolean predicate.)

**2d. Run to verify it passes**: same as 2b.

**2e. Commit**:
```
git add -A && git commit -m "Add Moment lock lifecycle methods (editable_by?, locked?, locked_by, lock_for!, release_lock!)"
```

---

## Step 3 — MomentLock service (atomic acquire + race)

**File(s)**: `app/services/moment_lock.rb` (new), `spec/services/moment_lock_spec.rb` (new)

**3a. Write failing test** — `spec/services/moment_lock_spec.rb`:

```ruby
# frozen_string_literal: true
describe MomentLock do
  let(:owner)  { create(:user1) }
  let(:viewer) { create(:user2) }
  let(:other)  { create(:user3) }
  let(:moment) { create(:moment, user: owner, viewers: [viewer.id], collaborative: true) }

  describe '.acquire' do
    it 'acquires an unlocked moment for an eligible user' do
      expect(MomentLock.acquire(moment, viewer)).to eq(:acquired)
      expect(moment.reload.locked_by_id).to eq(viewer.id)
    end

    it 're-acquires for the same holder' do
      MomentLock.acquire(moment, viewer)
      expect(MomentLock.acquire(moment, viewer)).to eq(:reacquired)
    end

    it 'reports already_locked when someone else holds it' do
      MomentLock.acquire(moment, viewer)
      expect(MomentLock.acquire(moment, owner)).to eq(:already_locked)
      expect(moment.reload.locked_by_id).to eq(viewer.id)
    end

    it 'refuses an ineligible user' do
      expect(MomentLock.acquire(moment, other)).to eq(:forbidden)
      expect(moment.reload.locked_by_id).to be_nil
    end

    it 'lets exactly one of two concurrent acquires win (race)' do
      results = [viewer, owner].map { |u| MomentLock.acquire(moment, u) }
      expect(results).to contain_exactly(:acquired, :already_locked)
      expect(moment.reload.locked_by_id).to be_present
    end
  end

  describe '.release' do
    it 'releases only when the caller holds the lock' do
      MomentLock.acquire(moment, viewer)
      expect(MomentLock.release(moment, owner)).to be false
      expect(moment.reload.locked_by_id).to eq(viewer.id)
      expect(MomentLock.release(moment, viewer)).to be true
      expect(moment.reload.locked_by_id).to be_nil
    end
  end

  describe '.break!' do
    it 'lets the owner force-clear any lock' do
      MomentLock.acquire(moment, viewer)
      expect(MomentLock.break!(moment, owner)).to be true
      expect(moment.reload.locked_by_id).to be_nil
    end

    it 'refuses a non-owner' do
      MomentLock.acquire(moment, viewer)
      expect(MomentLock.break!(moment, viewer)).to be false
      expect(moment.reload.locked_by_id).to eq(viewer.id)
    end
  end
end
```

**3b. Run to verify it fails** (service missing → `NameError`):
```
docker compose -f docker-compose.test.yml run --rm app bundle exec rspec spec/services/moment_lock_spec.rb
```

**3c. Write implementation** — `app/services/moment_lock.rb`:

```ruby
# frozen_string_literal: true
class MomentLock
  # Single-writer lock lifecycle. The DB row is the source of truth; acquire is a
  # single conditional UPDATE so two concurrent Edit clicks can never both win.
  def self.acquire(moment, user)
    return :forbidden unless moment.editable_by?(user)

    already_mine = moment.locked_by_id == user.id
    rows = Moment.where(id: moment.id)
                 .where('locked_by_id IS NULL OR locked_by_id = ?', user.id)
                 .update_all(locked_by_id: user.id, locked_at: Time.current)
    moment.reload
    return :already_locked if rows.zero?

    already_mine ? :reacquired : :acquired
  end

  def self.release(moment, user)
    rows = Moment.where(id: moment.id, locked_by_id: user.id)
                 .update_all(locked_by_id: nil, locked_at: nil)
    moment.reload
    rows.positive?
  end

  def self.break!(moment, owner)
    return false unless moment.owned_by?(owner)

    moment.release_lock!
    true
  end
end
```

**3d. Run to verify it passes**: same as 3b.

**3e. Commit**:
```
git add -A && git commit -m "Add MomentLock service (atomic acquire/release/break with race safety)"
```

---

## Step 4 — Routes: member lock endpoints

**File(s)**: `config/routes.rb`

**4a. Write failing test** — `spec/routing/moments_lock_routing_spec.rb`:

```ruby
# frozen_string_literal: true
describe 'moment lock routes', type: :routing do
  it { expect(post: '/moments/1/lock').to route_to('moments#lock', id: '1') }
  it { expect(delete: '/moments/1/lock').to route_to('moments#unlock', id: '1') }
  it { expect(post: '/moments/1/break_lock').to route_to('moments#break_lock', id: '1') }
  it { expect(get: '/moments/1/lock_status').to route_to('moments#lock_status', id: '1') }
end
```

**4b. Run to verify it fails**:
```
docker compose -f docker-compose.test.yml run --rm app bundle exec rspec spec/routing/moments_lock_routing_spec.rb
```

**4c. Write implementation** — in `config/routes.rb`, extend the existing `resources :moments do member ... end` (lines 39-48). DELETE must map to `unlock` explicitly (two actions can't share the same `:lock` path):

```ruby
  resources :moments do
    member do
      post :acknowledge_crisis_prevention
      post   :lock
      delete :lock, action: :unlock
      post   :break_lock
      get    :lock_status
    end
    collection do
      post :acknowledge_all_crisis_prevention
      post 'picture', to: 'moments#picture', as: 'picture'
      get 'tagged', defaults: { format: 'json' }
    end
  end
```

**4d. Run to verify it passes**: same as 4b. Also:
```
docker compose -f docker-compose.test.yml run --rm app bundle exec rails routes | grep -E "lock|break_lock"
```
Expect `lock_moment` (POST + DELETE→unlock), `break_lock_moment`, `lock_status_moment`.

**4e. Commit**:
```
git add -A && git commit -m "Add member routes for moment lock/unlock/break_lock/lock_status"
```

---

## Step 5 — MomentsController: param split, enforcement, preseed guard, lock actions

**File(s)**: `app/controllers/moments_controller.rb`, `spec/requests/moments_spec.rb`

This is the largest step; write the failing tests as logical `context`s but implement together (actions and param split are interdependent).

**5a. Write failing tests** — append to `spec/requests/moments_spec.rb`:

```ruby
describe 'collaborative locking (controller)' do
  let(:owner)    { create(:user1) }
  let(:viewer)   { create(:user2) }
  let(:stranger) { create(:user3) }
  let!(:moment)  { create(:moment, user: owner, viewers: [viewer.id], collaborative: true) }

  # Keep request specs offline: stub Pusher (broadcast_lock uses Pusher[channel].trigger).
  before { allow(Pusher).to receive(:[]).and_return(double(trigger: true, authenticate: { auth: 'x' })) }

  describe 'POST #lock' do
    it 'returns 200 and locks for an eligible user' do
      sign_in viewer
      post lock_moment_path(moment)
      expect(response).to have_http_status(:ok)
      expect(moment.reload.locked_by_id).to eq(viewer.id)
    end

    it 'returns 409 with holder info when already locked by another' do
      moment.lock_for!(viewer)
      sign_in owner
      post lock_moment_path(moment)
      expect(response).to have_http_status(:conflict)
      body = JSON.parse(response.body)
      expect(body['locked_by_id']).to eq(viewer.id)
      expect(body['locked_by_name']).to eq(viewer.name)
    end
  end

  describe 'GET #edit' do
    it 'redirects to show with a flash when locked by another' do
      moment.lock_for!(viewer)
      sign_in owner
      get edit_moment_path(moment)
      expect(response).to redirect_to(moment_path(moment))
      expect(flash[:alert]).to be_present
    end

    it 'redirects to show when the user cannot edit at all' do
      sign_in stranger
      get edit_moment_path(moment)
      expect(response).to redirect_to(moment_path(moment))
    end

    it 'renders edit for an eligible user holding the lock' do
      moment.lock_for!(viewer)
      sign_in viewer
      get edit_moment_path(moment)
      expect(response).to render_template(:edit)
    end
  end

  describe 'PATCH #update enforcement' do
    it 'rejects a save with redirect+flash when the caller does not hold the lock' do
      moment.lock_for!(owner) # someone else holds it
      sign_in viewer
      patch moment_path(moment), params: { moment: { name: 'Hacked' } }
      expect(response).to redirect_to(moment_path(moment))
      expect(flash[:alert]).to be_present
      expect(moment.reload.name).not_to eq('Hacked')
    end

    it 'releases the lock on a successful owner save' do
      moment.lock_for!(owner)
      sign_in owner
      patch moment_path(moment), params: { moment: { name: 'Renamed', why: 'still valid' } }
      expect(moment.reload.locked_by_id).to be_nil
    end
  end

  describe 'PATCH #update param scoping' do
    let!(:owner_category) { create(:category, user: owner) }
    let!(:owner_mood)     { create(:mood, user: owner) }

    before do
      moment.categories << owner_category
      moment.moods << owner_mood
    end

    it 'does NOT wipe the owner categories/moods on a collaborator save (v3 guard)' do
      moment.lock_for!(viewer)
      sign_in viewer
      patch moment_path(moment), params: { moment: { name: 'Edited by collaborator', why: 'valid text' } }
      expect(moment.reload.category_ids).to include(owner_category.id)
      expect(moment.reload.mood_ids).to include(owner_mood.id)
      expect(moment.name).to eq('Edited by collaborator')
    end

    it 'ignores owner-only fields in a collaborator payload' do
      moment.lock_for!(viewer)
      sign_in viewer
      patch moment_path(moment), params: { moment: {
        name: 'x', why: 'valid', comment: false, collaborative: false,
        bookmarked: true, resource_recommendations: false, viewers: []
      } }
      m = moment.reload
      expect(m.collaborative).to be true
      expect(m.viewers).to eq([viewer.id])
      expect(m.bookmarked).to be false
    end

    it 'lets a collaborator toggle the owner existing strategies' do
      strat = create(:strategy, user: owner, visible: true)
      moment.lock_for!(viewer)
      sign_in viewer
      patch moment_path(moment), params: { moment: { name: 'x', why: 'valid', strategy: [strat.id.to_s] } }
      expect(moment.reload.strategy_ids).to include(strat.id)
    end

    it 'drops a non-owner strategy id from a collaborator payload' do
      foreign = create(:strategy, user: stranger, visible: true)
      moment.lock_for!(viewer)
      sign_in viewer
      patch moment_path(moment), params: { moment: { name: 'x', why: 'valid', strategy: [foreign.id.to_s] } }
      expect(moment.reload.strategy_ids).not_to include(foreign.id)
    end
  end

  describe 'DELETE #unlock' do
    it 'releases the lock for the holder' do
      moment.lock_for!(viewer)
      sign_in viewer
      delete lock_moment_path(moment)
      expect(moment.reload.locked_by_id).to be_nil
    end
  end

  describe 'POST #break_lock' do
    it 'is forbidden for a non-owner' do
      moment.lock_for!(viewer)
      sign_in viewer
      post break_lock_moment_path(moment)
      expect(response).to have_http_status(:forbidden)
      expect(moment.reload.locked_by_id).to eq(viewer.id)
    end

    it 'lets the owner break the lock' do
      moment.lock_for!(viewer)
      sign_in owner
      post break_lock_moment_path(moment)
      expect(response).to have_http_status(:ok)
      expect(moment.reload.locked_by_id).to be_nil
    end
  end

  describe 'GET #lock_status' do
    it 'returns nil-safe status when unlocked' do
      sign_in viewer
      get lock_status_moment_path(moment)
      body = JSON.parse(response.body)
      expect(body['locked']).to be false
      expect(body['locked_by_id']).to be_nil
    end

    it 'returns holder info when locked' do
      moment.lock_for!(viewer)
      sign_in owner
      get lock_status_moment_path(moment)
      body = JSON.parse(response.body)
      expect(body['locked']).to be true
      expect(body['locked_by_name']).to eq(viewer.name)
    end
  end
end
```

**5b. Run to verify it fails**:
```
docker compose -f docker-compose.test.yml run --rm app bundle exec rspec spec/requests/moments_spec.rb -e "collaborative locking (controller)"
```

**5c. Write implementation** — edit `app/controllers/moments_controller.rb`:

1. Broaden `set_association_variables!` to `:update` and add lock actions to `set_moment`:
```ruby
  before_action :set_moment, only: %i[show edit update destroy picture acknowledge_crisis_prevention lock unlock break_lock lock_status]
  before_action :load_viewers, only: %i[new edit create update picture]
  before_action :set_association_variables!, only: %i[new edit update]
```
Remove the inline `set_association_variables!` calls from `#new` and `#edit`.

2. Add the param constants (top of class, after `include`s):
```ruby
  OWNER_ONLY_FIELDS = [
    :name, :why, :fix, :comment, :draft, :bookmarked,
    :resource_recommendations, :collaborative,
    { category: [], mood: [], viewers: [], strategy: [] }
  ].freeze

  COLLABORATOR_FIELDS = [
    :name, :why, :fix, { strategy: [] }
  ].freeze
```

3. Replace `moment_params` (currently lines 130-135):
```ruby
  def moment_params
    permitted = OWNER_ONLY_FIELDS.dup
    permitted = COLLABORATOR_FIELDS.dup unless @moment&.owned_by?(current_user)
    params.require(:moment).permit(*permitted)
  end
```
   (`#create` builds `@moment` after calling `moment_params`, so `@moment` is nil there and `&.owned_by?` short-circuits to the owner set — the creator is the owner. `empty_array_for` calls `moment_params` a second time; both invocations agree because `@moment` is set by `set_moment` on `:update`.)

4. Update `#edit` (lines 43-46):
```ruby
  def edit
    return redirect_to_path(moment_path(@moment)) unless @moment.editable_by?(current_user)

    if @moment.locked? && @moment.locked_by_id != current_user.id
      flash[:alert] = t('moments.lock.locked_by_other')
      return redirect_to_path(moment_path(@moment))
    end
  end
```

5. Update `#update` (lines 58-64) — enforcement, owner-vs-collaborator branch, release+broadcast on success. **Inlined** (not `shared_update`) because release+broadcast must happen **only on success** while still redirecting to show; this is functionally equivalent to `shared.rb` `format_success`/`format_error`:
```ruby
  def update
    unless @moment.editable_by?(current_user) &&
           (!@moment.locked? || @moment.locked_by_id == current_user.id)
      flash[:alert] = t('moments.lock.lost')
      return redirect_to_path(moment_path(@moment))
    end

    if (publishing? && !@moment.published?) || saving_as_draft?
      @moment.published_at = !saving_as_draft? && Time.zone.now
    end

    if @moment.owned_by?(current_user)
      empty_array_for :viewers, :mood, :strategy, :category
    else
      # collaborator: re-seed the fields they cannot edit so before_save's
      # elements_array_data does not wipe the owner's categories/moods.
      @moment.category = @moment.category_ids.map(&:to_s)
      @moment.mood     = @moment.mood_ids.map(&:to_s)
      # strategy flows from submitted params (the one association they may change)
    end

    if @moment.update(moment_params)
      MomentLock.release(@moment, current_user)
      broadcast_lock(@moment, 'lock_released', broken: false)
      respond_to do |format|
        format.html { redirect_to moment_path(@moment) }
        format.json { render :show, status: :ok, location: @moment }
      end
    else
      respond_to do |format|
        format.html { render :edit }
        format.json { render json: @moment.errors, status: :unprocessable_entity }
      end
    end
  end
```
   > `render :edit` on failure re-runs pickers because `set_association_variables!` is now a before_action on `:update`. `empty_array_for` (`moments_concern.rb:18-22`) is owner-only: it nils an attr only when absent AND a real column — `viewers` is real, so running it on the collaborator path would erase the owner's viewers; the branch prevents that.

6. Scope the **strategy** option list to the owner (V3-3) — modify `associated_strategies` (lines 164-173):
```ruby
  def associated_strategies
    scope_user = @moment&.user || current_user
    strategy_ids = scope_user.strategy_ids
    Strategy.where(user: @viewers).find_each do |strategy|
      strategy_ids << strategy.id if strategy.viewer?(scope_user)
    end
    Strategy.is_visible.where(id: strategy_ids)
            .or(Strategy.where(id: @moment.strategy_ids))
            .order(created_at: :desc)
  end
```
   (For a collaborator `scope_user` is the owner; the owner-scoped `elements_array_data` write, `Strategy.where(user_id: <owner>, id:)`, drops any foreign strategy id.)

7. Add the four lock actions (public, near `acknowledge_crisis_prevention`):
```ruby
  # POST /moments/1/lock
  def lock
    case MomentLock.acquire(@moment, current_user)
    when :acquired, :reacquired
      broadcast_lock(@moment, 'lock_acquired')
      render json: lock_status_payload(@moment), status: :ok
    when :already_locked
      render json: lock_status_payload(@moment), status: :conflict
    else
      head :forbidden
    end
  end

  # DELETE /moments/1/lock
  def unlock
    if MomentLock.release(@moment, current_user)
      broadcast_lock(@moment, 'lock_released', broken: false)
    end
    render json: lock_status_payload(@moment), status: :ok
  end

  # POST /moments/1/break_lock
  def break_lock
    return head :forbidden unless MomentLock.break!(@moment, current_user)

    broadcast_lock(@moment, 'lock_released', broken: true)
    render json: lock_status_payload(@moment), status: :ok
  end

  # GET /moments/1/lock_status
  def lock_status
    render json: lock_status_payload(@moment), status: :ok
  end
```

8. Add the payload helper (private); `broadcast_lock` is implemented in Step 7 — recommend implementing Step 7 in the same commit so the success path broadcasts:
```ruby
  def lock_status_payload(moment)
    holder = moment.locked_by
    {
      locked: moment.locked?,
      locked_by_id: moment.locked_by_id,
      locked_by_name: holder&.name,
      locked_at: moment.locked_at
    }
  end
```

**5d. Run to verify it passes**: same as 5b. Then run the whole file to catch regressions (e.g. `#create`/owner paths still permit the full set):
```
docker compose -f docker-compose.test.yml run --rm app bundle exec rspec spec/requests/moments_spec.rb
```

**5e. Commit**:
```
git add -A && git commit -m "MomentsController: role-based params, lock enforcement + actions, category/mood preseed guard, owner-scoped strategy list"
```

---

## Step 6 — PusherController#auth private-moment authorization

**File(s)**: `app/controllers/pusher_controller.rb`, `spec/requests/pusher_spec.rb`

**6a. Write failing test** — append to `spec/requests/pusher_spec.rb` inside `describe 'auth'`, `context 'when the user is logged in'`:

```ruby
context 'private-moment channel' do
  let(:owner)    { create(:user1) }
  let(:viewer)   { create(:user2) }
  let(:stranger) { create(:user3) }
  let!(:moment)  { create(:moment, user: owner, viewers: [viewer.id], collaborative: true) }

  it 'authenticates a viewer' do
    sign_in viewer
    post pusher_auth_path, params: { channel_name: "private-moment-#{moment.id}", socket_id: '123.456' }
    expect(response).to have_http_status(:ok)
    expect(JSON.parse(response.body)['auth']).to_not be_nil
  end

  it 'authenticates the owner' do
    sign_in owner
    post pusher_auth_path, params: { channel_name: "private-moment-#{moment.id}", socket_id: '123.456' }
    expect(response).to have_http_status(:ok)
  end

  it 'forbids a non-viewer' do
    sign_in stranger
    post pusher_auth_path, params: { channel_name: "private-moment-#{moment.id}", socket_id: '123.456' }
    expect(response).to have_http_status(:forbidden)
  end

  it 'returns 400 for a non-numeric suffix' do
    sign_in viewer
    post pusher_auth_path, params: { channel_name: 'private-moment-abc', socket_id: '123.456' }
    expect(response).to have_http_status(:bad_request)
  end

  it 'returns 404 for a missing moment' do
    sign_in viewer
    post pusher_auth_path, params: { channel_name: 'private-moment-999999', socket_id: '123.456' }
    expect(response).to have_http_status(:not_found)
  end
end
```
(The existing `before` zeroes `Pusher.app_id/key/secret`, so `Pusher[channel].authenticate` returns a signed token with no network call — same as the existing generic-channel test.)

**6b. Run to verify it fails**:
```
docker compose -f docker-compose.test.yml run --rm app bundle exec rspec spec/requests/pusher_spec.rb -e "private-moment channel"
```

**6c. Write implementation** — edit `app/controllers/pusher_controller.rb`:

```ruby
# frozen_string_literal: true
class PusherController < ApplicationController
  protect_from_forgery except: :auth

  MOMENT_LOCK_PREFIX = 'private-moment-'

  def auth
    channel = params[:channel_name].to_s
    return authorize_moment_lock_channel(channel) if channel.start_with?(MOMENT_LOCK_PREFIX)

    errors = {}
    message = [I18n.t('errors.empty_params')]
    errors[:channel_name] = message if params[:channel_name].blank?
    errors[:socket_id] = message if params[:socket_id].blank?

    if errors.empty?
      render json: Pusher[params[:channel_name]].authenticate(params[:socket_id])
    else
      render json: errors, status: :bad_request
    end
  end

  private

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
end
```
   (The `start_with?` guard falls through to the unchanged generic `private-<user_id>` path used by Notifications. The generic 400 keeps its JSON body; the new moment path uses bodyless `head` — tests assert status only.)

**6d. Run to verify it passes**:
```
docker compose -f docker-compose.test.yml run --rm app bundle exec rspec spec/requests/pusher_spec.rb
```

**6e. Commit**:
```
git add -A && git commit -m "PusherController: authorize private-moment-<id> channel per viewer/owner"
```

---

## Step 7 — Broadcasting lock events from the controller

**File(s)**: `app/controllers/moments_controller.rb`, `spec/requests/moments_spec.rb`

If `broadcast_lock` was implemented in Step 5, this step is its dedicated coverage. Otherwise implement now.

**7a. Write failing test** — append to `describe 'collaborative locking (controller)'` in `spec/requests/moments_spec.rb` (use a real spy, overriding the blanket stub for these two):

```ruby
describe 'broadcasts' do
  let(:channel) { double('channel') }
  before { allow(Pusher).to receive(:[]).with("private-moment-#{moment.id}").and_return(channel) }

  it 'broadcasts lock_acquired on lock' do
    expect(channel).to receive(:trigger).with('lock_acquired', hash_including(:locked_by_id))
    sign_in viewer
    post lock_moment_path(moment)
  end

  it 'broadcasts lock_released with broken:true on break_lock' do
    moment.lock_for!(viewer)
    expect(channel).to receive(:trigger).with('lock_released', hash_including(broken: true))
    sign_in owner
    post break_lock_moment_path(moment)
  end
end
```

**7b. Run to verify it fails**:
```
docker compose -f docker-compose.test.yml run --rm app bundle exec rspec spec/requests/moments_spec.rb -e "broadcasts"
```

**7c. Write implementation** — add the private helper to `app/controllers/moments_controller.rb`:

```ruby
  def broadcast_lock(moment, event, broken: nil)
    payload =
      if event == 'lock_acquired'
        lock_status_payload(moment)
      else
        { broken: broken }
      end
    Pusher["private-moment-#{moment.id}"].trigger(event, payload)
  rescue Pusher::Error, StandardError
    # Pusher is a best-effort nudge; the DB is authoritative. Never fail a
    # request because the broadcast could not be delivered.
    nil
  end
```

**7d. Run to verify it passes**: same as 7b, then re-run the full `spec/requests/moments_spec.rb`.

**7e. Commit**:
```
git add -A && git commit -m "Broadcast lock_acquired/lock_released over private-moment channel"
```

---

## Step 8 — Form helper: owner-only collaborative switch + role-based rendering (C1, C4, C5)

**File(s)**: `app/helpers/moments_form_helper.rb`, `spec/helpers/moments_form_helper_spec.rb`

> **C4:** `spec/helpers/moments_form_helper_spec.rb` **already exists**. Do **not** create a new file or redeclare `describe MomentsFormHelper`. **Append** a new nested `describe 'collaborative rendering'` block *inside* the existing top-level `describe MomentsFormHelper do ... end`, right before the trailing `private`/`allow_to_receive` definition (line ~1201). Reuse the existing conventions: the top `before` already assigns `@moment/@viewers/@categories/@moods/@strategies` and `params[:controller] = 'moments'` and calls the custom `allow_to_receive(:current_user, user)` (defined at line 1203 as `allow_any_instance_of(MomentsFormHelper).to receive(...)`). Because the top `before` sets `@moment = moment` from the `let(:moment)`, define a `let(:moment)` inside each new context (as the existing `#new_moment_props`/`#edit_moment_props` contexts do), and stub `controller.action_name` the same way.

**8a. Write failing test** — append inside the existing `describe MomentsFormHelper do` (before the trailing `private`):

```ruby
  describe 'collaborative rendering' do
    let(:owner) { user } # top before already does allow_to_receive(:current_user, user)

    describe '#moment_collaborative' do
      let(:moment) { create(:moment, user: owner, collaborative: true) }

      before { allow(controller).to receive(:action_name).and_return('edit') }

      it 'renders a hidden+switch pair for collaborative, checked from @moment' do
        pair = helper.send(:moment_collaborative)
        hashes = pair.map(&:to_h)
        switch = hashes.find { |h| h[:type] == 'switch' }
        expect(switch[:name]).to eq('moment[collaborative]')
        expect(switch[:checked]).to be true
      end
    end

    describe '#moment_form_inputs role-based rendering' do
      context 'owner' do
        let(:moment) { create(:moment, user: owner, collaborative: true) }

        before { allow(controller).to receive(:action_name).and_return('edit') }

        it 'includes collaborative + category for the owner' do
          names = helper.moment_form_inputs(edit: true).map { |h| h[:name] }
          expect(names).to include('moment[collaborative]')
          expect(names).to include('moment[category][]')
        end
      end

      context 'non-owner collaborator' do
        let(:collab_owner) { create(:user1) }
        let(:moment) { create(:moment, user: collab_owner, viewers: [owner.id], collaborative: true) }

        before { allow(controller).to receive(:action_name).and_return('edit') }

        it 'renders only name/why/fix + a toggle-only strategy group with a real name' do
          inputs = helper.moment_form_inputs(edit: true)
          names = inputs.map { |h| h[:name] }
          expect(names).to include('moment[name]')
          expect(names).to include('moment[why]')
          # no owner-only fields
          expect(names).not_to include('moment[category][]')
          expect(names).not_to include('moment[mood][]')
          expect(names).not_to include('moment[viewers][]')
          expect(names).not_to include('moment[collaborative]')
          expect(names).not_to include('moment[comment]')
          # strategy present as a checkboxGroup (NOT quickCreate), and every
          # checkbox carries an explicit name so it actually posts (C1).
          strategy = inputs.find { |h| h[:name] == 'moment[strategy]' }
          expect(strategy).to be_present
          expect(strategy[:type]).to eq('checkboxGroup')
          expect(strategy[:type]).not_to eq('quickCreate')
          strategy[:checkboxes].each do |cb|
            expect(cb[:name]).to eq('moment[strategy][]')
          end
        end
      end
    end
  end
```

> **C5 note:** these assertions index `[:name]`, `[:type]`, `[:checkboxes]` on the output of `moment_form_inputs`, which ends `inputs.flatten.map(&:to_h)`. Verified `FormInput#to_h` returns `@attributes` = `{ id:, type:, name:, label: }.merge(extra)` — always has `:name` (nil-safe). The switch pair flattens to two hashes both with `name: 'moment[collaborative]'`, so the owner positive / collaborator negative name assertions are correct.

**8b. Run to verify it fails**:
```
docker compose -f docker-compose.test.yml run --rm app bundle exec rspec spec/helpers/moments_form_helper_spec.rb -e "collaborative rendering"
```

**8c. Write implementation** — edit `app/helpers/moments_form_helper.rb`:

1. Add `moment_collaborative` (mirrors `moment_comment`, lines 91-95):
```ruby
  def moment_collaborative
    switch_input_props('collaborative', 'moments.form.collaborative_question',
                       checked: @moment.collaborative,
                       info: t('moments.form.collaborative_info'))
  end
```

2. **C1 fix** — add a checkbox builder that carries an explicit per-checkbox `name` (the missing piece), plus a toggle-only strategy input. Model it on `groups_form_helper.rb:48-57` (which sets `name: 'group[leader][]'` on each checkbox):
```ruby
  # Like checkboxes_for, but adds an explicit per-checkbox `name` so the
  # rendered <input> actually posts moment[strategy][]. InputCheckboxGroup
  # reads name from EACH checkbox (InputCheckboxGroup.jsx renders
  # name={checkbox.name}), not from the group — without this the checkboxes
  # would submit nothing.
  def strategy_toggle_checkboxes
    checkboxes_for(@strategies).map do |cb|
      cb.merge(name: 'moment[strategy][]')
    end
  end

  def moment_strategy_toggle
    base_input_props('strategy', 'checkboxGroup', 'strategies.plural', group: true)
      .with_attributes(checkboxes: strategy_toggle_checkboxes, dark: true)
  end
```
   (`base_input_props('strategy', ..., group: true)` sets the group `name: 'moment[strategy][]'` and `id: 'moment_strategy'`; the per-checkbox `name` above is what actually drives submission. `checkboxGroup` is a supported `Input` type — `client/app/components/Input/index.jsx` — with precedent in `groups_form_helper.rb`/`medications_form_helper.rb`.)

3. Split `moment_form_inputs` by role (ownership via `current_user`, available in helpers; note `@moment.new_record?` ⇒ creator is owner):
```ruby
  def moment_form_inputs(edit: false)
    owner = @moment.new_record? || @moment.owned_by?(current_user)
    inputs = owner ? owner_moment_inputs(edit) : collaborator_moment_inputs
    inputs.flatten.map(&:to_h)
  end

  def owner_moment_inputs(edit)
    [
      moment_name,
      moment_why,
      moment_fix,
      moment_category,
      moment_mood,
      moment_strategy,
      get_viewers_input(@viewers, 'moment', 'moments', @moment),
      moment_comment,
      moment_collaborative,
      moment_publishing(edit),
      moment_bookmarked,
      moment_display_resources
    ]
  end

  def collaborator_moment_inputs
    [
      moment_name,
      moment_why,
      moment_fix,
      moment_strategy_toggle
    ]
  end
```
   > The owner form now includes the new `moment_collaborative` switch. **This changes the output of the existing `#new_moment_props` / `#edit_moment_props` expectation specs** (they assert an exact `inputs:` array). Update those two large `eq(...)` fixtures to insert the collaborative hidden+switch pair (mirroring the `moment_comment` pair) between the viewers/comment and publishing entries, matching the order in `owner_moment_inputs`. Run the full helper spec (8d) and fix the fixtures until green.

**8d. Run to verify it passes**:
```
docker compose -f docker-compose.test.yml run --rm app bundle exec rspec spec/helpers/moments_form_helper_spec.rb
```
(Runs the whole file so the updated `#new_moment_props`/`#edit_moment_props` fixtures are validated too.)

**8e. Commit**:
```
git add -A && git commit -m "Form helper: owner-only collaborative switch + role-based inputs; toggle-only strategy group with per-checkbox name"
```

---

## Step 9 — i18n keys

**File(s)**: `config/locales/en.yml`

**9a.** (verification instead of unit test) — keys live under `moments.form` (block starts `config/locales/en.yml:344`). Add a sibling `moments.lock` block for controller flashes + widget. Also confirm `common.actions.cancel` exists (used by MomentEditGuard in Step 11); if missing, add `cancel: Cancel` under `common.actions`.

**9c. Write implementation** — under `moments.form:` add:
```yaml
      collaborative_question: Allow collaborators to edit this moment?
      collaborative_info: Viewers you have added can edit this moment one at a time
```
And a sibling `lock:` block under `moments:` (same indentation as `form:`):
```yaml
    lock:
      locked_by_other: This moment is being edited by someone else right now.
      lost: Your edit could not be saved because the lock was released or your access changed.
      editing_now: '%{name} is editing this moment right now'
      editing_now_generic: This moment is being edited right now
      editing_since: 'Editing since %{time}'
      edit: Edit
      break: Break lock
      resume: Resume editing
      release: Release
      editing_in_another_tab: You are editing this in another tab or window
      taken_toast: Someone else just started editing this moment.
      broken_toast: The owner ended your editing session.
```
If `common.actions.cancel` is absent, add `cancel: Cancel` under `common.actions`.

**9d. Verify**:
```
docker compose -f docker-compose.test.yml run --rm app bundle exec rails runner "puts I18n.t('moments.form.collaborative_question'); puts I18n.t('moments.lock.editing_now', name: 'Ana'); puts I18n.t('moments.lock.break'); puts I18n.t('common.actions.cancel')"
```
Expect the strings, no "translation missing". (The frontend i18n bundle is rebuilt by `yarn build:i18n`, which the Jest `test` script runs.)

**9e. Commit**:
```
git add -A && git commit -m "Add i18n keys for collaborative switch and lock UI"
```

---

## Step 10 — Frontend: MomentLock widget (show page)

**File(s)**: `client/app/widgets/MomentLock/index.jsx` (new), `client/app/widgets/MomentLock/__tests__/MomentLock.spec.jsx` (new)

**10a. Write failing test** — `client/app/widgets/MomentLock/__tests__/MomentLock.spec.jsx`:

```jsx
// @flow
import React from 'react';
import {
  render, screen, waitFor, fireEvent,
} from '@testing-library/react';
import { fetchWrapper } from 'utils/fetchWrapper';
import { Utils } from 'utils';
import { MomentLock } from 'widgets/MomentLock';

const makeChannel = () => {
  const handlers = {};
  return {
    bind: (event, cb) => { handlers[event] = cb; },
    unbind: () => {},
    emit: (event, data) => handlers[event] && handlers[event](data),
    handlers,
  };
};

const baseProps = {
  momentId: 42,
  channel: 'private-moment-42',
  isOwner: false,
  editPath: '/moments/42/edit',
};

describe('MomentLock', () => {
  let channel;
  beforeEach(() => {
    channel = makeChannel();
    jest.spyOn(Utils, 'getPusher').mockReturnValue({ subscribe: () => channel, unsubscribe: () => {} });
  });
  afterEach(() => jest.restoreAllMocks());

  it('shows Edit when unlocked and calls GET /lock_status on mount', async () => {
    const getSpy = jest.spyOn(fetchWrapper, 'get')
      .mockResolvedValue({ data: { locked: false, locked_by_id: null } });
    render(<MomentLock {...baseProps} />);
    await waitFor(() => expect(getSpy).toHaveBeenCalledWith('/moments/42/lock_status'));
    expect(screen.getByText('Edit')).toBeInTheDocument();
  });

  it('shows a locked-by-other banner (no Break lock for non-owner)', async () => {
    jest.spyOn(fetchWrapper, 'get')
      .mockResolvedValue({ data: { locked: true, locked_by_id: 7, locked_by_name: 'Ana' } });
    render(<MomentLock {...baseProps} />);
    await waitFor(() => expect(screen.getByText(/Ana is editing/i)).toBeInTheDocument());
    expect(screen.queryByText('Break lock')).not.toBeInTheDocument();
  });

  it('shows Break lock for the owner when locked by other, generic banner when holder nil', async () => {
    jest.spyOn(fetchWrapper, 'get')
      .mockResolvedValue({ data: { locked: true, locked_by_id: 9, locked_by_name: null } });
    render(<MomentLock {...baseProps} isOwner />);
    await waitFor(() => expect(screen.getByText(/being edited right now/i)).toBeInTheDocument());
    expect(screen.getByText('Break lock')).toBeInTheDocument();
  });

  it('flips banner on lock_acquired then lock_released Pusher events', async () => {
    jest.spyOn(fetchWrapper, 'get')
      .mockResolvedValue({ data: { locked: false, locked_by_id: null } });
    render(<MomentLock {...baseProps} />);
    await waitFor(() => expect(screen.getByText('Edit')).toBeInTheDocument());
    channel.emit('lock_acquired', { locked_by_id: 7, locked_by_name: 'Ana' });
    await waitFor(() => expect(screen.getByText(/Ana is editing/i)).toBeInTheDocument());
    channel.emit('lock_released', { broken: false });
    await waitFor(() => expect(screen.getByText('Edit')).toBeInTheDocument());
  });

  it('Edit click POST /lock → 200 navigates', async () => {
    jest.spyOn(fetchWrapper, 'get')
      .mockResolvedValue({ data: { locked: false, locked_by_id: null } });
    const postSpy = jest.spyOn(fetchWrapper, 'post')
      .mockResolvedValue({ data: { locked: true, locked_by_id: 1 } });
    delete window.location;
    window.location = { href: '' };
    render(<MomentLock {...baseProps} />);
    await waitFor(() => screen.getByText('Edit'));
    fireEvent.click(screen.getByText('Edit'));
    await waitFor(() => expect(postSpy).toHaveBeenCalledWith('/moments/42/lock'));
    await waitFor(() => expect(window.location.href).toBe('/moments/42/edit'));
  });

  it('Edit click POST /lock → 409 stays and toasts', async () => {
    jest.spyOn(fetchWrapper, 'get')
      .mockResolvedValue({ data: { locked: false, locked_by_id: null } });
    jest.spyOn(fetchWrapper, 'post').mockRejectedValue(new Error('conflict'));
    delete window.location;
    window.location = { href: '/moments/42' };
    render(<MomentLock {...baseProps} />);
    await waitFor(() => screen.getByText('Edit'));
    fireEvent.click(screen.getByText('Edit'));
    await waitFor(() => expect(screen.getByText('Edit')).toBeInTheDocument());
    expect(window.location.href).toBe('/moments/42');
  });
});
```

**10b. Run to verify it fails**:
```
cd client && yarn build:i18n && NODE_PATH=./app jest widgets/MomentLock
```

**10c. Write implementation** — `client/app/widgets/MomentLock/index.jsx` (follow `Notifications`/`CrisisPrevention` patterns):

```jsx
// @flow
import React, { useState, useEffect, useCallback } from 'react';
import type { Node } from 'react';
import { fetchWrapper } from 'utils/fetchWrapper';
import { Utils } from 'utils';
import { I18n } from 'libs/i18n';
import Toast from 'components/Toast';

export type LockStatus = {
  locked: boolean,
  locked_by_id: ?number,
  locked_by_name: ?string,
  locked_at?: ?string,
};

export type Props = {
  momentId: number,
  channel: string,
  isOwner: boolean,
  editPath: string,
};

const POLL_MS = 20000;

export const MomentLock = ({
  momentId, channel, isOwner, editPath,
}: Props): Node => {
  const [status, setStatus] = useState<LockStatus>({ locked: false, locked_by_id: null, locked_by_name: null });
  const [toast, setToast] = useState<?string>(null);

  const fetchStatus = useCallback(() => fetchWrapper
    .get(`/moments/${momentId}/lock_status`)
    .then((res: any) => { if (res && res.data) setStatus(res.data); })
    .catch(() => {}), [momentId]);

  useEffect(() => {
    Utils.setCsrfToken();
    fetchStatus();
    const pusher = Utils.getPusher();
    let ch = null;
    if (pusher) {
      ch = pusher.subscribe(channel);
      ch.bind('lock_acquired', (data: any) => setStatus({ locked: true, ...data }));
      ch.bind('lock_released', () => setStatus({ locked: false, locked_by_id: null, locked_by_name: null }));
    }
    const poll = setInterval(fetchStatus, POLL_MS);
    return () => {
      clearInterval(poll);
      if (ch) ch.unbind();
      if (pusher && pusher.unsubscribe) pusher.unsubscribe(channel);
    };
  }, [channel, fetchStatus]);

  const onEdit = () => {
    fetchWrapper.post(`/moments/${momentId}/lock`)
      .then(() => { window.location.href = editPath; })
      .catch(() => {
        setToast(I18n.t('moments.lock.taken_toast'));
        fetchStatus();
      });
  };

  const onBreak = () => {
    fetchWrapper.post(`/moments/${momentId}/break_lock`)
      .then(() => fetchStatus())
      .catch(() => {});
  };

  const toastNode = toast ? <Toast text={toast} /> : null;

  if (!status.locked) {
    return (
      <div>
        {toastNode}
        <button type="button" className="buttonDarkS" onClick={onEdit}>
          {I18n.t('moments.lock.edit')}
        </button>
      </div>
    );
  }

  const banner = status.locked_by_name
    ? I18n.t('moments.lock.editing_now', { name: status.locked_by_name })
    : I18n.t('moments.lock.editing_now_generic');

  return (
    <div aria-live="polite">
      {toastNode}
      <p>{banner}</p>
      {isOwner && (
        <button type="button" className="buttonGhostXS" onClick={onBreak}>
          {I18n.t('moments.lock.break')}
        </button>
      )}
    </div>
  );
};

export default (props: Props): Node => <MomentLock {...props} />;
```
> Verify `Toast` import against `client/app/components/Toast` (registered in `registration.js:30`); if it exports differently or its prop is not `text`, adapt spec + component together.

**10d. Run to verify it passes**: same as 10b.

**10e. Commit**:
```
git add -A && git commit -m "Add MomentLock show-page widget (states, Pusher subscribe, GET lock_status, poll, Edit->POST /lock)"
```

---

## Step 11 — Frontend: MomentEditGuard (edit page) (C2)

**File(s)**: `client/app/widgets/MomentEditGuard/index.jsx` (new), `client/app/widgets/MomentEditGuard/__tests__/MomentEditGuard.spec.jsx` (new)

> **C2:** The autosave localStorage key is **not** id-scoped. `client/app/utils/useAutoSave.js:4,9-12,27` derives it as `ifme_autosave_` + the first URL path segment (`/moments/42/edit` → `moments`), and `clearSavedData()` (`useAutoSave.js:53-59`) does `localStorage.removeItem(storageKey)`. So the correct key is `ifme_autosave_moments` for every moments form. The guard therefore takes **no** `autosaveKey` prop; it derives the key from the current path segment (equivalently, hardcode the `moments` segment via the constant). Acknowledged side effect: clearing `ifme_autosave_moments` clears the shared new-moment draft too — acceptable because clearing only happens on a **broken lock** (the editor's session was force-ended, the draft is no longer wanted).

**11a. Write failing test** — `client/app/widgets/MomentEditGuard/__tests__/MomentEditGuard.spec.jsx`:

```jsx
// @flow
import React from 'react';
import {
  render, screen, waitFor, fireEvent,
} from '@testing-library/react';
import { fetchWrapper } from 'utils/fetchWrapper';
import { Utils } from 'utils';
import { MomentEditGuard } from 'widgets/MomentEditGuard';

const makeChannel = () => {
  const handlers = {};
  return {
    bind: (e, cb) => { handlers[e] = cb; },
    unbind: () => {},
    emit: (e, d) => handlers[e] && handlers[e](d),
  };
};

const props = { momentId: 42, channel: 'private-moment-42', showPath: '/moments/42' };

describe('MomentEditGuard', () => {
  let channel;
  beforeEach(() => {
    channel = makeChannel();
    jest.spyOn(Utils, 'getPusher').mockReturnValue({ subscribe: () => channel, unsubscribe: () => {} });
    document.body.innerHTML = '<form id="editForm"><input name="moment[name]" /></form>';
  });
  afterEach(() => { jest.restoreAllMocks(); document.body.innerHTML = ''; });

  it('renders a Cancel control', () => {
    render(<MomentEditGuard {...props} />);
    expect(screen.getByText('Cancel')).toBeInTheDocument();
  });

  it('Cancel → DELETE /lock then navigates to show', async () => {
    const delSpy = jest.spyOn(fetchWrapper, 'delete').mockResolvedValue({ data: {} });
    delete window.location; window.location = { href: '' };
    render(<MomentEditGuard {...props} />);
    fireEvent.click(screen.getByText('Cancel'));
    await waitFor(() => expect(delSpy).toHaveBeenCalledWith('/moments/42/lock'));
    await waitFor(() => expect(window.location.href).toBe('/moments/42'));
  });

  it('on lock_released{broken:true} clears the real autosave key, disables form, navigates back', async () => {
    const removeSpy = jest.spyOn(Storage.prototype, 'removeItem');
    delete window.location; window.location = { href: '' };
    render(<MomentEditGuard {...props} />);
    channel.emit('lock_released', { broken: true });
    await waitFor(() => expect(removeSpy).toHaveBeenCalledWith('ifme_autosave_moments'));
    const form: any = document.getElementById('editForm');
    expect(form.querySelector('input').disabled).toBe(true);
    await waitFor(() => expect(window.location.href).toBe('/moments/42'));
  });
});
```

**11b. Run to verify it fails**:
```
cd client && NODE_PATH=./app jest widgets/MomentEditGuard
```

**11c. Write implementation** — `client/app/widgets/MomentEditGuard/index.jsx`. Derive the key exactly like `useAutoSave.js` (prefix + first path segment):

```jsx
// @flow
import React, { useEffect } from 'react';
import type { Node } from 'react';
import { fetchWrapper } from 'utils/fetchWrapper';
import { Utils } from 'utils';
import { I18n } from 'libs/i18n';

export type Props = {
  momentId: number,
  channel: string,
  showPath: string,
};

// Mirror useAutoSave.js: key = 'ifme_autosave_' + first path segment.
// /moments, /moments/42, /moments/42/edit → all share 'ifme_autosave_moments'.
const AUTOSAVE_PREFIX = 'ifme_autosave_';
const autosaveKeyFor = (path: string): string => {
  const segment = path.split('/').filter(Boolean)[0];
  return `${AUTOSAVE_PREFIX}${segment || 'form'}`;
};

export const MomentEditGuard = ({
  momentId, channel, showPath,
}: Props): Node => {
  const clearAutosave = () => {
    try {
      window.localStorage.removeItem(autosaveKeyFor(window.location.pathname));
    } catch (e) { /* ignore */ }
  };

  const disableForm = () => {
    const form = document.querySelector('form');
    if (!form) return;
    form.querySelectorAll('input, textarea, select, button').forEach((el: any) => {
      el.disabled = true; // eslint-disable-line no-param-reassign
    });
  };

  useEffect(() => {
    Utils.setCsrfToken();
    const pusher = Utils.getPusher();
    let ch = null;
    if (pusher) {
      ch = pusher.subscribe(channel);
      ch.bind('lock_released', (data: any) => {
        if (data && data.broken) {
          clearAutosave();
          disableForm();
          window.location.href = showPath;
        }
      });
    }
    return () => {
      if (ch) ch.unbind();
      if (pusher && pusher.unsubscribe) pusher.unsubscribe(channel);
    };
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [channel]);

  const onCancel = () => {
    fetchWrapper.delete(`/moments/${momentId}/lock`).finally(() => {
      window.location.href = showPath;
    });
  };

  return (
    <button type="button" className="buttonGhostS" onClick={onCancel}>
      {I18n.t('common.actions.cancel')}
    </button>
  );
};

export default (props: Props): Node => <MomentEditGuard {...props} />;
```
> The test runs under jsdom where `window.location.pathname` defaults to `/` — so the test explicitly asserts the derived key equals `ifme_autosave_moments`; if jsdom's pathname is not `/moments/...`, set `window.location = { pathname: '/moments/42/edit', href: '' }` in the third test's setup so `autosaveKeyFor` yields `moments`. (Alternatively hardcode the `moments` segment, since this widget only ever mounts on moment edit pages — either is acceptable; keep the test and code in sync.)

**11d. Run to verify it passes**: same as 11b.

**11e. Commit**:
```
git add -A && git commit -m "Add MomentEditGuard: Cancel->DELETE /lock, react to broken lock (clear real autosave key + disable form + redirect)"
```

---

## Step 12 — Register the new widgets

**File(s)**: `client/app/startup/registration.js`

No dedicated unit test (wiring file). Verify by building the test bundle.

**12c. Write implementation** — in `client/app/startup/registration.js`, add imports (~line 37):
```js
import MomentLock from 'widgets/MomentLock';
import MomentEditGuard from 'widgets/MomentEditGuard';
```
and add both to the `ReactOnRails.register({ ... })` object:
```js
  MomentLock,
  MomentEditGuard,
```

**12d. Verify** the bundle compiles:
```
cd client && yarn build:test
```
Expect a successful webpack build with no "Cannot resolve" errors. Then the full Jest suite:
```
cd client && yarn test
```

**12e. Commit**:
```
git add -A && git commit -m "Register MomentLock and MomentEditGuard with react_on_rails"
```

---

## Step 13 — show.html.erb: lock widget outside owner-only block + suppress duplicate owner Edit

**File(s)**: `app/views/moments/show.html.erb`

Verified: `show.html.erb:76` wraps the actions box in `<% if @moment.owned_by?(current_user) %>`, so a non-owner never sees `StoryActions`. Restructure so the widget renders outside that block.

**13a. Write failing test** — append to `spec/requests/moments_spec.rb` under the collaborative controller describe:

```ruby
describe 'show page lock widget' do
  it 'renders the MomentLock component for an eligible non-owner on a collaborative moment' do
    sign_in viewer
    get moment_path(moment)
    expect(response.body).to include('MomentLock')
    expect(response.body).to include("private-moment-#{moment.id}")
  end

  it 'does not render MomentLock for a non-collaborative moment' do
    moment.update!(collaborative: false)
    sign_in owner
    get moment_path(moment)
    expect(response.body).not_to include('MomentLock')
  end
end
```

**13b. Run to verify it fails**:
```
docker compose -f docker-compose.test.yml run --rm app bundle exec rspec spec/requests/moments_spec.rb -e "show page lock widget"
```

**13c. Write implementation** — edit `app/views/moments/show.html.erb`:

1. Insert the widget **outside** the owner-only block (before the `owned_by?` action box at line 76):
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

2. Suppress the duplicate owner **Edit** link inside `StoryActions` for collaborative moments. **Prefer building the actions hash in a `<% %>` block** (cleaner than a `**(...)` merge in an ERB props hash):
```erb
<% actions = {}
   actions[:edit] = { link: edit_moment_path(@moment), name: t('common.actions.edit') } unless @moment.collaborative?
   actions[:delete] = {
     name: t('common.actions.delete'),
     link: url_for(@moment),
     dataMethod: 'delete',
     dataConfirm: t('common.actions.confirm')
   }
   actions[:viewers] = get_viewer_list(@moment.viewers, nil) %>
<%= react_component('StoryActions', props: {
  dark: true,
  actions: actions,
  storyName: @moment.name
}) %>
```

**13d. Run to verify it passes**: same as 13b.

**13e. Commit**:
```
git add -A && git commit -m "show.html.erb: render MomentLock for eligible collaborators; hide duplicate owner Edit on collaborative moments"
```

---

## Step 14 — edit.html.erb: mount MomentEditGuard alongside the Form

**File(s)**: `app/views/moments/edit.html.erb`

**14a. Write failing test** — append to `spec/requests/moments_spec.rb`:

```ruby
describe 'edit page guard' do
  it 'mounts MomentEditGuard for a collaborator holding the lock' do
    moment.lock_for!(viewer)
    sign_in viewer
    get edit_moment_path(moment)
    expect(response.body).to include('MomentEditGuard')
    expect(response.body).to include("private-moment-#{moment.id}")
  end

  it 'does not mount the guard for a non-collaborative moment edited by its owner' do
    moment.update!(collaborative: false)
    sign_in owner
    get edit_moment_path(moment)
    expect(response.body).not_to include('MomentEditGuard')
  end
end
```

**14b. Run to verify it fails**:
```
docker compose -f docker-compose.test.yml run --rm app bundle exec rspec spec/requests/moments_spec.rb -e "edit page guard"
```

**14c. Write implementation** — edit `app/views/moments/edit.html.erb`. Note: **no `autosaveKey` prop** (C2 — the guard derives the segment-scoped key itself):
```erb
<% title "#{t('common.actions.edit_instance', instance: @moment.name)}" %>
<% if @moment.collaborative? %>
  <%= react_component('MomentEditGuard', props: {
    momentId: @moment.id,
    channel: "private-moment-#{@moment.id}",
    showPath: moment_path(@moment)
  }) %>
<% end %>
<%= react_component('Form', props: edit_moment_props) %>
```

**14d. Run to verify it passes**: same as 14b.

**14e. Commit**:
```
git add -A && git commit -m "edit.html.erb: mount MomentEditGuard for collaborative moments"
```

---

## Step 15 — Autosave deferral (defer draft clear to confirmed success) (C2)

**File(s)**: `client/app/components/Form/index.jsx`, plus the existing Form spec.

Design §4/§5 (V3-4): the `Form` clears its localStorage draft in `onSubmit` (`Form/index.jsx` `clearSavedData()`) before the server confirms. On a rejected save (lost lock → redirect to show) that loses the collaborator's typed draft. Fix: **stop the eager clear**.

> **C2 + review suggestion:** Per review, take the **simpler** route mandated by the design's only hard requirement (a *rejected* save must not lose the draft): **just remove the eager `clearSavedData()` in `Form/index.jsx`.** The draft (key `ifme_autosave_moments`, per `useAutoSave.js`) then survives a rejected save and is offered again by the restore banner on the next edit visit; it is cleared by the user (restore-banner Dismiss) or overwritten on the next successful save. **Do not** add a `clearAutosaveOnShow` marker/hook/util — that approach is dropped (it added a fragile startup hook and a shared-key clear on every show). This keeps Step 15 deterministic.

**15a. Write failing test** — add to the existing Form spec (find it: `ls client/app/components/Form/__tests__ 2>/dev/null` or `grep -rl "components/Form" client/app/**/*.spec.jsx`). Assert `onSubmit` no longer clears the draft:

```jsx
it('does NOT clear the autosave draft on submit (deferred to confirmed success)', () => {
  const clearSpy = jest.spyOn(Storage.prototype, 'removeItem');
  // render a valid Form, fill required fields, submit (mirror the existing Form submit test setup).
  // fireEvent.submit(form)
  expect(clearSpy).not.toHaveBeenCalled();
});
```

**15b. Run to verify it fails**:
```
cd client && NODE_PATH=./app jest components/Form
```

**15c. Write implementation** — in `client/app/components/Form/index.jsx` `onSubmit`, remove the eager `clearSavedData()` in the success branch (keep `isSubmittedRef.current = true`):
```js
    } else {
      isSubmittedRef.current = true;
      // Draft is preserved through submit: a server-side rejection (e.g. a lost
      // collaborative lock → redirect to show) must not lose the typed draft.
      // The draft is offered again by the restore banner on the next edit visit,
      // and overwritten on the next successful save.
    }
```
(No new files, no marker, no startup hook — the `clearAutosaveOnShow` idea from v1 is dropped.)

**15d. Run to verify it passes**: same as 15b (and confirm no other existing Form test depended on the eager clear; if one does, update it to the deferred semantics).

**15e. Commit**:
```
git add -A && git commit -m "Defer autosave draft clear (preserve draft on rejected collaborator save)"
```

---

## Step 16 — Final verification: full suites + manual 2-session E2E

**File(s)**: none (verification only)

**16a. Full RSpec suite**:
```
docker compose -f docker-compose.test.yml run --rm app bundle exec rspec
```
Expect all green. Common culprit for a failure: a spec elsewhere posting a `moment` payload now hitting the role-based param split (confirm `#create`/owner paths still permit the full set) or the updated `#new_moment_props`/`#edit_moment_props` helper fixtures (Step 8).

**16b. Full Jest suite + Flow**:
```
cd client && yarn test
cd client && yarn lint:flow
```
Expect green Jest (respecting `package.json` coverage thresholds) and no Flow errors in the new widgets.

**16c. Manual 2-session end-to-end** (dev app up via `docker compose up`, real Pusher creds):
1. As **owner**: create a Moment, add User B (viewer), edit → toggle **Allow collaborators to edit this moment?** on → save. Confirm `collaborative` persists.
2. **Session A (owner)** and **Session B (viewer)** open the show page. Confirm both see the **Edit** affordance (MomentLock widget).
3. **B clicks Edit** → navigates to edit; **A's banner flips live** to "Plum Blossom is editing this moment right now" (`lock_acquired`); A (owner) sees **Break lock**.
4. **B edits name/why/fix and toggles one of the owner's strategies → Save.** Confirm: save succeeds, redirect to show, A's banner clears live (`lock_released`), **owner's categories & moods unchanged** (V3 preseed guard), and the toggled strategy persisted (C1 — the checkbox actually posted `moment[strategy][]`).
5. **Lost-lock path**: B clicks Edit again (locks). A clicks **Break lock**. Confirm B's edit page disables the form + redirects to show, and **B's typed draft is preserved** (re-open edit → restore banner offers it) — verify the draft under localStorage key `ifme_autosave_moments`.
6. **Stale save**: B holds lock, A breaks it, B (stale tab) submits → server redirects B to show with the lost-lock flash, **no overwrite**.
7. **Tab-close**: B clicks Edit (locks), closes the tab without Save/Cancel. Confirm the lock **stays held** (no TTL/beacon); A recovers via **Break lock**.
8. **Non-collaborative moment**: no widget, no channel subscribe, owner-only edit as before.
9. **Authorization**: a stranger cannot open `/moments/:id/edit` (redirect to show) nor subscribe to `private-moment-<id>` (403 from `/pusher/auth`).

**16e. Final commit** (if any doc/lint touch-ups):
```
git add -A && git commit -m "Realtime collaborative moment locking: final verification pass"
```

---

## Coverage map (design section → steps)

| Design section | Step(s) |
|---|---|
| §1 migration + columns + USER_DATA_ATTRIBUTES | 1 |
| §1 model methods (editable_by?/locked?/locked_by/lock_for!/release_lock!) | 2 |
| §1 category/mood preservation guard | 5 (controller preseed) + 5a tests |
| §2 routes | 4 |
| §2 MomentLock service (acquire/release/break!) + §5 race | 3 |
| §2 params split OWNER_ONLY vs COLLABORATOR + enforcement + empty_array_for owner-only + set_association_variables! on :update | 5 |
| §2 owner-scoped strategy list (V3-3) | 5 (associated_strategies) |
| §2 moment_collaborative helper | 8 |
| §2/§4 collaborator toggle-only strategy input with real per-checkbox name (C1) | 8 |
| §3 PusherController private-moment auth | 6 |
| §3/§2 broadcasting lock_acquired/lock_released | 7 (+ Step 5 call sites) |
| §4 MomentLock widget | 10 |
| §4 MomentEditGuard (real autosave key, C2) | 11 |
| §4 register widgets | 12 |
| §4 show restructuring + duplicate-edit suppression | 13 |
| §4 edit page guard mount + role-based form rendering | 8 (helper) + 14 (view) |
| §4/§5 autosave deferral (V3-4, C2) | 15 |
| §6 testing (unit/request/jest) | inline in every step; §16 full-suite + manual |
| §5 edge cases (race, lost lock, deleted holder, permission change) | 3, 5, 10, 16 |
