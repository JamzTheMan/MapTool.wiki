##### &bull; Introduced in version 1.5.0
Returns the asset id of the image retrieved from Hero Lab for a Token. Hero Lab can store 0 to n images for a given character. The index is the order Hero Lab stores the images (not the display order in Hero lab). Index always starts at 0.

### Usage
> 1. herolab.getImage(index)
> 2. herolab.getImage(index, id)

#### Parameters
> 1. index - The index of the image you wish to retrieve
> 2. id - The token id of the token to name, defaults to the Current Token.

### Example
> 1. [portraitImage = herolab.getImage(0)]
> 2. [setTokenImage(portraitImage)]

<br>
_*Note: The index is shown next to the image when edit a token._

![Hero Lab Image Support](http://forums.rptools.net/download/file.php?id=8287)