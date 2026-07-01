# Plan: Real-Time Collaborative Moment Editing with Locking

**Goal**: Let a Moment owner opt a Moment into collaborative editing so the owner and its viewers can edit it one-at-a-time behind an exclusive DB lock, with real-time "being edited now" feedback over Pusher and no time-based expiry.

**Architecture**: DB lock columns (`collaborative` bool, `locked_by_id` bigint indexed, `locked_at` datetime) live directly on `moments` (one editor ⇒ no lock table). Owner opts in per-Moment via a new `collaborative` boolean (mirrors the existing `comment` flag). A non-owner collaborator may edit **only** `name`/`why`/`fix` (narrative text) and **toggle the owner's existing strategies** — never category/mood/viewers/collaborative/comment/publishing/bookmarked/resource_recommendations. Locks are acquired by an atomic conditional `update_all` and released only by the original editor (keyed on user id — Save/Cancel/explicit release) or force-broken by the owner; **no TTL, no heartbeat, no `beforeunload` beacon**. Realtime is a Pusher **private** channel `private-moment-<numeric id>`; the DB is the source of truth and Pusher events are only nudges. Save conflicts on the native form POST are handled server-side with redirect-to-show + flash (no client-catchable 409 on the form save; the `/lock` acquire endpoint is JSON and *does* return 409).

**Tech Stack**: Ruby on Rails 7, RSpec + FactoryBot, react_on_rails + Webpacker (`client/`), Jest + Flow, Pusher.

---

## Environment & command conventions (verified against this repo)

- **This repo has no local Ruby/bundle on PATH.** RSpec runs inside Docker. Use the test compose file:
  ```
  docker compose -f docker-compose.test.yml run --rm app bundle exec rspec <path>
  ```
  (`docker-compose.test.yml` runs `bundle exec rspec` against `postgres://postgres:password@db:5432/ifme_test`, `RAILS_ENV=test`.) The `db` service must be up; `run` brings up `depends_on` automatically. All RSpec commands below use this wrapper. If you have a working local Ruby toolchain, `bundle exec rspec <path>` is equivalent — pick one and stay consistent.
- **There is no `spec/rails_helper.rb`.** `.rspec` is `--color --require spec_helper`; `spec/spec_helper.rb` boots Rails (`require File.expand_path('../config/environment', __dir__)` + `rspec/rails`). New specs do **not** need a `require`; the default `--require spec_helper` covers them. Auth in request specs uses Warden's `sign_in user` (already used throughout `spec/requests/moments_spec.rb`).
- **Migrations & schema**: `docker compose -f docker-compose.test.yml run --rm app bundle exec rails g migration <Name> ...` then `... rails db:migrate`. Schema is `db/schema.rb`, currently `ActiveRecord::Schema[7.0].define(version: 2026_06_27_000001)`. `moments` table is defined at `db/schema.rb:152`.
- **Jest**: config lives in `client/package.json` (`"jest"` key). `testRegex` is `./app/.*.spec\.jsx?$`, `NODE_PATH=./app` (so imports like `widgets/MomentLock`, `utils/fetchWrapper`, `libs/i18n` resolve). Existing widget tests live in `client/app/widgets/<Name>/__tests__/<Name>.spec.jsx`. Run the whole suite:
  ```
  cd client && yarn test
  ```
  Run one file (faster inner loop — still needs the i18n build once):
  ```
  cd client && yarn build:i18n && NODE_PATH=./app jest widgets/MomentLock
  ```
- **Pusher client construction is unchanged** (`client/app/utils/index.js:22-36` — `Utils.getPusher()`; it omits `authEndpoint`, so Pusher defaults to `/pusher/auth`, matching `routes.rb:144`). In Jest, mock `Utils.getPusher` to return a fake `{ subscribe }` returning a fake channel `{ bind, unbind }` (see Step 20).
- **git** (this repo uses git, not sl/hg): work on the existing branch `design/realtime-moment-locking`. Confirm with `git branch --show-current`; if you want isolation, `git checkout -b feature/realtime-moment-locking design/realtime-moment-locking`. Commit after every step with `git commit -m "..."`.

---

## Task Dependencies

| Group | Steps | Files Touched | Can Parallelize |
|-------|-------|---------------|-----------------|
| A. Data model | 1 (migration + schema + USER_DATA_ATTRIBUTES) | `db/migrate/*_add_locking_to_moments.rb`, `db/schema.rb`, `app/models/moment.rb` | No — everything depends on this |
| B. Model methods | 2 (editable_by?/locked?/locked_by/lock_for!/release_lock!) | `app/models/moment.rb`, `spec/models/moment_spec.rb` | After A; parallel with C |
| C. Service | 3 (`MomentLock` acquire/release/break! + race) | `app/services/moment_lock.rb`, `spec/services/moment_lock_spec.rb` | After A (uses columns); parallel with B |
| D. Routes | 4 | `config/routes.rb` | After A; parallel with B/C |
| E. i18n | 9 | `config/locales/en.yml` | After A; parallel with everything |
| F. Controller | 5 (params split + enforcement + preseed + actions), 6 (Pusher auth), 7 (broadcasts) | `app/controllers/moments_controller.rb`, `app/controllers/pusher_controller.rb`, `spec/requests/moments_spec.rb`, `spec/requests/pusher_spec.rb` | After B, C, D |
| G. Form helper | 8 (`moment_collaborative` + role-based rendering) | `app/helpers/moments_form_helper.rb`, `spec/helpers/moments_form_helper_spec.rb` | After E (keys) |
| H. Frontend widgets | 10 (MomentLock), 11 (MomentEditGuard), 12 (register) | `client/app/widgets/MomentLock/*`, `client/app/startup/registration.js` | After D (routes exist) |
| I. Views | 13 (show.html.erb), 14 (edit.html.erb) | `app/views/moments/show.html.erb`, `app/views/moments/edit.html.erb` | After G + H |
| J. Verification | 15 (full suite + manual 2-session) | — | Last |

Files that multiple groups touch (serialize these, do not run in parallel): `app/models/moment.rb` (A, B), `app/controllers/moments_controller.rb` (F), `spec/requests/moments_spec.rb` (F). Everything else has disjoint files and can be parallelized within the dependency order above.

---

# Steps

## Step 1 — Migration: lock columns + schema + USER_DATA_ATTRIBUTES

**File(s)**: `db/migrate/<ts>_add_locking_to_moments.rb` (generated), `db/schema.rb`, `app/models/moment.rb`

**1a. Write failing test** — append to `spec/models/moment_spec.rb` inside the top-level `describe Moment do` block (near the relations context):

```ruby
context 'with locking columns' do
  it { is_expected.to respond_to(:collaborative) }
  it { is_expected.to respond_to(:locked_by_id) }
  it { is_expected.to respond_to(:locked_at) }

  it 'defaults collaborative to false and not null' do
    moment = create(:moment, :with_user)
    expect(moment.collaborative).to eq(false)
  end

  it 'does not include lock runtime columns in USER_DATA_ATTRIBUTES but includes collaborative' do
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
Expect failures (`respond_to` false; constant lacks `collaborative`).

**1c. Write implementation** — generate & fill the migration:
```
docker compose -f docker-compose.test.yml run --rm app bundle exec rails g migration AddLockingToMoments
```
Then set its contents:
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
Migrate the test DB (this rewrites `db/schema.rb`):
```
docker compose -f docker-compose.test.yml run --rm app bundle exec rails db:migrate
```
Confirm `db/schema.rb` now has `t.boolean "collaborative", default: false, null: false`, `t.bigint "locked_by_id"`, `t.datetime "locked_at"`, and `t.index ["locked_by_id"], ...` inside `create_table "moments"` (line ~152), and the schema `version:` bumped to the new migration timestamp.

In `app/models/moment.rb`, add `collaborative` to `USER_DATA_ATTRIBUTES` (the frozen array at lines 30-45) — insert `collaborative` right after `comment`:
```ruby
    comment
    collaborative
    slug
```
(Do **not** add `locked_by_id` / `locked_at` — they are transient runtime state.)

**1d. Run to verify it passes**: same command as 1b. All green.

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

**2c. Write implementation** — add to `app/models/moment.rb` (public section, e.g. after `owned_by?` at line 92):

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

**2d. Run to verify it passes**: same command as 2b.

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
      # Two different eligible users race for the same unlocked moment.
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

**3d. Run to verify it passes**: same command as 3b.

**3e. Commit**:
```
git add -A && git commit -m "Add MomentLock service (atomic acquire/release/break with race safety)"
```

---

## Step 4 — Routes: member lock endpoints

**File(s)**: `config/routes.rb`

**4a. Write failing test** — add a routing spec `spec/routing/moments_lock_routing_spec.rb`:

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

**4c. Write implementation** — in `config/routes.rb`, extend the existing `resources :moments do member ... end` (lines 39-48). Note DELETE must map to `unlock` explicitly since Rails can't have two actions on the same `:lock` path segment:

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

**4d. Run to verify it passes**: same command as 4b. Also sanity-check:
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

This is the largest step; break the failing-test write into logical `context`s but implement together (the actions and the param split are interdependent).

**5a. Write failing tests** — append to `spec/requests/moments_spec.rb`:

```ruby
describe 'collaborative locking (controller)' do
  let(:owner)    { create(:user1) }
  let(:viewer)   { create(:user2) }
  let(:stranger) { create(:user3) }
  let!(:moment)  { create(:moment, user: owner, viewers: [viewer.id], collaborative: true) }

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
    let!(:owner_category) { create(:category, :with_user).tap { |c| c.update!(user: owner) } }
    let!(:owner_mood)     { create(:mood, :with_user).tap { |m| m.update!(user: owner) } }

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

> Note on Pusher in these specs: the broadcast helper (Step 7) calls `Pusher[channel].trigger(...)`. To keep request specs from making network calls, stub it in a `before` for the whole `describe`:
> ```ruby
> before { allow(Pusher).to receive(:[]).and_return(double(trigger: true, authenticate: { auth: 'x' })) }
> ```
> Add this line inside the top `describe 'collaborative locking (controller)'` block.

**5b. Run to verify it fails**:
```
docker compose -f docker-compose.test.yml run --rm app bundle exec rspec spec/requests/moments_spec.rb -e "collaborative locking (controller)"
```

**5c. Write implementation** — edit `app/controllers/moments_controller.rb`:

1. Broaden `set_association_variables!` to also run on `:update` and add the field constants + scope strategy list to the owner. Replace the top `before_action` region and add a new `before_action`:
```ruby
  before_action :set_moment, only: %i[show edit update destroy picture acknowledge_crisis_prevention lock unlock break_lock lock_status]
  before_action :load_viewers, only: %i[new edit create update picture]
  before_action :set_association_variables!, only: %i[new edit update]
```
   Remove the inline `set_association_variables!` calls from `#new` and `#edit` (now covered by the before_action).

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
   (`#create` builds `@moment` after calling `moment_params`, so `@moment` is nil there and `&.owned_by?` short-circuits to the owner set — correct, the creator is the owner.)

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
   (`set_association_variables!` now runs via before_action.)

5. Update `#update` (lines 58-64) — enforcement, owner-vs-collaborator branch (preseed guard + owner-only `empty_array_for`), release+broadcast on success:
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
   > Rationale for inlining update/render instead of calling `shared_update`: we must release the lock + broadcast **only on success** and still redirect to show. `shared_update` (`shared.rb:32-35`) already does update→redirect/render; we reproduce it here with the extra success side-effects. `render :edit` on failure re-runs pickers because `set_association_variables!` is now a before_action on `:update`.

6. Scope the **strategy** option list to the owner (v3-3) — modify `associated_strategies` (lines 164-173) so a collaborator's checkboxes come from the owner. Keep category/mood pickers `current_user`-based (only owner edits them):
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
   (For a collaborator `scope_user` is the owner; the owner-scoped `elements_array_data` write, `Strategy.where(user_id: <owner>, id:)`, then drops any foreign strategy id — satisfying the "drops non-owner strategy" test.)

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

8. Add private helpers (`lock_status_payload` + `broadcast_lock` — the broadcast body is fully implemented in Step 7; add the payload helper now):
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
   (Add a temporary no-op `def broadcast_lock(*); end` if you are committing Step 5 before Step 7; otherwise implement Step 7 in the same commit. Recommended: implement Step 7's `broadcast_lock` now so the success path broadcasts.)

**5d. Run to verify it passes**: same command as 5b. Then run the whole moments request file to ensure no regressions:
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
(The existing `before` block already zeroes `Pusher.app_id/key/secret`, which makes `Pusher[channel].authenticate` return a signed token without a network call — same pattern the existing generic-channel test relies on.)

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

If you implemented `broadcast_lock` fully in Step 5, this step is just its dedicated test coverage. Otherwise implement the helper now.

**7a. Write failing test** — append to the `describe 'collaborative locking (controller)'` block in `spec/requests/moments_spec.rb` (use a real spy instead of the blanket stub for these two):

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
(`lock`/`unlock`/`break_lock`/`#update` already call `broadcast_lock` from Step 5.)

**7d. Run to verify it passes**: same command as 7b, then re-run the full `spec/requests/moments_spec.rb`.

**7e. Commit**:
```
git add -A && git commit -m "Broadcast lock_acquired/lock_released over private-moment channel"
```

---

## Step 8 — Form helper: owner-only collaborative switch + role-based rendering

**File(s)**: `app/helpers/moments_form_helper.rb`, `spec/helpers/moments_form_helper_spec.rb`

**8a. Write failing test** — `spec/helpers/moments_form_helper_spec.rb` (create if absent). Helper specs run the helper with `@moment`/`@strategies` assigned; use FactoryBot + `allow(helper).to receive(:current_user)`:

```ruby
# frozen_string_literal: true
describe MomentsFormHelper, type: :helper do
  let(:owner)  { create(:user1) }
  let(:viewer) { create(:user2) }

  before do
    allow(helper).to receive(:current_user).and_return(owner)
    assign(:categories, Category.none)
    assign(:moods, Mood.none)
    assign(:strategies, Strategy.where(user: owner))
    assign(:viewers, [])
  end

  describe '#moment_collaborative' do
    it 'renders a switch for collaborative bound to @moment.collaborative' do
      moment = create(:moment, user: owner, collaborative: true)
      assign(:moment, moment)
      result = helper.moment_collaborative
      switch = result.find { |i| i.type == 'switch' }
      expect(switch.checked).to be true
    end
  end

  describe '#moment_form_inputs role-based rendering' do
    it 'renders full form for the owner (includes collaborative + category)' do
      moment = create(:moment, user: owner, collaborative: true)
      assign(:moment, moment)
      names = helper.moment_form_inputs(edit: true).map { |h| h[:name] }
      expect(names).to include('moment[collaborative]')
      expect(names.join).to include('moment[category]')
    end

    it 'renders only name/why/fix + toggle strategy for a non-owner collaborator' do
      allow(helper).to receive(:current_user).and_return(viewer)
      moment = create(:moment, user: owner, viewers: [viewer.id], collaborative: true)
      assign(:moment, moment)
      inputs = helper.moment_form_inputs(edit: true)
      names = inputs.map { |h| h[:name] }
      expect(names).to include('moment[name]')
      expect(names).to include('moment[why]')
      # no owner-only fields
      expect(names.join).not_to include('moment[category]')
      expect(names.join).not_to include('moment[mood]')
      expect(names.join).not_to include('moment[viewers]')
      expect(names).not_to include('moment[collaborative]')
      expect(names.join).not_to include('moment[comment]')
      # strategy present but as a plain checkbox group (no quickCreate/quick-create affordance)
      strategy_input = inputs.find { |h| h[:name].to_s.include?('moment[strategy]') }
      expect(strategy_input).to be_present
      expect(strategy_input[:type]).not_to eq('quickCreate')
    end
  end
end
```

**8b. Run to verify it fails**:
```
docker compose -f docker-compose.test.yml run --rm app bundle exec rspec spec/helpers/moments_form_helper_spec.rb
```

**8c. Write implementation** — edit `app/helpers/moments_form_helper.rb`:

1. Add `moment_collaborative` (mirrors `moment_comment` at lines 91-95):
```ruby
  def moment_collaborative
    switch_input_props('collaborative', 'moments.form.collaborative_question',
                       checked: @moment.collaborative,
                       info: t('moments.form.collaborative_info'))
  end
```

2. Add a toggle-only strategy input (plain checkbox group; reuses `checkboxes_for`):
```ruby
  def moment_strategy_toggle
    base_input_props('strategy', 'checkboxGroup', 'strategies.plural', group: true)
      .with_attributes(checkboxes: checkboxes_for(@strategies))
  end
```
   (`checkboxGroup` is a supported `Input` type handled by `applyRestoredValues`/`displayInput`; it emits `name="moment[strategy][]"` checkboxes with no create affordance.)

3. Split `moment_form_inputs` by role. Determine ownership using `current_user` (available in helpers):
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
   (Owner form now also includes the new `moment_collaborative` switch — this is the C4 requirement.)

**8d. Run to verify it passes**: same command as 8b.

**8e. Commit**:
```
git add -A && git commit -m "Form helper: owner-only collaborative switch + role-based moment form inputs (toggle-only strategy for collaborators)"
```

---

## Step 9 — i18n keys

**File(s)**: `config/locales/en.yml`

No unit test; verify by rendering (the helper spec in Step 8 already exercises `t(...)`; a missing key raises in test if `raise_on_missing_translations` is on, otherwise shows `translation missing`). Add explicit verification below.

**9a.** (verification instead of unit test) — the keys live under `moments.form` (that block starts at `config/locales/en.yml:344`, right after `why_legacy`/`fix_legacy`). Also add a `moments.lock` block used by controller flashes + the widget.

**9c. Write implementation** — under `moments.form:` (line ~344) add:
```yaml
      collaborative_question: Allow collaborators to edit this moment?
      collaborative_info: Viewers you have added can edit this moment one at a time
```
And add a sibling `lock:` block under `moments:` (same indentation level as `form:`):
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

**9d. Verify**:
```
docker compose -f docker-compose.test.yml run --rm app bundle exec rails runner "puts I18n.t('moments.form.collaborative_question'); puts I18n.t('moments.lock.editing_now', name: 'Ana'); puts I18n.t('moments.lock.break')"
```
Expect the three strings, no "translation missing". (Note: the en/js i18n bundle for the frontend is rebuilt by `yarn build:i18n`, which the Jest `test` script runs — the widget picks these keys up there.)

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
(Module not found → fails.)

**10c. Write implementation** — `client/app/widgets/MomentLock/index.jsx`. Follow the `Notifications`/`CrisisPrevention` patterns (fetchWrapper, Utils.getPusher, I18n, Toast):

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

> Verify `Toast` import path against `client/app/components/Toast` (registered in `registration.js:30`); if it exports named/default differently, match the existing import used elsewhere. If `Toast` requires props other than `text`, adapt the spec + component together (keep them in sync).

**10d. Run to verify it passes**: same command as 10b.

**10e. Commit**:
```
git add -A && git commit -m "Add MomentLock show-page widget (states, Pusher subscribe, GET lock_status, poll, Edit->POST /lock)"
```

---

## Step 11 — Frontend: MomentEditGuard (edit page)

**File(s)**: `client/app/widgets/MomentEditGuard/index.jsx` (new), `client/app/widgets/MomentEditGuard/__tests__/MomentEditGuard.spec.jsx` (new)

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

const props = { momentId: 42, channel: 'private-moment-42', showPath: '/moments/42', autosaveKey: '/moments/42/edit' };

describe('MomentEditGuard', () => {
  let channel;
  beforeEach(() => {
    channel = makeChannel();
    jest.spyOn(Utils, 'getPusher').mockReturnValue({ subscribe: () => channel, unsubscribe: () => {} });
    // provide a fake form to disable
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

  it('on lock_released{broken:true} clears autosave, disables form, and navigates back', async () => {
    const removeSpy = jest.spyOn(Storage.prototype, 'removeItem');
    delete window.location; window.location = { href: '' };
    render(<MomentEditGuard {...props} />);
    channel.emit('lock_released', { broken: true });
    await waitFor(() => expect(removeSpy).toHaveBeenCalled());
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

**11c. Write implementation** — `client/app/widgets/MomentEditGuard/index.jsx`. First confirm the autosave storage key format used by `useAutoSave` (`client/app/utils/useAutoSave.js`) so `clearAutosave` removes the right localStorage key — read that file and reuse its key derivation (the `Form` passes `action` as the autosave namespace). Implement:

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
  autosaveKey: string, // the Form `action` value used as the autosave namespace
};

export const MomentEditGuard = ({
  momentId, channel, showPath, autosaveKey,
}: Props): Node => {
  const clearAutosave = () => {
    try {
      // match useAutoSave's key scheme (verify in utils/useAutoSave.js and reuse its prefix)
      window.localStorage.removeItem(`autosave:${autosaveKey}`);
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
> Verify `common.actions.cancel` exists in `config/locales/en.yml` (`common.actions.*` is used for `edit`/`delete`/`confirm` in `show.html.erb:81-93`). If it's missing, add `cancel: Cancel` under `common.actions` in Step 9's locale edit (and re-run `yarn build:i18n`).
>
> **Autosave key**: the test asserts `removeItem` was called; align the exact key string with `useAutoSave.js`. Read it and adjust `clearAutosave` if the prefix differs (this is the one place the plan can't fully pin without that file — do it as part of 11c).

**11d. Run to verify it passes**: same command as 11b.

**11e. Commit**:
```
git add -A && git commit -m "Add MomentEditGuard: Cancel->DELETE /lock, react to broken lock (clear autosave + disable form + redirect)"
```

---

## Step 12 — Register the new widgets

**File(s)**: `client/app/startup/registration.js`

No dedicated unit test (registration is a wiring file). Verify by building the test bundle.

**12c. Write implementation** — in `client/app/startup/registration.js`, add imports (after the existing widget imports, ~line 37):
```js
import MomentLock from 'widgets/MomentLock';
import MomentEditGuard from 'widgets/MomentEditGuard';
```
and add both to the `ReactOnRails.register({ ... })` object (alphabetical-ish, near the other widgets):
```js
  MomentLock,
  MomentEditGuard,
```

**12d. Verify** the bundle compiles (this catches import/name typos):
```
cd client && yarn build:test
```
Expect a successful webpack build with no "Cannot resolve" errors for the two widgets. Then run the full Jest suite once to ensure nothing regressed:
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

Verification is via a request spec assertion (the view is server-rendered; assert the component mount marker and that the owner's duplicate edit link is gone for collaborative moments).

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

1. Insert the widget **outside** the owner-only block (e.g. after the strategies/resources sections, before the `owned_by?` action box at line 76):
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

2. Suppress the duplicate owner **Edit** link inside `StoryActions` for collaborative moments (owner edits via the widget). In the owner block (lines 76-106), make the `edit:` action conditional — only include it when NOT collaborative:
```erb
        <%= react_component('StoryActions', props: {
          dark: true,
          actions: {
            **( @moment.collaborative? ? {} : { edit: {
              link: edit_moment_path(@moment),
              name: t('common.actions.edit')
            } } ),
            delete: {
              name: t('common.actions.delete'),
              link: url_for(@moment),
              dataMethod: 'delete',
              dataConfirm:  t('common.actions.confirm')
            },
            viewers: get_viewer_list(@moment.viewers, nil)
          },
          storyName: @moment.name
        }) %>
```
   (Ruby `**` merges the conditional hash; keeps `delete`/`viewers` intact. If your Ruby style prefers, build `actions` in a `<% %>` block above and pass it — functionally identical.)

**13d. Run to verify it passes**: same command as 13b.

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
    moment.lock_for!(owner) if moment.locked?
    sign_in owner
    get edit_moment_path(moment)
    expect(response.body).not_to include('MomentEditGuard')
  end
end
```
(For the second case, ensure no lock blocks the owner: a non-collaborative owner-only edit is unchanged; if `#edit`'s lock check trips because a lock exists, the moment is collaborative — so for a non-collaborative moment `locked?` is false in practice. Keep the guard mount gated on `collaborative?`.)

**14b. Run to verify it fails**:
```
docker compose -f docker-compose.test.yml run --rm app bundle exec rspec spec/requests/moments_spec.rb -e "edit page guard"
```

**14c. Write implementation** — edit `app/views/moments/edit.html.erb`:
```erb
<% title "#{t('common.actions.edit_instance', instance: @moment.name)}" %>
<% if @moment.collaborative? %>
  <%= react_component('MomentEditGuard', props: {
    momentId: @moment.id,
    channel: "private-moment-#{@moment.id}",
    showPath: moment_path(@moment),
    autosaveKey: moment_path(@moment) # Form uses `action` (edit_moment_props -> moment_path) as autosave namespace
  }) %>
<% end %>
<%= react_component('Form', props: edit_moment_props) %>
```
> `autosaveKey` must equal the `action` the `Form` uses (`edit_moment_props` → `edit_form_props(..., moment_path(@moment))`, `client/app/components/Form/utils.js`). Confirm the `action` value passed to the Form and set `autosaveKey` to exactly that string so `MomentEditGuard.clearAutosave` targets the same localStorage entry. If `edit_form_props` uses a different action string, use that instead.

**14d. Run to verify it passes**: same command as 14b.

**14e. Commit**:
```
git add -A && git commit -m "edit.html.erb: mount MomentEditGuard for collaborative moments"
```

---

## Step 15 — Autosave deferral (defer draft clear to confirmed success)

**File(s)**: `client/app/components/Form/index.jsx`, `app/views/moments/show.html.erb`, plus a small mount hook; `client/app/components/Form/__tests__/*` (existing) or a focused spec.

Design §4/§5 (V3-4): the `Form` clears its localStorage draft in `onSubmit` (`Form/index.jsx:259 clearSavedData()`) before the server accepts the save. On a rejected save (lost lock → redirect to show) that loses the collaborator's typed draft. Defer the clear to confirmed success.

**15a. Write failing test** — add to the Form spec suite (locate the existing Form spec via `ls client/app/components/Form/__tests__ 2>/dev/null` or `grep -rl "components/Form" client/app/**/*.spec.jsx`). Test that `onSubmit` no longer clears the draft:

```jsx
it('does NOT clear the autosave draft on submit (deferred to confirmed success)', () => {
  const clearSpy = jest.spyOn(Storage.prototype, 'removeItem');
  // render a valid Form, fill required fields, submit
  // ... (mirror the existing Form submit test setup) ...
  // fireEvent.submit(form)
  expect(clearSpy).not.toHaveBeenCalled();
});
```
And a show-page hook test (new small util) that clears the draft when a success flag is present:
```jsx
it('clears the draft on the show page when success flag present', () => {
  document.body.innerHTML = '<div data-moment-saved="true" data-autosave-key="/moments/42"></div>';
  const removeSpy = jest.spyOn(Storage.prototype, 'removeItem');
  require('utils/clearAutosaveOnShow').clearAutosaveOnShow();
  expect(removeSpy).toHaveBeenCalled();
});
```

**15b. Run to verify it fails**:
```
cd client && NODE_PATH=./app jest components/Form utils/clearAutosaveOnShow
```

**15c. Write implementation**:
1. In `client/app/components/Form/index.jsx` `onSubmit` (lines 257-260), remove the eager `clearSavedData()` in the success branch (keep `isSubmittedRef.current = true`):
```js
    } else {
      isSubmittedRef.current = true;
      // draft is cleared on confirmed success (show page), not here — a
      // server-side rejection (e.g. lost collaborative lock) must preserve it.
    }
```
2. Add a tiny helper `client/app/utils/clearAutosaveOnShow.js` that, on the show page, reads a success marker + autosave key and clears the draft:
```js
// @flow
export const clearAutosaveOnShow = (): void => {
  const marker = document.querySelector('[data-moment-saved="true"]');
  if (!marker) return;
  const key = marker.getAttribute('data-autosave-key');
  if (!key) return;
  try { window.localStorage.removeItem(`autosave:${key}`); } catch (e) { /* ignore */ }
};
```
   (Use the same key scheme as `useAutoSave.js` — reconcile the prefix.)
3. In `app/views/moments/show.html.erb`, emit the marker after a successful save. The controller redirects to show on success (Step 5); set a flash on success and render the marker when present:
   - In `#update` success branch (Step 5), add `flash[:notice] = t('moments.updated')` (add key if needed) before `redirect_to`.
   - In `show.html.erb`, near the top:
```erb
<% if flash[:notice].present? %>
  <div data-moment-saved="true" data-autosave-key="<%= moment_path(@moment) %>" style="display:none"></div>
<% end %>
```
4. Call the hook from `registration.js` startup (after `scrollToTop()`), guarded so it only runs when the marker exists:
```js
import { clearAutosaveOnShow } from 'utils/clearAutosaveOnShow';
clearAutosaveOnShow();
```
> **Simpler alternative** if wiring a startup hook is undesirable: skip the marker/hook and instead have `MomentEditGuard` (already mounted on edit) leave the draft intact on rejected save — the draft naturally survives because Step 15c#1 stops the eager clear, and it will be offered again by the restore banner on the next edit visit. In that case, keep only 15c#1 (+ its test) and document that the draft is cleared by the user via the restore banner's Dismiss, or on next successful save. Pick one approach; the design mandates only that a *rejected* save must not lose the draft, which 15c#1 alone satisfies. If you take the simpler route, drop the `clearAutosaveOnShow` test/file.

**15d. Run to verify it passes**: same command as 15b (adjust to the approach chosen).

**15e. Commit**:
```
git add -A && git commit -m "Defer autosave draft clear to confirmed success (preserve draft on rejected collaborator save)"
```

---

## Step 16 — Final verification: full suites + manual 2-session E2E

**File(s)**: none (verification only)

**16a. Run the full RSpec suite**:
```
docker compose -f docker-compose.test.yml run --rm app bundle exec rspec
```
Expect all green. Investigate any failure before proceeding (common culprits: a spec elsewhere that posts a `moment` payload now hitting the role-based param split — confirm `#create`/owner paths still permit the full set).

**16b. Run the full Jest suite + Flow lint**:
```
cd client && yarn test
cd client && yarn lint:flow
```
Expect green Jest (respecting the coverage thresholds in `package.json`) and no Flow errors in the new widgets/utils.

**16c. Manual 2-session end-to-end** (dev app up via `docker compose up`, real Pusher creds in env):
1. As **owner**: create a Moment, add User B (viewer) to `viewers`, edit → toggle **Allow collaborators to edit this moment?** on → save. Confirm `collaborative` persists.
2. **Session A (owner)** and **Session B (viewer)** open the Moment's show page. Confirm both see the **Edit** affordance (MomentLock widget), non-owner sees it too.
3. **B clicks Edit** → B navigates to edit; **A's show page banner flips live** to "Plum Blossom is editing this moment right now" (Pusher `lock_acquired`), and A's Edit becomes unavailable (A is owner → sees **Break lock**).
4. **B edits `name`/`why`/`fix` and toggles one of the owner's strategies → Save.** Confirm: save succeeds, redirect to show, A's banner clears live (`lock_released`), and **the owner's categories & moods are unchanged** (the V3 preseed guard) and the toggled strategy persisted.
5. **Lost-lock path**: B clicks Edit again (locks). A clicks **Break lock**. Confirm B's edit page disables the form + toasts + redirects to show, and **B's typed draft is preserved** (re-open edit → restore banner offers it).
6. **Stale save**: B holds lock, A breaks it, B (stale tab) submits the form → server redirects B to show with the lost-lock flash, **no overwrite**.
7. **Tab-close**: B clicks Edit (locks), closes the tab without Save/Cancel. Confirm the lock **stays held** (no TTL/beacon); A recovers via **Break lock**.
8. **Non-collaborative moment**: confirm no widget, no channel subscribe, owner-only edit exactly as before.
9. **Authorization**: a non-viewer stranger cannot open `/moments/:id/edit` (redirect to show) and cannot subscribe to `private-moment-<id>` (403 from `/pusher/auth`).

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
| §3 PusherController private-moment auth | 6 |
| §3/§2 broadcasting lock_acquired/lock_released | 7 (+ Step 5 call sites) |
| §4 MomentLock widget | 10 |
| §4 MomentEditGuard | 11 |
| §4 register widgets | 12 |
| §4 show restructuring + duplicate-edit suppression | 13 |
| §4 edit page guard mount + role-based form rendering | 8 (helper) + 14 (view) |
| §4/§5 autosave deferral (V3-4) | 15 |
| §6 testing (unit/request/jest) | inline in every step; §16 full-suite + manual |
| §5 edge cases (race, lost lock, deleted holder, permission change) | 3, 5, 10, 16 |
```
