##### &bull; Introduced in version 1.5.0
Refresh the Hero Lab data associated with this token which will update the statblock and stored images. 

It will also refresh the token's images (just like when the token is created). The token's Portrait from the first image in Hero Lab, the token's Portrait from the second image in Hero Lab, and the tokens' handout image from the 3rd image in Hero Lab.

It will return a 1 if successful, otherwise it will return a 0.

### Usage
> 1. herolab.refresh()
> 2. herolab.refresh(id)

#### Parameters
> 1. id - The token id of the token to name, defaults to the Current Token.

### Example
> 1. [success = herolab.refresh()]