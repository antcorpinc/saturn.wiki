1.Bower files 
The .bowerrc file contain details of where the external client libraries will be copied to  . The default location is wwwroot/lib but it can be changed as needed
The bower.json & .bowerrc files can be created by --> creating a new file by the type bower configuration file from the VS 2015 -> Add New Item.
Client side packages can be added by adding the libraries ex. bootstrap to the bower.json file at the path . Ex.(D:\DEV\ANT\saturn\src\Saturn\bower.json)

2. npm file
The package.json files contain libraries needed in the project . The 2 sections of interest are

**dependencies** - Contains libraries needed in the application

**devDependencies** - Contains libraries needed for development but not in the application.

3. Gulp Tasks
Whwnever a new package is added to the dependencies section of package.json the corresponding changes need to be done in the gulpfile.js in the **lib:** so that it gets copied to the wwwroot/lib.
For now we have added some libraries vis bower , we cn later change it as part of refactoring to get it from node it self so that it remains consistent 