The “project.xml” is used to configure your project in many ways. The [OpenFL site](http://www.openfl.org/lime/docs/project-files/xml-format/) has lengthy documentation for that. Detailed here are the important parts for using it with Glory Framework.

##The appMode flag
`<define name="appMode" />`
This is a single configuration option but has important, powerful effects throughout the framework when enabled. When enabled, it causes your assets to be embedded in the app (Flash) or completely loaded at startup (HTML5). When disabled, Glory Framework will load the assets for each page on an as-needed basis, i.e. whenever a page change is requested.