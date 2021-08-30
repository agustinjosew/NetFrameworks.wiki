Welcome to the NetFrameworks wiki!


[KESTREL](http://www.codedigest.com/quick-start/5/learn-kestrel-webserver-in-10-minutes)

Kestrel is an open source, cross platform, light weight and a default webserver used for Asp.Net Core applications. Asp.Net Core applications run Kestrel webserver as in-process server to handle web request. Kestrel webserver is based on async I/O library called  [libuv](https://github.com/libuv/libuv) primarily developed for Node.js.

By default, all Asp.Net core project templates include Kestrel webserver when we create new Asp.Net Core Projects. As said before, Kestrel is a very light weight webserver that does not have every advanced features of webservers like IIS, Nginx, Apache, etc has. Due to its lightweight nature, Kestrel provides better request processing performance to Asp.Net Core applications. Some features of Kestrel,

* Kestrel does not support multiple applications sharing same port similar to IIS where applications are differentiated by host header value.

* Kestrel is cross platform, runs in Windows, LINUX and Mac.

* Kestrel webserver supports SSL.

[How to launch different browsers from VS Code for debugging ASP.NET Core](https://dotnetthoughts.net/launching-different-browser-from-vscode/)

Razor about [link](https://docs.microsoft.com/en-us/aspnet/core/mvc/views/razor?view=aspnetcore-3.1)

[Introduction to ASP.NET Web Programming Using the Razor Syntax (C#)](https://docs.microsoft.com/en-us/aspnet/web-pages/overview/getting-started/introducing-razor-syntax-c)
