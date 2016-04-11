Welcome to the saturn wiki!

Application Pre- Requisites
1. Setup asp.net core by following the below steps
Go to this link https://docs.asp.net/en/latest/getting-started/installing-on-windows.html
and follow the steps under **Install ASP.NET 5 with Visual Studio**
(-Install Visual Studio 2015, - Install ASP.NET 5.,Enable the ASP.NET 5 command-line tools. Open a command-prompt and run:)

2. We will be using either Visual Studio  installed as part of  the previous step or Visual Studio Code 
To install Code set up from the following link
 https://code.visualstudio.com/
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
