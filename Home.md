Welcome to the GooS-In-CSharp wiki!

# Prerequisites
### Download Openfire Server
You can download it [HERE](http://www.igniterealtime.org/projects/openfire/). Once downloaded, launch the installation exe et follow the instructions. Add a shortcut to your desktop or pin it to your taskbar for convenience.

### Configure Openfire Server
1. Launch the Openfire Server and you'll see the following window:<br/>
![Openfire Server window](https://github.com/Thialala/GooS-In-CSharp/blob/master/Images/0_OpenfireLaunch.PNG)
2. Click on Launch admin. It will open a page in your web browser<br/>
3. Choose your language
4. Change the **Domain** to **_localhost_** <br/>
![Openfire server domain choice](https://github.com/Thialala/GooS-In-CSharp/blob/master/Images/1_OpenfireDomain.PNG)
5. Choose embedded database
![Openfire server database choice](https://github.com/Thialala/GooS-In-CSharp/blob/master/Images/2_OpenfireDBChoice.PNG)
6. Set the password for the **admin** user.
7. Connect to the server using the **admin** user with the right password
![Openfire server admin connection](https://github.com/Thialala/GooS-In-CSharp/blob/master/Images/3_OpenfireAdminConsole.PNG)
8. You will end up to the following admin page where you'll add users for the tests
![Openfire server admin page](https://github.com/Thialala/GooS-In-CSharp/blob/master/Images/4_OpenfireAdminPage.PNG)
9. Create users
Create the following users:
  *  **user**: sniper **password**: sniper
  *  **user**: auction-item-54321 **password**: auction
  *  **user**: auction-item-65432 **password**: auction
![Openfire server create users](https://github.com/Thialala/GooS-In-CSharp/blob/master/Images/5_OpenfireUserCreation.PNG)

# IDE & Packages
## IDE
* [Visual Studio Community 2013](https://www.visualstudio.com/en-us/news/vs2013-community-vs.aspx)
* [NuGet Package Manager] (https://visualstudiogallery.msdn.microsoft.com/4ec1526c-4a8c-4a84-b702-b21a8f5293ca) 
* [Resharper] (https://www.jetbrains.com/resharper/)
* [SpecFlow extension] (https://visualstudiogallery.msdn.microsoft.com/9915524d-7fb0-43c3-bb3c-a8a14fbd40ee)

## Packages from Nuget and Third party dll
* [NUnit] (http://www.nunit.org/) 
* [FluentAssertions] (https://github.com/dennisdoomen/fluentassertions/wiki) for Assertions in a TDD and BDD-style
* [SpecFlow] (http://www.specflow.org/) : for Acceptances tests/BDD
* [TestStack.White] (http://teststack.azurewebsites.net/white/index.html) for UI automation
* [agsXMPP] (http://www.ag-software.net/agsxmpp-sdk/) library for XMPP (directly included in solution)

## Chapter 11 Passing the First Test
This chapter is to test the Walking Skeleton. Here is the definition reminder : A “walking skeleton” is an implementation of the thinnest possible slice of real functionality that we can automatically build, deploy, and test end-to-end.

I enabled the  **Restore Nuget packages** feature. Once packages restored, you can run the first specflow scenario and see it pass :) by right cliking on file **SingleItemJoin.feature** then **Run SpecFlow Scenarios**.

![Run SpecFlow Scenarios](https://github.com/Thialala/GooS-In-CSharp/blob/master/Images/6-RunSpecFlowScenario.PNG)