## Type: `mob`

### Description
This model represents what Windower 4 calls a mob, which is any in-game entity.

Certain fields are only available to yourself or party/alliance members. These fields will be marked as `self` or `member` as appropriate, and anything available on party members is also available on yourself.

Fields not marked as either `self` or `member` are available on any mob instance.

### Fields
- `hp` _number_ - `member` The absolute amount of HP remaining.
- `hpp` _number_ - The remaining HP percent, a whole number from 0 to 100 inclusive.
- `id` _number_ - The unique id of the mob.
- `index` _number_ - The unique index of the mob within the zone, sometimes referred to as "Hex ID".
- `is_crafting` _boolean_ - A flag indicating whether the mob is currently crafting.
- `is_cutscene` _boolean_ - A flag indicating whether the mob is viewing a cutscene.
- `is_dead` _boolean_ - A flag indicating whether the mob is dead.
- `is_engaged` _boolean_ - A flag indicating whether the mob is engaged in combat.
- `is_engaged` _boolean_ - A flag indicating whether the mob is mounted.
- `is_idle` _boolean_ - A flag indicating whether the mob is idle (standing without a weapon drawn).
- `is_resting` _boolean_ - A flag indicating whether the mob is resting.
- `level` _number_ - `self` Same as `main_job_level`.
- `main_job` _string_ - `self` The three-letter code for your main job (WAR, DRG, etc).
- `main_job_level` _number_ - `self` Your main job level.
- `mp` _number_ - `member` The absolute amount of MP remaining
- `mpp` _number_ - `member` The remaining MP percent, a whole number from 0 to 100 inclusive.
- `name` _string_ - The display name of this mob.
- `sub_job` _string_ - `self` The three-letter code for your subjob (DRK, SAM, etc). This will be nil if you have no subjob.
- `sub_job_level` _number_ - `self` Your subjob level. This will be nil if you have no subjob.
- `tp` _number_ - `member` The amount of TP.
- `x` _number_ - The X component of the mob's position in the zone.
- `y` _number_ - The Y component of the mob's position in the zone.
- `z` _number_ - The Z component of the mob's position in the zone.

