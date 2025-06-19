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
- `main_job` _string_ - `self` The three-letter code for your main job (WAR, DRG, etc).
- `mp` _number_ - `member` The absolute amount of MP remaining
- `mpp` _number_ - The remaining MP percent, a whole number from 0 to 100 inclusive.
- `name` _string_ - The display name of this mob.
- `sub_job` _string_ - `self` The three-letter code for your subjob (DRK, SAM, etc). 

