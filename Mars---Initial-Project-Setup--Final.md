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
Run the webpack and test the application if OK

##Remove the parts of the  generated angular 2 application##
Removed all unwanted angular  folders/files from the ClientApp folder. Ex. counter/fetchdata/home/navmenu.
Update the app.component and app.module accordingly
Run the webpack and test the application if OK

##Angular Material Changes##
Add in package.json
@angular/material and hammerjs
Add in webpack.config.vendor 
'@angular/material',
'hammerjs/hammer.min.js'
Regenerate the webpack --config webpack.config.vendor.js .. Note this command is project.json file
Add in the reference for angular material in the app.module
import { MaterialModule } from '@angular/material';
MaterialModule.forRoot()
In the app.component.html -- add a sample tag for angular materail
<md-toolbar color="primary">
        <span>
            <md-icon class="icon-20">pets</md-icon>
            LeashedIn
        </span>
    </md-toolbar>

In the site.css add following imports
@import '~https://fonts.googleapis.com/icon?family=Material+Icons';
@import '~@angular/material/core/theming/prebuilt/deeppurple-amber.css';

##Webpack changes for css ##
In the webpack.config - had to make the following changes to generate the styles.css
var ExtractTextPlugin = require('extract-text-webpack-plugin');
var extractCSS = new ExtractTextPlugin('styles.css');
Commented out the existing loader and used the new one
// { test: /\.css$/, loader: 'to-string!css' },
  { test: /\.css/, loader: extractCSS.extract(['css']) },

Added the extractCSS to the plugins array

In the bootclient.ts added the following import for the css 
import'./styles/site.css';
The above was added since the main entry point for webpack in bootclient and there are no other entry points so...
Regenerate the webpack.config.vendor and webpack -- Make sure the following files are created under wwwroot/dist
main-client.js
styles.css
vendor.css
vendor.js
vendor-manifest.json

## Updates in views for to  reference the generated files from Webpack  ##
In the _layout.cshtml add the following references
 <link rel="stylesheet" href="~/dist/vendor.css" />
 <link rel="stylesheet" href="~/dist/styles.css" />

In the index.cshtml add the following to bootstrap angular and references
<app >Loading...</app>

<script src="~/dist/vendor.js" ></script>
@section scripts {
    <script src="~/dist/main-client.js" ></script>
}
