# Target Schema

```
<!-- The assembly which contains the bugsnag schema information -->
<extensions>
    <add assembly="nlog.bugsnag"/>
</extensions>

<!-- NOTE: turn on async for better performance :) -->
<targets async="true">

    <!-- The actual target info -->
    <target xsi:type="Bugsnag"
            ApiKey="asasdas"
            ReleaseStage="localhost"
            MetaDataTab="Some Tab"
            EndPoint="http://localhost:8181/"/>

</targets>

<!-- When do we log things to bugsnag? -->
<rules>
    <logger name="*" minlevel="Trace" writeTo="bugsnag"/>
</rules>
```

**Required**
`ApiKey`: your bugsnag api key.

**Required**
`ReleaseStage`: the current code environment. Eg. `Production`, `Development`, `Localhost`, `Princess-Leia-Hoth-PC`

**Optional**
`MetaDataTab`: the name of the tab the error messages will be grouped under.
               Default: `Extra Information`

**Optional**
`EndPoint`: the bugsnag server. THIS IS FOR TESTING PURPOSES ONLY. Please don't use this. This is for me to be able to test this library in my test project. So why document this? Because it exists, I'm sure _someone_ will ask about it / accidentally try setting this value and seeing :shit: happen. So I'm pre-empting that and trying to help them, now. 99% of you - PLEASE IGNORE THIS.