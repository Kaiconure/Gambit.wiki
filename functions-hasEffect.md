# Functions
## hasEffect([target,] arguments)<br>hasBuff([target,] arguments)

### Parameters
- `target` _[[mob|types/mob]]_ - The mob to check for the given effects. If not specified, `me` (yourself) will be used explicitly.
- `arguments` _array_ | _argument list_ - The name or numeric id of one or more buffs to check.

### Returns
Returns truthy when one of the specified buffs is found on the target mob.

### Side-effects
On success, the following context symbols become available:

 - `effect` _[[effect|types/effect]]_ - Represents the specific effect that was matched.
 - `effect_count` _number_ - The number of times the matching effect was found. This will almost always be `1`, but certain effects (such as bard songs) can occur more than once.

### Description
Determines if the specified search term matches any of the items in the specified array or argument list. If `search` is a string, matching will be performed without case sensitivity.

#### See also: [[hasEffectOf|functions/hasEffectOf]]

### Samples
```
{
  "when": [
      "hasEffect('Silence')",
      "canUseItem('Echo Drops')"
  ],
  "commands": [
    "useItem(me)"
  ]
}
```
