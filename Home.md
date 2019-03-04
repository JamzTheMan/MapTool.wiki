> Where can I get some help/support?

There's a few places you can reach me.
1. To report a bug or request an enchancement -> https://github.com/JamzTheMan/MapTool/issues
2. To chat or find other MapTool Users on Discord -> https://discord.gg/gevEtpC
3. To post general questions on the forums -> http://forums.rptools.net/viewtopic.php?f=60&t=23681

> What happened to the Launcher?

MapTool is now packaged using standard Oracle javapackager's Native OS executable. The normal java.exe, javac.exe, and javaw.exe are not packaged with the supplied JRE as a security precaution (preventing other programs from using the supplied JRE for nefarious reasons!). This made the Launcher obsolete and incompatible.

> If the Launcher is gone, where can I customize memory settings?

Easy! Within MapTool, go to the Edit menu, click Preferences, then click the Startup tab. Be sure to restart MapTool after any changes here for them to take effect.


> JVM Memory settings are not saving on the Edit -> Preferences -> Startup tab!

Be sure you are entering valid Java JVM settings. They should end with either a **K, M,** or **G**. e.g. 2048M or 2G.  
_I recommend 2G to 4G for Max memory settings and a Stack Size setting of 4M._


> Map tool will no longer start after changing Startup settings!

This can happen sometimes if you've entered something your system can not support or doesn't like. To clear all your settings, start MapTool with a -reset appended to the end. e.g. In windows, copy the shortcut, edit the properties, and for "Target" add -reset at the end like **C:\Users\Jamz\AppData\Local\MapTool\MapTool.exe -reset**
_Note: Create a copy or change it back after launching MapTool otherwise it will reset your settings again!_

> The -reset option isn't working, what now?

You can manually edit the startup settings. They are stored in the jvmuserargs.cfg file at the following locations, specifically under the [JVMUserOverrideOptions] header:
 * Mac: ~/Library/Application Support/net.rptools.maptool.client/packager/jvmuserargs.cfg
 * Windows: C:\Users[username]\AppData\Roaming\net.rptools.maptool.client\packager\jvmuserargs.cfg
 * Linux: ~/.local/net.rptools.maptool.client/packager/jvmuserargs.cfg