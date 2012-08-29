The Glory Framework is configured primarily using the config.xml file found in /assets. Open up that file in a text editor, preferably one that features syntax highlighting. 

A basic config file only requires the following basic structure:

	<?xml version="1.0" encoding="UTF-8"?>  
	<pages>  
		<controls></controls>  
		<page id="title" type="normal" original="" width="960" height="640">  
			<actor id="bg1" z="0" type="prop" x="0" y="0" width="960" height="640" src="title/title.jpg" ></actor>  
		</page>  
	</pages>  
## Controls
Of course, you will want to have some controls to flip between pages. A control tag looks like this:

	<button id="bOptions" action="pageSkipTo:options" z="18" x="849" y="-11" width="111" height="71" src="nav/bOptions.png"></button>

Place that tag within the <controls></controls> tags. Right now just "buttons" are available but future releases of the framework may allow for other controls such as those found in HaxeWing.

Currently there are three official button actions available:
* pageSkipTo
* pageForward
* pageBackward

When you use pageSkipTo, follow it with a colon and the id of the page you want to visit when the button is pressed. The example above summons the "options" page.

## Pages
Pages are holders for actors, which are the graphics, etc. displayed on screen. There are currently two valid values for the "type" attribute:
* normal
* overlay

Normal pages will obey the pageForward and pageBackward navigation and are included in the normal page ordering. Alternatively, overlay pages are intended for modal-style dialogs, and once they are dismissed the application returns you to the page you were on when you left.

