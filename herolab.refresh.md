##### &bull; Introduced in version 1.5.0
Refresh the Hero Lab data associated with this token which will update the statblock and stored images. It will also set the tokens Portrait to the first image in Hero Lab, the tokens Portrait as the second image in Hero Lab, and the Handout image as the 3rd image in Hero Lab.

It will return a 1 if successful, otherwise it will return a 0.

### Usage
> 1. herolab.refresh()
> 2. herolab.refresh(id)

#### Parameters
> 1. id - The token id of the token to name, defaults to the Current Token.

### Example
> 1. [success = herolab.refresh()]