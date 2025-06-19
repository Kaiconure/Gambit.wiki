# Functions
## wait(seconds)

### Parameters
- `seconds` _number_ - The amount of time to wait, in seconds. Fractional values are supported.

### Returns
Returns the actual number of seconds of wait, which could be fractional.

### Description
Pauses execution of gambits for the specified number of seconds.

### Samples
Fire _Tachi: Kasha_ on the mob. If your TP is at least 1800, precede that by using _Sekkanoki_ and then waiting for 1 second.

```
{
  "when": [
      "canUseWeaponSkill('Tachi: Kasha')"
  ],
  "commands": [
    "me.tp >= 1800 and canUseAbility('Sekkanoki') and useAbility(me) and wait(1)",
    "useWeaponSkill()"
  ]
}
```
