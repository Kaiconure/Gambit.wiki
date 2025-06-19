# Functions
## getLatestRoll()

### Parameters
_None_

### Returns
Returns truthy when a recent phantom roll was found.

### Side-effects
On success, the following context symbol becomes available:

 - `latestRoll` _[[roll|types/roll]]_ - Represents information about the latest phantom roll.

### Description
Used to get information about the latest phantom roll, primarily its roll type and count.