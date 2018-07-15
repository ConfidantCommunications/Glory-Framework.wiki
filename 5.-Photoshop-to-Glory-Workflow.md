If you have Glory applications with much graphical content, you can save lots of time by using the included Photoshop automation scripts found in the /photoshop_scripts directory.

[Check out the video walk-through found on YouTube.](http://www.youtube.com/watch?v=FhxbsDOi-5E)

## Directions
1. Place both scripts in your Photoshop scripts folder. On Mac this is (/Applications/Adobe Photoshop CS5/Presets/Scripts/). On Windows this is (C:\Program Files\Adobe\Adobe Photoshop CS5\Presets\Scripts). Change CS5 to your version of course.
2. Restart Photoshop.
3. Open your PSD document. Ensure that layers have appropriate names without spaces, and that there are no layer folders. Also ensure that the PSD pixel dimensions match those of the Glory application (settings in config.nmml).
4. Select File>Scripts>Export Layers to Glory Files
5. For a destination, create a folder within your assets folder (within the framework).
6. For a prefix, use 'actor' (no quotes).
7. Choose PNG-24 if you need layers to have transparency. Otherwise PNG-8 or JPG are fine.
8. Be sure to check Trim Layers, and also Transparency if you need it.
9. Click Run. The script should output a file for each layer into your target directory.
10. Now you are ready for the XML. Select File>Scripts>Export Glory Layout XML.
11. This writes an XML file into the same directory as your PSD file.
12. Open the XML file in a text editor. It contains the XML required for a single page in Glory. 
13. **Important:** add the enclosing folder name to your actor src attributes if you created a folder in /assets. So if you exported into the "assets/page1" directory, the actors should have src="page1/theFileName.png" for example.
14. Copy the XML and paste it into the /assets/config.xml file at the same level as the other sample pages (within the <pages></pages> tags). The framework orders the pages according to their order in the XML file.
15. You should be able to compile your application now and see your layout.