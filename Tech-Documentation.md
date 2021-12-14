# Technical Documentation
## Installation
## Requirements
To use this application and database, users will need:
* Access to an Internet connection
* An installation of Microsoft Visual Studio 2019
* A Microsoft account to log-in to Visual Studio and Github (optional)
## Process

To install the application, navigate to the code page page. Select the "Code" dropdown menu, and then select the "Download ZIP" button. 

After downloading the ZIP, unzip and extract the files. Open Visual Studio, and then from the editor, open the solution from the folder.

## Architecture

The application was created using the Visual Studio 2019 architecture ASP.NET Core MVC (Model-View-Controller)


## Frameworks and Libraries

The target framework of the application is built on .NET Core 5.0, the most current framework that is supported by Microsoft.
ASP.NET Core MVC utilize scaffolding to create views and generate code. Using this framework an MVC application is created that is fully functioning at the start of the process.  The Models will consist of the classes that are built to utilize the data.  The Views are the user interface that will display the data. The Controllers are the C# classes that route the various requests from the view files and send a corresponding response.  The framework consists of HTML, Javascript, CSS and C#.

Entity Framework Core will create a database from the settings in the application.  For your application to use Entity Framework you must open the Nuget package manager. Right click on the project and select ‘Manage Nuget packages’, and verify that both Microsoft.Entity.FrameworkCore.SqlServer and Microsoft.Entity.FrameworkCore.Tools are installed.

EF (Entity Framework) will create a local SQL database, from the ConnectionStrings specified in the appsettings.json file. Once created this file can be viewed in the SQL Server Object Explorer.

The ASP.NET Core MVC application uses the Bootstrap library for CSS styling.  The beginning style is basic and each of the user pages have been altered to reflect the individuality of the developer designs.

## Endpoints and Routes

The routing for the application begins at the index view, because there is a shared _Layout.cshtml file the index view incorporates the navigation bar from the _Layout file.  The shared_Layout file provides routes to each separate controllers in the application. These anchors provide a link via routing the HTTP request.

The endpoint/routing for each page uses the HTTP request from the view to the C# file that is the page controller.

## React

The comment section (not the comment edit) user interface is react components.  Much of the code can be found at the ReactJS ASP.Net Core MVC tutorial.  The tutorial uses hard coded data however.  This app uses the data from the attached SQL database.  Viewing the comment controller [CommentController](https://github.com/dunck2020/CoffeeHouseProducts/blob/master/Controllers/CommentController.cs) illustrates how the data us passed from the components to the back end via the routing.  

## Deployment

The project will be accessible over the internet. At this time the project has not been deployed. There are several options available for web hosting and deployment. Possibly in the near future The Book List will be deployed for everyone to use.

