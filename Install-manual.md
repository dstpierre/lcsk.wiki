# Manually installing LCSK

While [[installing via NuGet|install-nuget]] is quick, you can easily add LCSK to an existing ASP.NET 4 project. LCSK do not have any MVC or Web Form requirements. The demo project is built on top of MVC only due to a self-preference.

1. Install the only dependency SignalR:
  ```
  Install-Package Microsoft.AspNet.SignalR
  ```
1. Add the LCSK folder found in the Demo project to the root of your web application.
1. [[Add the visitor chat box|visitor-chatbox]]
1. [[Set password|config]]
1. [[Login as an agent|multiple-agent]]

Please note that when you install Microsoft.AspNet.SignalR NuGet will add javascript files to your ~/Scripts folder. We've included the SignalR and jQuery .js file in the LCSK/js folder. It's up to you to take the file structure you like, simply change the script tag to reflect your choices.

