### herolab.getInfo([ID])
Get basic information about the Hero Lab data associated with this token.

### herolab.refresh([ID])
Refresh the Hero Lab data associated with this token

### herolab.isMinion([ID])
Returns true/false if token is a hero lab "minion" token

### herolab.getMasterName([ID])
Return the name of the "Master" character and is the characters original name as defined in the Portfolio and may not be the same as the token.

### herolab.XPath()
As we now have access to the XML HL statblock, I added a macro that retrieves data from that statblock based on the XPath expression passed. You can also retrieve the HTML or Text statblock as well for use in your macros.

Sample: 
`[r: race = herolab.XPath('/document/public/character/race/@name')]`

### herolab.getImage(integer)
Pass an interger 0-n to retrieve the image at that index of image array pulled from the Hero Lab portfolio

![Hero Lab Image Support](http://forums.rptools.net/download/file.php?id=8287)
