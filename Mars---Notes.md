1. Whenever you add  any packages in the project.json , make sure to run dotnet restore before running dotnet run
2. Whenever you add  any packages in the package.json , make sure to run npm install before running the application.
3. Whenever you add external packages in the package.json . make sure to add to vendor.js and run the webpack--config webpack.config.vendor.js
