Create Web App targeting asp.net core
With empty template
Add dependencies in the Project.json
Restore packages
Refer Steve Ardalis link
asp.net core and organizing folders in features https://msdn.microsoft.com/magazine/mt763233

May be there is no need for feature based application and the empty template can be created using Yeoman template as well
-refer https://docs.asp.net/en/latest/client-side/yeoman.html


Configure Services
Configure the middleware pipeline

And typings.json file.
Add node config
Make sure you have the typings file before you do npm restore otherwise it will not create the typings folder
And add required packages.
Restore packages

Create webpack config’s
Refer to Steve Sanderson’s blog about it
http://blog.stevensanderson.com/2016/10/04/angular2-template-for-visual-studio/
Refer Angular Quick Start for initial setup in the For Angular 2 ..Note here we are using webpack instead of systemjs 
https://angular.io/docs/ts/latest/quickstart.html

(The below commands are present in the project.json)
Run commands in cmd prompt  first 
webpack --config webpack.config.vendor.js
webpack

