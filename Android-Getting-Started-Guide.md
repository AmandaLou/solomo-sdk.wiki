## Overview

This document describes how to setup, configure and use the Android SOLOMO Exchange SDK. 
For more details please see the sample application that comes with the SDK. 

## Change log

### Release 1.2 (03/10/2015)
Added: ExchangeSdk class for central sdk initialization
Added: SOLOMO Identity support for claiming devices, authentication, and user permission

### Release 1.1 (01/28/2015)
Added support for custom BLE Proximity ranges.  
Added heartbeat.  
Added global region exit. 

### Release 1.0 (10/30/2014)
Initial release. 

## Setup

The preferred way of using the SDK is integrating it as an Android Library into an Android Studio project that uses Gradle.   

Add the solomo-exchange-sdk-1.1.aar and android-ibeacon-library-1.1.aar files (Android Library Projects) to your Android project.

Add these dependencies to you Android project:  
* org.springframework.android:spring-android-rest-template:1.0.1.RELEASE   
* org.codehaus.jackson:jackson-mapper-asl:1.9.13   
* org.codehaus.jackson:jackson-core-asl:1.9.13   
* joda-time:joda-time:2.3

Get your SOLOMO IDs:
 * SOLOMO Application ID
 * SOLOMO Client ID
 * SOLOMO Client Secret

## SdkContext

Create an instance of the SDKContext class. It is needed to communicate with the SDK. The class contains configuration items such as the application ID, API keys etc. You set the values based on your configuration.
As the very minimum you will need the application ID and the API keys. Please contact SOLOMO to obtain that information.  

Here is an example:
```
SampleApplication.sdkContext = new SdkContext();
sdkContext.setxClientId("117d5axx");
sdkContext.setxClientSecret("d635670b3f57017f68969620d8060000");
sdkContext.setAppId(UUID.fromString("878ddce4-b688-48e1-83eb-0af682bc2569")); 
sdkContext.setSendClosestRegionProximityUpdate(true);
sdkContext.setSendRangedBeaconsProximityUpdates(false);
```

##ExchangeSdk
Initialize the sdk with your sdkContext. This sets the various clients to use your app-specific values. This should be done in Application onCreate().
```
 ExchangeSdk.Initialize(sdkContext, getApplicationContext());
```

## ExchangeClient

Use the ExchangeClient class to communicate with SOLOMO Exchange. In most cases, you will ask for data such as locations, content, application information etc.  
Each method has a synchronous and an asynchronous implementation. For the latter, you provide a callback of type ExchangeClientResultCallback. The callback will be invoked as soon as data has been returned from Exchange. 

### Create ExchangeClient

First, retrieve the instance by passing in the application context: 

```
IExchangeClient exchangeClient = ExchangeClient.getInstance(getApplicationContext());
``` 
  
### Use ExchangeClient to retrieve data synchronously 

See below an example on how to use the ExchangeClient to retrieve data - in this case, the locations that are associated with the app - using a synchronous call: 

```
Collection<Location> locations = exchangeClient.getLocationsForApplication();
```

or an example on how to retrieve all BLE regions: 

```
Collection<BleRegion> bleRegions = exchangeClient.getBeaconRegionsForApplication(); 
```
 
Remember that these calls needs to be executed in the background (e.g. in an AsyncTask) since they do call the Exchange back end. 

### Use ExchangeClient to retrieve data asynchronously through a callback  

To retrieve the app's associated locations via a callback you could do something like this:

```
exchangeClient.getLocationsForApplication(new ExchangeClientResultCallback<Collection<Location>>() {
	@Override
	public void handleResponse(ExchangeClientResponse<Collection<Location>> response) {
		if (response.getResult() != null) {
			Collection<Location> locations = response.getResult();
			// Do something with the locations you received 
		}
	}
  }
);
```

You would use the ExchangeClient in similar fashion to retrieve
* Content 
* Businesses 
* Application data 
* BleBeacons 

See the SDK documentation including the JavaDoc for a complete list of data that can be retrieved using the ExchangeClient. It also lists the parameters that need to be specified when calling the different methods.  
You also use the ExchangeClient to check-in a device to a location and to indicate when content items have been delivered or viewed. 

### Use ExchangeClient to register for content pushes

Content can be pushed to your application through the SDK automatically. This could happen when the device enters a BLE or WiFi defined region and there is content setup for that region in Exchange. 
To use this feature, you simply register a callback with the ExchangeClient which will be called every time content is delivered. The callback will receive a list of content items. 
The method call on the ExchangeClient is called registerForContentDelivery: 
```
exchangeClient.registerForContentDelivery(this);
```
The callback needs to implement the ContentDeliveryEventHandler interface and meaning the onContentDelivered method: 
```
public interface ContentDeliveryEventHandler {
    void onContentDelivered(List<Content> contentList);
}
```
For example like this 
```
@Override
public void onContentDelivered(final List<Content> contentList) {
   if (contentList != null && contentList.size() > 0) {
     // Do something with the content
   }
}
```

### Use ExchangeClient to register for location update pushes

Location updates can be pushed to your application from Exchange through the SDK. You might want to use that to display your current location on a map. 
To use this feature, you simply register a callback with the ExchangeClient which will be called every time a new location update is available.  
The method call on the ExchangeClient is called registerForLocationUpdates: 
```
exchangeClient.registerForLocationUpdates(this);
```
The callback needs to implement the LocationUpdateEventHandler interface and meaning the onLocationUpdate method: 
```
public interface ContentDeliveryEventHandler {
    void onLocationUpdate(LocationUpdate locationUpdate);
}
```
For example like this 
```
@Override
public void onLocationUpdate(final LocationUpdate locationUpdate) {
    if (locationUpdate != null) {
     // Do something with the location update
   }
}
```    

### Use ExchangeClient to ask a user to check-in to a location 

If BLE scanning is enabled, the SDK will automatically prompt the user to check into a new location that is being detected in the SDK. If the user allows, BLE events, content and location update delivery will be enabled.  
If you would like to initiate that check-in prompt, you can call the method askToCheckIn on the ExchangeClient providing the ID for the location to check in. For example:
```
exchangeClient.askToCheckIn(getApplicationContext(), locationUUID, "");
```       

### Use ExchangeClient to record content consumption metrics 

To record metrics on content delivered to your app and content consumed in your app, call the following methods with your content item.

```
//after content is delivered
WhitelabelApplication.getExchangeClient().contentDelivered(newOffer, currentLocationId, new ExchangeClientResultCallback() {
   @Override
   public void handleResponse(ExchangeClientResponse response) {
        //Don't need to do anything with it at this point
   }
});

//after content is interacted with
WhitelabelApplication.getExchangeClient().contentViewed(offer, currentLocationId, new ExchangeClientResultCallback() {
    @Override
    public void handleResponse(ExchangeClientResponse response) {
        //Do something if needed
    }
});
```    
  


## BleClient  

Use the BleClient class to start and stop BLE scanning and to provide a callback in order to retrieve scanning results. 

### Create BleClient

Here is how to create an instance of the BleClient class: 

```
ContextWrapper context = new ContextWrapperBase(this);
BleClient mBleClient = new BleClient(context, sdkContext);
``` 

First create a ContextWrapper object by passing in the current context (android.content.Context), then pass that object to the constructor of the BleClient class along with the SdkContext. 

### Start and stop BLE scanning 

Once you have a BleClient instance created, simply start BLE scanning by calling the listenForBleEvents method on it. You will need to pass in the BLE regions (which contain BLE beacons) that you want to scan for and a callback object ("this" in the sample below - more about that in the next section). The list of BLE regions can be retrieved for the whole app as shown in the ExchangeClient section above or for a specific location (also using the ExchangeClient). Here is an example on how to start BLE scanning: 

```
mBleClient.listenForBleEvents(bleRegions, this); 
```  

To stop the scanning and listening for scan results, call the stopListeningForBleEvents method:  

```
mBleClient.stopListeningForBleEvents();
```

### Retrieve scanning results 

When calling listenForBleEvents, a callback needs to be provided. The callback needs to implement the BleEventHandler interface which has the following three methods:

```
void onLocationEntered(UUID locationId)

void onNewClosestRegion(BleNewClosestRegionEvent newClosestRegionEvent)

void onRangedBeacons(List<BleBeacon> rangedBeacons)
```

onLocationEntered provides the location ID of the location that was newly entered. This is triggered only once per location.

onNewClosestRegion provides a BleNewClosestRegionEvent which contains the region and beacon of the newly closest region. This is only triggered if a new closest region was entered and the proximity requirement (Immediate | Near | Far | Custom) for the beacon was met. If a beacon is setup with a "Custom" proximity, the accuracy setting needs to match meaning that the device needs to be at least as close to the beacon as specified in the accuracy setting of the beacon during setup.  

onRangedBeacons provides a list of beacons that were detected during the last ranging period. The list is ordered by accuracy. This is triggered after each scanning period has been completed.  

Generally, an activity, a service or a subclass of the application class would implement these methods. For example 

```
public class ScanningActivity extends Activity implements BleEventHandler
...
@Override
public void onLocationEntered(final UUID locationId) {
	// Do something like welcoming the user to the location 
}

@Override
public void onNewClosestRegion(final BleNewClosestRegionEvent newClosestRegionEvent) {
	// Get the region and/or beacon 
	Region region = newClosestRegionEvent.getRegion();
	BleBeacon beacon = newClosestRegionEvent.getBeacon();

	// Do something with them. For example, get the tags and check for content
	List<String> tags = newClosestRegionEvent.getRegion().getTags();
}

@Override
public void onRangedBeacons(final List<BleBeacon> rangedBeacons) {
	// Do something with the list of beacons 
}
```
 
### Switch between background and foreground modes  

If you have the SDK keep scanning when the application is in the background you might want to reduce the scanning rate in order to reduce battery consumption. To do that, you can set the scanning mode to background scanning. This is being done by calling setToBackgroundMode on the BleClient. Call setToForegroundMode to put it back into foreground mode. 

```
mBleClient.setToBackgroundMode();
mBleClient.setToForegroundMode();
``` 

## Debugging issues

By default, the SDK writes very limited log entries. In order to troubleshoot issues you might consider setting parts of the SDK into debug mode. That will result in detailed log entries being written as well as showing some critical alerts (so only do this for testing / troubleshooting). Here are the three debugging flags that can be set on the SdkContext:

```
sdkContext.setDebugExchangeClient(true);
sdkContext.setDebugBleService(true);
sdkContext.setDebugBleScanning(false);
sdkContext.setDebugWebTransport(true);
```

DebugExchangeClient includes all the communication with Exchange.  
DebugBleService consists of the business layer that SOLOMO developed on top of the core BLE scanning functionality.  
DebugBleScanning is the core BLE scanning functionality.  
DebugWebTransport consists of the communication with our real time content push layer.   


These flags can also be changed dynamically by using the ExchangeClient: 

```
exchangeClient.setDebugExchangeClient(true);
exchangeClient.setDebugBleService(true);
exchangeClient.setDebugBleScanning(false);
exchangeClient.setDebugWebTransport(true);
```
  

## Sample app

The sample app that is part of the SDK and is a sample implementation of the following high level functionality:

* On startup, the app's locations and BLE beacons/regions are retrieved and scanning is started. 
* Unless the user opens the scan detail activity, scan results such as location entry and new closest regions are raised as notifications.
* Selecting a notification opens the main activity of the application.
* If  the scan detail activity is open, location entry, new closest regions and ranged beacons are handled and displayed by the activity. No notifications are shown. 
* If the app goes into the background, background scanning is activated (the user will receive notifications if events happen). 
* If app gets swiped closed or forced closed (via Application Manager), all scanning stops.
* Content and location update delivery happens automatically in the form of toasts. To check out the functionality of subscribing and unsubscribing see the web transport activity. 

  
## More information

For more information please see the JavaDoc pages that have been created for all components as well as refer to the sample app. 
 