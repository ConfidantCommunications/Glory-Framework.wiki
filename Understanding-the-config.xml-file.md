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

Currently there are three official actions available:
* pageSkipTo
* pageForward
* pageBackward
When you use pageSkipTo, follow it with a colon and the id of the page you want to visit when the button is pressed.
