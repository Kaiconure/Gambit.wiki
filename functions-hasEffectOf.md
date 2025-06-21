# Functions
## hasEffectOf([target,] abilities)<br>hasBuff([target,] abilities)

### Parameters
- `target` _[[mob|types/mob]]_ - The mob to check for the given effects. If not specified, `me` (yourself) will be used explicitly.
- `abilities` _array_ | _argument list_ - The name or numeric id of one or more abilities to check.

### Returns
Returns truthy when one of the specified effects is found on the target mob.

### Side-effects
On success, the following context symbols become available:

 - `effect` _[[effect|types/effect]]_ - Represents the specific effect that was matched.
 - `effect_count` _number_ - The number of times the matching effect was found. This will almost always be `1`, but certain effects (such as bard songs) can occur more than once.

### Description
Determines if the target has the effects of any of the specified abilities. Note that this can sometimes lead to issues with abilities that drop multiple effects, such as _Bad Breath_ or _Spectral Jig_.

#### See also: [[hasEffect|functions/hasEffect]]

### Samples
```
{
  "when": [
      "not hasEffectOf('Refresh III')",
      "canUse('Refresh III')"
  ],
  "commands": [
    "use(me)"
  ]
}
```
