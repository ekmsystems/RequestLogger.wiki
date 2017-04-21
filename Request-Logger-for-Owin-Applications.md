# RequestLogger.Owin [![NuGet](https://img.shields.io/nuget/v/RequestLogger.Owin.svg)](https://www.nuget.org/packages/RequestLogger.Owin/)

RequestLogger that can be added as an Owin middleware

RequestLogger.Owin is available via [NuGet](https://www.nuget.org/packages/RequestLogger.Owin/):

```powershell
Install-Package RequestLogger.Owin
```

## Quick Start

Here is a quick example of how to hook this library into your Owin Application.

Create a file in the **App_Start** folder called **Startup.Logging.cs**:

```cs
using Owin;
using RequestLogger.Loggers;
using RequestLogger.Owin;

namespace MyWebApp
{
    public partial class Startup
    {
        private static void ConfigureLogging(IAppBuilder app)
        {
            var logger = new new ConsoleLogger(new ConsoleLoggerConfiguration());

            app.UseRequestLoggerMiddleware(logger);
        }
    }
}
```

And call our new method in **Startup.cs**:

```cs
using Microsoft.Owin;
using Owin;

[assembly: OwinStartup(typeof(MyWebApp.Startup))]

namespace MyWebApp
{
    public partial class Startup
    {
        public void Configuration(IAppBuilder app)
        {
            ConfigureLogging(app);
        }
    }
}
```