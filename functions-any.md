# Functions
## any(search[, arguments])

### Parameters
- `search` _string_ | _number_ - The value to search for in the collection.
- `arguments` _array_ | _argument list_ - The collection to search through.

### Returns
Returns true when the search element is found.

### Description
Determines if the specified search term matches any of the items in the specified array or argument list. If `search` is a string, matching will be performed without case sensitivity.

### Samples
```
{
  "when": [
      "any(bt.name, 'Eschan Xzomit', 'Eschan Coeurl')",
      "canUse('Provoke')"
  ],
  "commands": [
    "use(bt)"
  ]
}
```
