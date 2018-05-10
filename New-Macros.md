## Work in Progress! 
_Need to pull in the various forum post and wrap some real documentation around new macro functions in this fork...._
___

### requestURL(string URL), return string
Pass a URL string and it will return any data from that source. This will perform a GET request.

Sample:
`[r: requestURL("http://www.gooogle.com")]`


### sendURL(string URL, string payload), returns string
Pass a URL string and a payload and return any data from that source.

Sample:
`[r: results = sendURL("https://discordapp.com/api/webhooks/yourkey/slack", json.set("{}", "text", "XP was just awarded!"))]`

### setTokenOpacity(.05-1.0, [ID])
Change the opacity of a token. Pass a float value between .05 to 1.0 (for 5% to 100%) and optionally the ID of the token.

### getTokenOpacity([ID])
Return the current opacity of a token.

![Token Opacity](http://forums.rptools.net/download/file.php?id=8286)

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
