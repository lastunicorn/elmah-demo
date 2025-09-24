# Elmah Demo (with XML Files)

`Elmah` is a framework for logging errors in a ASP.NET application.

- https://elmah.github.io/
- https://github.com/elmah/Elmah

## References

- https://learn.microsoft.com/en-us/aspnet/web-forms/overview/older-versions-getting-started/deploying-web-site-projects/logging-error-details-with-elmah-cs

## 1) Install NuGet Packages

```powershell
Install-Package Elmah
Install-Package Elmah.Contrib.WebApi
```

## 2) Setup Elmah

When the `Elmah` package is added, the `web.config` file is updated with the necessary configurations.

By default Elmah uses an in-memory storage. To store the error information in xml files add this in `web.config`:

```xml
<elmah>
	...
	<errorLog type="Elmah.XmlFileErrorLog, Elmah" logPath="~/error-logs" />
</elmah>
```

Add the Elmah web filter:

```c#
public static class WebApiConfig
{
    public static void Register(HttpConfiguration config)
    {
        ...

        config.Filters.Add(new ElmahHandleErrorApiAttribute());
    }
}
```

## 3) Throw an Exception

Just throw an exception from any endpoint of the application.

```csharp
public class ValuesController : ApiController
{
    // GET api/values
    public IEnumerable<string> Get()
    {
        throw new System.Exception("Test exception from ValuesController.Get");
    }
}
```

Call that endpoint.

## 4) Open the Web Dashboard

To access Elmah Dashboard, add `/elmah.axd` to the URL of your web application.

Example:

- `https://localhost:7055/elmah.axd`

The exception should be displayed in the Dashboard.

---

# Donations

If you like my work and want to support me, you can buy me a coffee:

[![ko-fi](https://www.ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/Y8Y62EZ8H)
