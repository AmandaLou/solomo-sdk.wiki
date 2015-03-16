# Change log
### Release 1.2 (03/10/2015)
Added: SLMIdentityClient class for use with SOLOMO Identity 
Added: SOLOMO Identity support for claiming devices, authentication, and user permission

### Release 1.0 (09/19/2014)
Initial release. 

# Getting Started

* The Exchange Sdk depends upon Signlar. Install this dependency into your project: [SignalR-ObjC - feature-2.0.0.beta1](https://github.com/DyKnow/SignalR-ObjC/tree/feature-2.0.0.beta1)
* Add our framework to your project by downloading the .framework files.
* Get your SOLOMO IDs:
 * SOLOMO Application ID
 * SOLOMO Client ID
 * SOLOMO Client Secret

##Project Settings

In your .plist file you need to add: 

Required background modes:
- App shares data using CoreBluetooth  
- App registers for location updates.  

In iOS 8 and above you need:  
NSLocationAlwaysUsageDescription   
NSLocationWhenInUseUsageDescription   

## Using SLMIdentityClient
To initialize your app with SOLOMO Identity, you need to initialize the SLMIdentityClient. It is recommended to do this in the AppDelegate startup.
```
//Initialize identity Sdk
    [SLMIdentityClient setupWithClientId:clientId andClientSecret:clientSecret andApplicationId:appId];
```

## Using ExchangeClient

To start using the ExchangeClient, setup the client using your SOLOMO Client Ids and ApplicationId. You must do this before you call it anywhere. It is recommended to do this in the AppDelegate startup.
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

### Receiving Asynchronous Updates

Make sure the client has given permission to your location to receive data. If this is not done, you will not receive content or location updates via the ExchangeClientDelegate methods. If you are using iBeacons, this will be called automatically when the device is in proximity of one. If you are using a different location system, you need to manually request permission.
```
    [[ExchangeClient sharedClient] askForPermissionWithLocationId:[[NSUUID alloc]initWithUUIDString:@"your-locationId" ] withUserId:@"optional-user-id" withCompletion:^(BOOL allowed, int state, NSError *error) {
        //state 0, means still trying to validate deviceId, will be called again until state is 1
    }];
```

#### Implementing ExchangeClientDelegate

Add the delegate to the class you want to receive data.

```@interface MyViewController : UIViewController<ExchangeClientDelegate>```

Add the class to the global ExchangeClient and subscribe for the updates you want to receive.

```
    [[ExchangeClient sharedClient]  addDelegate:self];
    [[ExchangeClient sharedClient] subscribeForLocationUpdates];
    [[ExchangeClient sharedClient]  subscribeForContent];
```

Implement the delegate methods.

```
-(void)didRecieveLocationUpdate:(SLMLocationUpdate *)locationUpdate{
    //Consume the location update
    NSLog(@"My updated location is: (%f,%f)",locationUpdate.x,locationUpdate.y);
}

-(void)didRecieveContent:(NSArray *)content{
    //Consume the content
    SLMContent *firstContentItem = content[0];
    NSLog(@"I've got new content! %@",firstContentItem.name);
}
```
###Content Consumption

To record metrics on content delivered to your app and content consumed on your app, call the following methods with your content item.

```
//after content is delivered
    [[ExchangeClient sharedClient]contentDeliveredWithContent:contentItem withLocationId: myCurrentLocationId withCompletion:^(NSError *error) {
       NSLog(@"Marked impression for delivered content!");
    }];

//after content is interacted with
[[ExchangeClient sharedClient]contentViewedWithContent:_currentContentItem withLocationId:myCurrentLocationId withCompletion:^(NSError *error) {
            NSLog(@"Content click recorded!");
        }];

```
## Using SLMBLEClient
To start using the SLMBLEClient, setup the client using your SOLOMO Client ids and ApplicationId. Must do this before you call it anywhere. It is recommended to do this in the AppDelegate startup.
```
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    [SLMBLEClient setupWithClientId:@"your-solomo-client-id" andClientSecret:@"your-solomo-client-secret" andApplicationId:@"your-solomo-applicationId"];
        
    //set your error level
    [SLMBLEClient setLogLevel:SLM_LOGLEVEL_ERROR];

...your app code
```
In iOS 8 and above you need to request access to run ble in the background. Call the following after the setup of your SLMBLEClient.
```
[[SLMBLEClient sharedClient] locationManagerRequestAlwaysAuthorization];
[[SLMBLEClient sharedClient] locationManagerRequestWhenInUseAuthorization];
```
You can then add delegates to listen to the callbacks.

```[SLMBLEClient sharedClient] addDelegate: self];```

###Implementing the SLMBLEClientDelegate

Add the delegate to the class you want to receive data.

```@interface MyViewController : UIViewController<SLMBLEClientDelegate>```

Add the class to the global SLMBLEClient and start scanning for BleBeacons.

```
    [[SLMBLEClient sharedClient] addDelegate:self];
    //start scanning
    [_bleClient startRangingWithBLERegions:bleRegions];
```

Implement the delegate methods.

```
- (void) didExitRegion :(SLMBLERegion*) region
{
    NSLog(@"Exited region: %@",region.displayName);
}

- (void) didEnterLocation :(NSUUID*) locationId
{
    if([[UIApplication sharedApplication] applicationState] != UIApplicationStateActive){
        //trigger notification
        UILocalNotification *notification = [[UILocalNotification alloc]init];
        notification.repeatInterval = NSDayCalendarUnit;
        [notification setAlertBody:[[NSString alloc]initWithFormat: @"Entered location: %@",locationId.UUIDString]];
        [notification setFireDate:[NSDate dateWithTimeIntervalSinceNow:1]];
        [notification setTimeZone:[NSTimeZone  defaultTimeZone]];
        notification.soundName = UILocalNotificationDefaultSoundName;

        [[UIApplication sharedApplication] scheduleLocalNotification:notification];
        
    }else{
    UIAlertView *alert = [[UIAlertView alloc] initWithTitle:@"entered location" message:locationId.UUIDString delegate:nil cancelButtonTitle:@"OK" otherButtonTitles: nil];
    
    [alert show];
    }
}

- (void) didEnterNewClosestRegion :(SLMBLERegion*) region
{
     NSLog(@"Entered new closest region: %@",region.displayName);
}
- (void) didRangeBeacons:(NSArray *)beacons
{
    NSLog(@"ranged beacons: %lu",(unsigned long)beacons.count);  
}
```

### Running in the background
We are still under testing and this is continuing to evolve with each iOS update. The following is what we are finding now:

Callbacks are triggered when leaving or entering a beacon region. We are not receiving incremental ble updates when the app is in the background. If the client has moved enough to trigger this callback, our app is given background time to react(This time slice is not given immediately. We have seen it take up to 15 minutes to take effect.). We will then call the appropriate callbacks on SLMBLEClientDelegate. You are not given much time in the background, so it is recommended you check the application state and do a minimal amount of work in this case. 