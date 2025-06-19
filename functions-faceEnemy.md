# Functions
## faceEnemy()

### Parameters
_None_

### Returns
Returns truthy when you've successfully faced the mob. This will generally only fail of you have no battle target.

### Description
Turns you to face your battle target.

#### See also: [[facingEnemy|functions/facingEnemy]], [[faceAway|functions/faceAway]]

### Samples
```
{
  "when": [
      "not facingEnemy()"
  ],
  "commands": [
    "faceEnemy()"
  ]
}
```
