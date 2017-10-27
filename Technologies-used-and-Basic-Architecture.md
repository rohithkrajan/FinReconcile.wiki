### Technologies Used
* C#
* ASP.NET MVC 5
* Bootstrap,Jquery
* Specflow for BDD (http://specflow.org/) 
* Microsoft Azure for **Hosting**
* CI/CD is implemented for this project using Visual Studio Team services .Any code change in master branch is automatically built, tested and deployed to http://finreconcile.azurewebsites.net/ 
* Living Documentation Generation using http://www.picklesdoc.com/

### Build 

* do a git clone
* restore packages  in the src directory
    nuget restore
* msbuild finreconcile.sln

### Debug it yourself

You need Visual studio 2017 to debug and work on this project