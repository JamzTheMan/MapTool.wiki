##### &bull; Introduced in version 1.5.0
Return the name of the "Master" character and is the characters original name as defined in the Portfolio and may not be the same as the token. This will only return a value if the character is a "Minion" of another character, such as an Eidolon or Familiar.

### Usage
> 1. herolab.getMasterName()
> 2. herolab.getMasterName(id)

#### Parameters
> 1. id - The token id of the token to name, defaults to the Current Token.

### Example
> 1. [masterName = herolab.getMasterName()]