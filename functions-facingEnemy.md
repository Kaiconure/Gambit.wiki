# Functions
## facingEnemy([threshold])

### Parameters
- `threshold` _number_ - The number of degrees of "wiggle room" to allow for in determining facing. If not specified, you will accept anything within 10 degrees of the enemy.

### Returns
Returns truthy when you are facing your current battle target.

### Description
Determines if you are facing within `threshold` degrees of your current battle target.

#### See also: [[faceEnemy|functions/faceEnemy]], [[faceAway|functions/faceAway]]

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
