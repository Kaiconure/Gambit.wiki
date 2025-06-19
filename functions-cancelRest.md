# Functions
## cancelRest()

### Parameters
_None_

### Returns
_None_

### Description
Stand up from taking a knee, as if you entered `/heal` into the chat box. This has the effect of ending `resting` action execution, typically moving you to `idle`.

No action is taken if you are not currently resting.

#### See also: [[rest|functions/rest]]

### Samples
```
{
  "when": [
      "me.mpp <= 100"
  ],
  "commands": [
    "cancelRest()"
  ]
}
```