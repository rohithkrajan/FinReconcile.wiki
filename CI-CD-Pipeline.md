An end to end build ,test and deploy pipeline is setup using VSTS and Azure app Services platform.

![vsts azure integration](https://docs.microsoft.com/en-us/vsts/build-release/apps/cd/azure/_shared/_img/vscode-git-ci-cd-to-azure.png)

Any code commited to master branch is automatically deployed .

Complete automatic deployment is setup using Visual Studio Team Services which is currently doing the automatic deployment .As I cannot share the VSTS link here,I have also setup a build  in appveyor as well. You can find the latest build and history here https://ci.appveyor.com/project/rohithkrajan/finreconcile

And the tests run https://ci.appveyor.com/project/rohithkrajan/finreconcile/build/tests 
