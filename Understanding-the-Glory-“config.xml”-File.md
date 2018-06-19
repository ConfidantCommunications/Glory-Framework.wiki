The Glory Framework is configured primarily using the config.xml file found in /assets. Open up that file in a text editor, preferably one that features syntax highlighting. 

A basic config file only requires the following structure:

	<?xml version="1.0" encoding="UTF-8"?>  
	<pages>  
		<controls></controls>  
		<page id="title" type="normal" original="" width="960" height="640">  
			<actor id="bg1" z="0" type="prop" x="0" y="0" width="960" height="640" src="title/title.jpg" ></actor>  
		</page>  
	</pages>  
**IMPORTANT:** There must be one page with an id attribute of “title”. This serves as the “home” page of the framework.

## Controls
Of course, you will want to have some controls to flip between pages. Here’s an example:

	<button id="bOptions" action="pageSkipTo:options" z="18" x="849" y="-11" width="111" height="71" src="nav/bOptions.png"></button>

Place that tag within the `<controls></controls>` tags. Right now just "button" tags are available but future releases of the framework may allow for other GUI controls such as those found [here](http://haxe.org/doc/libraries?lang=en).

Currently there are three official button actions available:
* pageSkipTo
* pageForward
* pageBackward

When you use pageSkipTo, follow it with a colon and the id of the page you want to visit when the button is pressed. The example above summons the “options” page.

If you do not want controls that persist on every page, use “control” actors for your navigation, as described in the Actors section below.

## Pages
Pages are holders for actors, which are the graphics, etc. displayed on screen. Each page should have a unique id, and there are currently two valid values for the "type" attribute:
* normal
* overlay

Normal pages will obey the pageForward and pageBackward navigation and are included in the normal page ordering. Alternatively, overlay pages are intended for modal-style dialogs, and once they are dismissed the application returns you to the page you were on when you left.

When you define an overlay page, be sure to include an actor of type “control” which is able to dismiss the overlay. See this example:

	<page id="options" type="overlay" original="" width="960" height="640">
		<actor id="background" type="prop" z="0" x="0" y="0" width="960" height="640" src="options/actor_0000_background.png"></actor>
		<actor id="limerick" type="control" action="pageSkipTo:limerickPage,transitionOut:options" z="5" x="235" y="366" width="198" height="185" src="options/actor_0005_limerick.png"></actor>
		<actor id="close" z="6" type="control" action="transitionOut:options" x="860" y="40" width="50" height="50" src="closeX.svg" ></actor>
	</page>

Note in the above example that it is possible and necessary to provide two actions to actors which trigger a page change. The “transitionOut:yourPageId” action is necessary to dismiss the overlay page which is currently displaying – just separate that command from the other commands using a comma.

## Actors
It is good practise to give each actor in your application a unique id, even if actors are in separate pages. Otherwise you may experience errors due to duplicate view mediators, if you must know.

You may have noticed that the actor tags have two valid type attributes:
* prop
* control

If the actor is not intended to be clickable, use the “prop” value to save memory. Currently actors are added in the order which they appear in the config.xml file. The z attribute is currently useless but may be used in the future.

Actors may be .png,.jpg,.gif,.svg, or even swf assets. All actors may be referenced using a file path in the "src" attribute, except for swf assets which follow the embedding names specified in the [OpenFL documentation](http://www.openfl.org/learn/tutorials/using-swf-assets/). SWF assets may be embedded as an entire file e.g."swflibrary:" or just a particular MovieClip, e.g. "swflibrary:MyMovieClip". See the example directory for a code sample.

## Sounds
Use a sound tag within a page to make a sound available for playback:

	<sound id="s_limerickPage" src="p1/limerickPCM.wav" autoPlay="false" ></sound>

I recommend using a wav file encoded in PCM codec for widest compatibility among devices. If you try another codec and want it to work in HTML5, be sure to test it on different browsers. Seriously.

Sound settings currently feature an autoPlay flag. Future releases will feature a "loop" attribute.

## Page Transitions
Each page has "transitionIn" and "transitionOut" functions. They default to simple 1-second fades, but these can be overridden by using the custom page class feature. By editing the "transitionOutTime" attribute on the page tag in the config.xml file, you have control over whether the transitionIn overlaps with the transitionOut. See the provided config.xml file and custom page class file to see examples of this.