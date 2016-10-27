#Below list the set of steps to get the initial Setup for the MARS project#
#The reference project is MARS7#

## Initial Project Creation ##
Generate the initial project from VS studio using the Asp.net Core Angular 2 starter application.
Run the application to make sure it works

## Remove unwanted parts of the generated application ##
Remove BootServer file.
Remove the corresponding serverBundleConfig from the webpack.config
Remove the main-server.js file from the dist folder of the Client App folder.
Remove asp-prerender-module and asp-append-version attributes from the index.cshtml and _layout.cshtml.
Run the webpack.config and test the application if OK

##Remove the parts of the  generated angular 2 application##


