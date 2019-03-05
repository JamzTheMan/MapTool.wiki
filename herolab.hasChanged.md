##### &bull; Introduced in version 1.5.0
Returns a boolean value of true if the portfolio file has been modified based on the latest stored data on the token, otherwise returns false. *See [herolab.refresh()](https://github.com/JamzTheMan/MapTool/wiki/herolab.refresh) to update the token's portfolio information.

### Usage
> 1. herolab.hasChanged()
> 2. herolab.hasChanged(id)

#### Parameters
> 1. id - The token id of the token to name, defaults to the Current Token.

### Example
> 1. [isDirty = herolab.hasChanged()]