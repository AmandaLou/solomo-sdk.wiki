# Change log

### Release 1.0 (09/19/2014)
Initial release. 

# Getting Started

Add the framework to your project...

Weird SOLOMO App setup...

## Using ExchangeClient

To start using the ExchangeClient, setup the client using your SOLOMO Client ids and ApplicationId. Must do this before you call it anywhere. It is recommended to do this in the AppDelegate startup.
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

To use a development environment

```
[[ExchangeClient sharedClient].context setExchangeServicesURLPath:@"https://engagement-ci.solomoexchange.com"];
    [[ExchangeClient sharedClient].context setGeoServicesURLPath:@"https://geo-ci.solomoexchange.com"];
    [[ExchangeClient sharedClient].context setIngestServicesURLPath:@"https://geo-ingest-ci.solomoexchange.com"];
    [[ExchangeClient sharedClient].context setWebTransportURLPath: @"http://webtransport-ci.solomoexchange.com"];
```

### Getting Asynchronous updates

Override your deviceId to subscribe to correct events

```[[ExchangeClient sharedClient] overrideDeviceId: @"your-solomo-deviceId"];```

Make sure you are checked in to the location (The sdk will be taking care of this soon, just hard code it for now)

```
    [[ExchangeClient sharedClient] checkInToLocationWithLocationId:[[NSUUID alloc]initWithUUIDString:@"test-locationId" ] withUserId:@"" withCompletion:^(NSError *error) {
        if(error){
            NSLog(@"Oh no");
        }
    }];
```

Implement ExchangeClientDelegate and add delegate to global exchangeClient. Then subscribe for the items you need.

```
 
        [[ExchangeClient sharedClient]  addDelegate:self];
        [[ExchangeClient sharedClient] subscribeForLocationUpdates];
        [[ExchangeClient sharedClient]  subscribeForContent];

```

## Using SLMBLEClient
To start using the SLMBLEClient, setup the client using your SOLOMO Client ids and ApplicationId. Must do this before you call it anywhere. It is recommended to do this in the AppDelegate startup.
```
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    [SLMBLEClient setupWithClientId:@"7fd74017" andClientSecret:@"39b102d432d9e456dfb5bbc9db750237" andApplicationId:@"878ddce4-b688-48e1-83eb-0af682bc2569"];
        
    //set your error level
    [SLMBLEClient setLogLevel:SLM_LOGLEVEL_ERROR];

...your app code
```

You can then add delegates to listen to the callbacks.

```[SLMBLEClient sharedClient] addDelegate: self];```


###Implementing the SLMBLEClientDelegate
