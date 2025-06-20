# Functions
## engage()

### Parameters
_None_

### Returns
Returns truthy on success.

### Description
Engages your current target. Requires that you are idle (disengaged and standing), and that the target is a normal mob.

#### See also: [[disengage|functions/disengage]], [[setTargetCursor|functions/setTargetCursor]]

### Samples
```
{
  "when": [
      "findByName('Spook')",
  ],
  "commands": [
    "setTargetCursor(mob) and engage()"
  ]
}
```
