

Microsoft just announced the next version of its open source software development framework, .NET Core. The new version, i.e., .NET Core 2.0 is much improved and mature version compare to its predecessor, 1.0.
.NET Core is Microsoft’s open source, cross platform framework to build Web and mobile apps. Microsoft just released the new and improved version of .NET Core. The new version is .NET Core 2.0. Not only .NET Core 2.0 is faster than its predecessor 1.x, it also brings several new features.

.NET Core 2.0 has been deployed to Azure Web Apps. It is now available in all Azure regions.

.NET Core 2.0 includes major improvements that make .NET Core easier to use and much more capable as a platform. The following improvements are the biggest ones and others are described in the body of this post. Please share feedback and any issues you encounter at dotnet/core #812.

<div align="center">
<img src="https://github.com/satyamt859/Documentation/blob/master/images/Visual%20studio.PNG?raw=true">
</div>

###  Visual Studio versions with Supporting Framework....................


******Installing .NET Framework 4.7 ******

I am going to install .NET framework 4.7 for Visual Studio 2015 & 2017. Let me explain the process and troubleshooting steps one by one.

If you do not have Visual Studio 2017 already installed on your machine, then you can go to the Microsoft official download link for Visual Studio 2017 and install it from there. Since it gets installed successfully, you do not need to worry about the troubleshooting. Just make sure to choose all the required components during installation.

However, if you have Visual Studio 2017 already installed and you just want to install .NET Framework 4.7 but you are unable to install it due to any reason, then please go through the below steps

![](C:\Users\tiwarsat\Desktop\core2.0)

Open Visual Studio 2017 and open the template for creating a console application. Here, you should notice that it is showing I can choose .NET Framework 4.6.2 as the latest version. However, just below the .NET Framework 4.6.2, there is an option to look for more frameworks.


(C:\Users\tiwarsat\Desktop\core2.0)


**### Step 2 - Search for more Frameworks**

Click on the link to search for more Frameworks. It opens a web page -- navigate to the page from where you can download .NET framework 4.7. You'll find that there are 3 options for downloading and installing .NET framework 4.7. Following is a screenshot from the same link:


**### Platform Improvements**

.NET Core 2.0 offers a single Linux implementation that works on multiple Linux distributions. .NET Core 1.x required that you download a distribution-specific Linux implementation.

.NET Core 1.x on macOS required the OpenSSL toolkit's cryptographic library. .NET Core 2.0 uses the Apple cryptographic libraries and doesn't require OpenSSL, so you no longer need to install it.


Other Features

.NET Core 2.0 with Visual Studio 2017 v 15.3 now installs several new project templates including JS libraries and frameworks including Angular, Aurelia, Knockout, React, React-redux and Vue development.
Authentication app support in templates
Azure diagnostics and live analytics
No need to reference individual packages. One package will do it all.
New and improved Visual Studio tooling and great VS Mac support available now.



