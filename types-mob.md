## Type: `mob`

### Description
This model represents what Windower calls a mob, which is any in-game entity.

Certain fields are only available to yourself, party/alliance members, or trusts. These fields will be marked as `self`, `member`, or `trust` as appropriate, and anything available on party members is also available on yourself.

Fields not marked as either `self` or `member` are available on any mob instance.

### Fields
- `distance` _number_ - The actual distance from yourself to the mob. Note that unlike the Windower default, this is _not_ the distance squared.
- `distance_z` _number_ - The vertical distance from yourself to the mob.
- `heading` _number_ - The mob's heading (the direction it is facing), in radians.
- `hp` _number_ - `member` The absolute amount of HP remaining.
- `hpp` _number_ - The remaining HP percent, a whole number from 0 to 100 inclusive.
- `id` _number_ - The unique id of the mob.
- `index` _number_ - The unique index of the mob within the zone, sometimes referred to as "Hex ID".
- `is_crafting` _boolean_ - A flag indicating whether the mob is currently crafting.
- `is_cutscene` _boolean_ - A flag indicating whether the mob is viewing a cutscene.
- `is_dead` _boolean_ - A flag indicating whether the mob is dead.
- `is_engaged` _boolean_ - A flag indicating whether the mob is engaged in combat.
- `is_idle` _boolean_ - A flag indicating whether the mob is idle (standing without a weapon drawn).
- `is_magic_trust` _boolean_ - `trust` A flag indicating whether the mob is a trust with a job that can use magic.
- `is_mastered` _boolean_ - `self` A flag indicating whether you have mastered your current job.
- `is_me` _boolean_ - A flag indicating whether the mob is you.
- `is_mob` _boolean_ - A flag indicating whether the mob is a traditional "mob", i.e. something you could potentially engage with in normal battle.
- `is_mounted` _boolean_ - A flag indicating whether the mob is mounted.
- `is_non_interactive` _boolean_ - `trust` A flag indicating whether the mob is a trust who cannot be directly interacted with, such as Kupofried.
- `is_player` _boolean_ - A flag indicating whether the mob is a player.
- `is_resting` _boolean_ - A flag indicating whether the mob is resting.
- `is_trust` _boolean_ - A flag indicating whether the mob is a trust.
- `item_level` _number_ - `self` Your current item level.
- `level` _number_ - `self` Same as `main_job_level`.
- `main_job` _string_ - `self` The three-letter code for your main job (WAR, DRG, etc).
- `main_job_level` _number_ - `self` Your main job level.
- `max_hp` _number_ - `self` Your maximum HP value.
- `max_mp` _number_ - `self` Your maximum MP value.
- `mp` _number_ - `member` The absolute amount of MP remaining
- `mpp` _number_ - `member` The remaining MP percent, a whole number from 0 to 100 inclusive.
- `name` _string_ - The display name of this mob.
- `offset_z` _number_ - The _signed_ distance from yourself to the mob. Positive values mean the mob is higher than you, negative values mean the mob is lower than you.
- `sub_job` _string_ - `self` The three-letter code for your subjob (DRK, SAM, etc). This will be nil if you have no subjob.
- `sub_job_level` _number_ - `self` Your subjob level. This will be nil if you have no subjob.
- `target_index` _number_ - The index of the mob that this mob is targeting. This could be nil or 0 if the mob has no target.
- `tp` _number_ - `member` The amount of TP.
- `valid_target` _boolean_ - A flag indicating whether the mob is something you can actually target.
- `x` _number_ - The X component of the mob's position in the zone.
- `y` _number_ - The Y component of the mob's position in the zone.
- `z` _number_ - The Z component of the mob's position in the zone.

