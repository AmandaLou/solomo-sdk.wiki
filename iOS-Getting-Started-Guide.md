# Getting Started

Add the framework to your project...

Weird SOLOMO App setup...

## Add ExchangeClient

To start using the ExchangeClient. Setup the client using your SOLOMO Client ids and ApplicationId. Must do this before you call it anywhere. It is recommended to do this in the AppDelegate startup.
```
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    [ExchangeClient setupWithClientId:@"your-solomo-client-id" andClientSecret:@"your-solomo-client-secret" andApplicationId:@"your-solomo-applicationId"];
        
    //set your error level
    [ExchangeClient setLogLevel:SLM_LOGLEVEL_ERROR];

...your app code
```