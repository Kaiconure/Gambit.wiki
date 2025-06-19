# Functions
## rest()

### Parameters
_None_

### Returns
_None_

### Description
Take a knee, as if you entered `/heal` into the chat box. This has the effect of causing `resting` actions to execute.

No action is taken if you are currently resting.

#### See also: [[cancelRest|functions/cancelRest]]

### Samples
```
{
  "when": [
      "me.mpp < 10"
  ],
  "commands": [
    "rest()"
  ]
}
```
