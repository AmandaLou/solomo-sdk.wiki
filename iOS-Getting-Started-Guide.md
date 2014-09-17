# Getting Started

Add the framework to your project...

Weird SOLOMO App setup...

## Using ExchangeClient

To start using the ExchangeClient. Setup the client using your SOLOMO Client ids and ApplicationId. Must do this before you call it anywhere. It is recommended to do this in the AppDelegate startup.
```
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    [ExchangeClient setupWithClientId:@"your-solomo-client-id" andClientSecret:@"your-solomo-client-secret" andApplicationId:@"your-solomo-applicationId"];
        
    //set your error level
    [ExchangeClient setLogLevel:SLM_LOGLEVEL_ERROR];

...your app code
```

You can then use the ExchangeClient to access SOLOMO Exchange Services. For example, getting the BeaconRegions for your app to listen to.
```
[[ExchangeClient sharedClient] getBleBeaconRegionsForApp:^(NSArray *bleRegions, NSError *error) {
   //check for error and use bleRegions
   if(error == nil){
        _myRegions = bleRegions;
    }else{
        //handle error
    }
            
        }];
```