## Custom Logo
Click the "Upload Custom Logo" button to upload your own logo into the scoreboard. <br>
also included in the download are 2 images that can be used as alternatives to a logo, 8-ball and 9-ball<BR>
images can be used to display what game is being played. Really there is no wrong way to use this image spot.<br>
<i>see also. [Custom Logo Checkbox Text](https://github.com/ngholson/g4ScoreBoard/wiki/Customizations#custom-logo-checkbox-text)</i>
<br><br><br>

## Themes
Currently there are 2 themes you can choose from, Dark and Yami. _(Yami is the new default theme in OBS v28.)_
Plans are to add more in the future.<br><i> See also. [Themes](https://github.com/ngholson/g4ScoreBoard/wiki/Themes)
<br><br><br>

## Custom Logo Checkbox Text
 _**UPDATE: to change the Custom Logo display text, simply click on the text and type what ever you wish in the box.**_
<br>
The logo name is limited to 13 characters. The software will automatically trim the name if necessary.
<br><br>

<strike>
You can change the name displayed for the custom Logo in the settings box by changing the following line in control_panel.html.
there is a 13 character limit. The software will automatically trim the name.

```
control_panel.html

11 <html>
12    <head>_
13	 <script
14	 //---------------------------------------------------------------------------------------------
15	 var versionNum = "1.6.0-28-daily-20220907";
16	 var cLogoName = "Custom";  <-- change this line to anything you like. 
17	 //---------------------------------------------------------------------------------------------
18	 </script>
```
</strike>


