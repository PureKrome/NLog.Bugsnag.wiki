# Sample NLog.config file

NOTE: This kewl example includes _two_ logging targets! Whoa! :sparkles: 
- **Sentinal** : a windows GUI log viewer. Project site: [Sentinal @ Codeplex](https://sentinel.codeplex.com/)
- **Bugsnag** : the main target for this repo.

```
<?xml version="1.0" encoding="utf-8" ?>
<nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      autoReload="true"
      throwExceptions="true">

    <extensions>
        <add assembly="nlog.bugsnag"/>
    </extensions>
    
    <!-- NLog example: https://github.com/nlog/nlog/wiki/Examples -->
    <targets async="true">
        <target xsi:type="NLogViewer"
                name="sentinal"
                address="udp://127.0.0.1:9999" />

        <target xsi:type="Bugsnag"
                name="bugsnag"
                apikey="d5dacfd18de492962408fef739c6f36c"
                ReleaseStage="localhost"/>
    </targets>
    
    <rules>
        <logger name="*" minlevel="Trace" writeTo="sentinal"/>
        <logger name="*" minlevel="Info" writeTo="bugsnag"/>
    </rules>

</nlog>
```
