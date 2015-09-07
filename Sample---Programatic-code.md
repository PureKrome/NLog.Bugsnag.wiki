You can also change/set the logging information via code / programatically.

Here's a sample (taken from the unit tests):

```
var loggingConfiguration = new LoggingConfiguration();
var target = new BugsnagTarget
{
    ApiKey = "d5dacfd18de492962408fef739c6f36c",
    ReleaseStage = "release",
    Endpoint = TestServer.EndpointUri,
    FormattedMessageTab = formattedMessageTab
};

loggingConfiguration.LoggingRules.Add(new LoggingRule("*", logLevel, target));
loggingConfiguration.AddTarget("BugSnag", target);
LogManager.Configuration = loggingConfiguration;
```