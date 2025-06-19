# Functions
## faceAway()

### Parameters
_None_

### Returns
Returns truthy when you've successfully faced away from the mob. This will generally only fail of you have no battle target.

### Description
Turns you to face away from your battle target.

#### See also: [[facingEnemy|functions/facingEnemy]], [[faceEnemy|functions/faceEnemy]]

### Samples
```
{
  "when": [
      "enemyUsingAbility('Baleful Gaze')"
  ],
  "commands": [
    "faceAway()",
    "wait(3)"
  ]
}
```
