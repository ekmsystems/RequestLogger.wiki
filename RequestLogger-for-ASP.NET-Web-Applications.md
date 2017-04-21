# RequestLogger.Web [![NuGet](https://img.shields.io/nuget/v/RequestLogger.Web.svg)](https://www.nuget.org/packages/RequestLogger.Web/)

RequestLogger that can be added as a HttpModule.

RequestLogger.Web is available via [NuGet](https://www.nuget.org/packages/RequestLogger.Web/):

```powershell
Install-Package RequestLogger.Web
```

## Quick Start

Here is a quick example of how to hook this library into your ASP.NET Web Application.

You will need to add this code to your **Global.asax.cs**

```cs
using System;
using System.Web;
using RequestLogger.Loggers;
using RequestLogger.Web;

namespace MyWebApp
{
    public class Global : HttpApplication
    {
        private static readonly RequestLoggerModule RequestLoggerModule = CreateRequestLoggerModule();

        public override void Init()
        {
            base.Init();

            RequestLoggerModule.Init(this);
        }

        private static RequestLoggerModule CreateRequestLoggerModule()
        {
            var logger = new ConsoleLogger(new ConsoleLoggerConfiguration());

            return new RequestLoggerModule(logger);
        }
    }
}
```