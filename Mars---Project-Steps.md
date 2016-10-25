This document lists the step by step guide for the Mars Setup Guide

##Initial Project Setup##

1. Create an empty aspnet core project using the Yeoman generator
Details in the link https://docs.asp.net/en/latest/client-side/yeoman.html
Restore and Run the Application using the below commands

**dotnet restore** 

**dotnet watch run** or
**dotnet run **

Run the application to see whether the initial application works

##Add MVC to the application##

Add the packages & dotnet restore

Add  MVC middleware 

Add the controllers and Views Home  & shared (Layout/Imports & Start)
Get the initial home page working

## Client Side Config Files ##
Add the following files in order
typings.json (root)
package.json(root)
tsconfig.json(ClientApp)

The initial content for the above files can be got from Steve Sanderson's default spa app

Run npm install to install the libraries mentioned in the package.json

## Client Side Webpack Build Config Files ##

Add the 
webpack.config.js
webpack.config.vendor.js
The contents of the above files can be got from Steve Sanderson's default spa app
Update the project.json for the webpack details including the 'scripts' section

## Initial Angular App and use that directive in cshtml ##
Add the initial angular app and components
Generate the vendor files in the dist folders using the webpack  --config webpack.config.vendor.js
Generate the app files using webpack
Add the file references in index.html