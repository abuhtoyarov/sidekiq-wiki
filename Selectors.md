Selectors list options for attributes of an `OnlineReservation` from which a `User` is allowed to choose upon making a new `OnlineReservation`. There are three types of selectors: `CourseSelector`, `TimeSelector` and `GuestsCountSelector`. They respectively defines attributes of an `OnlineReservation` like so:

* `CourseSelector` .. `Course` of the new `OnlineReservation` created.
* `TimeSelector` .. Start and end time of day of the new `OnlineReservation` created.
* `GuestsCountSelector` .. Number of the guests of an `OnlineReservation` created.

## Selector and SelectorState

<Entity relationship diagram>

A `Selector` is immutable. `SelectorState` has two roles: First, it creates an association between a `OnlineStockGroup` and a `Selector`, along with `CustomerGroup` in case of `GuestsCounterSelectorState`. Second, it saves a flag (`is_locked`) that is marked `true` if there is no option left, which takes effect in `AvailabilityAssessor`.

## Locked state (`SelectorState#is_locked`)

Depending on the settings of a `Selector` and other `Occupiable` and `OnlineReservable` objects on the same day, a `SelectorState` may result in a state where there is no option left to be chosen from. When this happens, the corresponding `SelectorState` is marked `locked`. An `OnlineStock` belonging to an `OnlineStockGroup` with a `SelectorState` that is locked should be excluded from `AvailabilityAssessor` results, considering `CustomerGroup` in case of `GuestsCounterSelectorState`.

### GuestsCounterSelectorState
`guests_count_selector_id` and `customer_group_id` are both nullable on `guests_counter_selector_states`.

* A record with only `guests_count_selector_id` and null `customer_group_id`  sets restaurant default selector.
* A record with only `customer_group_id` and null `guests_count_selector_id` stores #is_locked value for the given `#customer_group`.

## Updating locked states

`UpdateSelectorStatesJob` should run every time there is a change in an `Occupiable` or  an `OnlineStockable`. As there is potentially dependency between a `SelectorState` and an `Occupiable` or an `OnlineStockable`, (daily limit of a `CourseOption` etc.), `UpdateSelectorStatesJob` updates all `SelectorStates` in the given day.

Ideally, enqueuing a `UpdateSelectorStatesJob` should be skipped if there is already a job in the queue with the same arguments. This feature [Unique jobs](https://sidekiq.org/products/enterprise.html) is only available in Sidekiq Enterprise and not yet implemented because of cost efficiency. A similar approach has been taken in the job itself, skipping the process if there is a duplicate in the queue, but this is [prone to racing conditions](https://github.com/mperham/sidekiq/wiki/API#queue) and only enabled in development.

## Suggestions for future development

If it becomes necessary to add `customer_group_id` to `course_selector_states` and/or `time_selector_states`, the following outlines what to be updated.

### `UpdateSelectorStatesJob`

### `AvailabilityAssessor`

`#default_css_locked_osg_ids` `#default_tss_locked_osg_ids` need to be scoped by `CustomerGroup`, like `#gcss_locked_osg_ids`
