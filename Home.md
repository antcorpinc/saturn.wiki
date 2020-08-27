  private static  AssumeRoleAWSCredentials  AssumeRoleToLoggingSAndboxAccount()
        {
            using (var stsClient = new AmazonSecurityTokenServiceClient())
            {
                // with this call we get temporary credentials for the IAM account
                // var getSessionTokenResponse =  await Task.Run(async () => await stsClient.GetSessionTokenAsync());
                var getSessionTokenResponse =  Task.Run(async () => await stsClient.GetSessionTokenAsync()).Result;
                var assumeRoleCredentials = new AssumeRoleAWSCredentials(
                    getSessionTokenResponse.Credentials, // = credentials in IAM account
                                                         //creds,
                    $"arn:aws:iam::397306551733:role/DCSTeamCybage-Administrator", // = role you want to assume
                    "test-session");
                return assumeRoleCredentials;

            }
        }
Messaging /Inbox/Read notification Etc
https://getstream.io

Bundling & Minification in .net core
https://tattoocoder.com/simplifying-bundling-and-minification-asp-net-core/

Twilio in .net core
https://carlos.mendible.com/2017/03/02/twilio-with-net-core/

Angular 2 and Http
http://www.syntaxsuccess.com/viewarticle/angular-2.0-and-http

CLIENT SIDE debugging in VS 2017
https://blogs.msdn.microsoft.com/webdev/2016/11/21/client-side-debugging-of-asp-net-projects-in-google-chrome/

angular 2 - jules kremer
https://www.youtube.com/watch?v=VVnLYsKZseY
angular 2 and asp.net core
http://www.telerik.com/blogs/cooking-with-aspnet-core-and-angular-2
https://www.youtube.com/watch?v=1Fe-L6pd3gw
Inastall this for easy git management.Soecially useful when there are git issues from VSCode -- You just have to stage
and then commit for below ..You can set the configure Git with uid/pwd from the settings->option and add the appropriate repository
https://desktop.github.com/


Angular 2 with CLI video
http://juristr.com/blog/2016/10/lets-create-ur-first-ng2-app/


**Auto Import ** extension for Visual Studio code for angular 2 intellisense

NET Core – Getting started with GIT and VSCode via Visual Studio Team Services
https://blogs.msdn.microsoft.com/luisdem/2016/10/18/net-core-git-vsts-vscode/

Docker for windows
https://blogs.msdn.microsoft.com/monub/2016/09/20/145/
Welcome to the saturn wiki!

https://blogs.msdn.microsoft.com/dotnet/2016/09/07/the-week-in-net-972016/

.net standard
http://nicksnettravels.builttoroam.com/post/2016/09/11/NetStandard-what-is-it-and-why-do-I-care.aspx
good blog
https://weblog.west-wind.com

webapi and redis 
https://t.co/1hL6iY7Pun
asp.net core - running env specific services
http://andrewlock.net/configuring-environment-specific-services-in-asp-net-core-part-2/?utm_content=buffer06ffa&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer

Application Pre- Requisites
1. Setup asp.net core by following the below steps
Go to this link https://docs.asp.net/en/latest/getting-started/installing-on-windows.html
and follow the steps under **Install ASP.NET 5 with Visual Studio**
(-Install Visual Studio 2015, - Install ASP.NET 5.,Enable the ASP.NET 5 command-line tools. Open a command-prompt and run:)

2. We will be using either Visual Studio  installed as part of  the previous step or Visual Studio Code 
To install Code set up from the following link
 https://code.visualstudio.com/
3. npm install
download npm from https://nodejs.org/en/
SAmple video ->https://docs.npmjs.com/getting-started/installing-node
3. Repository
Install git tools from the following link 
https://git-scm.com/
Create a local folder for the code 
Open Git cmd and go to the above create folder
Run the following command
git config --global user.name "username" where username is the user account that the owner has given
You can validate whether the user name has been set correctly by validating with the below command
git config user.name

Clone the repository by running the below command
git clone https://github.com/antcorpinc/saturn.git
Now you can open the **saturn** folder in command and should be able to checkin/checkout

**Build and Run the Application **
In Visual Studio Code , Open cmd and go to the folder where the project.json location 
To build the application run the command from that location
dnu restore

To run the application , execute the command
dnx web 
The above will let know the port the application is available , open the browser from that location to view the application

To generate the .js file from the .ts file , execute the command 
npm run tsc

**Debugging  Tool**

Install the Augury debugging tool from 

https://augury.angular.io/

**SQl  Server 2014 Express with tools Installation instructions**
Download Link
https://msdn.microsoft.com/en-us/sqlserver2014express.aspx?f=255&MSPPError=-2147217396
Download the SQLEXPRWT_x64_ENU  which is Sql server express 2014 with tools – This includes the management studio as well.
I have downloaded the same and copoed to C:\usefulldownloads\sqlserver-2014-Express-WithTools
Click the saved installable.
In the first screen 
Select the** New Sql Server Standalone option ....**
In one of the screens(Instance Configuratio) make sure you select the Default Instance option , note by default it is not selected ..Othere screens select deffaults and proceed . Once the installation is complete ou can verify by going to 
Start->Run -> Sql Management
Select the sql server 2014 management studio
It will open the sql server management studio , select defaults and click connect button#
You are now connected to the local sql server.
 
Enabling Migrations to create database
Run cmd
Go to the folder where the project.json file is for the web app Ex.
D:\DEV\ANT\saturn\src\Saturn
then execute the following command assuming there is no v1 
D:\DEV\ANT\saturn\src\Saturn>dnx ef migrations add v1  
and then
D:\DEV\ANT\saturn\src\Saturn>dnx ef database update

The above will create the database and the tables 
Sometime the database is not updated then in that case delete the database and run the above update command and refresh the databases in sql management studio


 
