SOLOMO SDK

# Introduction


## BLEClient
 * [[Ranging Beacons & Callbacks|Home#methods]]
 * Settings (scanning frequency, etc) **would rather have it in SdkContext**
  * helps Android Battery life
  * frequency/kind of updated sent to Geo  


## ExchangeClient
 * [[Application|Home#application]]
 * [[Locations|Home#locations]]
 * [[Beacons|Home#beacons]]
 * [[Business(es)|Home#businesses]]
 * [[Content|Home#content]]
 * [[Content Consumption|Home#content-consumption]]
 * [[Check In|Home#check-in]]
 * [[Auth0|Home#auth0]]
 * [[Map|Home#micello-maps]]

## IdentityClient
 * [[Methods|Home#identityMethods]]
 * [[Else|Home#locations]]


## Background requests
 * Rogue Scanning
 * Health Scanning

## Shared
 * Logging
 * Version Plan

# Open Questions
* Where does getting app info belong?
* Getting beacons?
* posting beacon updates (can users do that at all, or just a setting in beacon client)
* Should we expose individual beacon ranging instead of just new regions? - no
* How will we handle too many beacons? - problem for later
* How are we using Geo-fencing (not in current backlog) ? - Android only
* How many overloaded methods to we want? Still use the searchCriteria one? 
* In Android we currently don't have any exit events, do we need them (not in current backlog)? - yes

#SDK Context
Used for initializing Ble and Exchange clients
* Guid appId
* String servicesClientId
* String servicesClientSecret
* String auth0_clientId
* String auth0_tenant
* _String micello_apiKey?_ removed
* _Boolean debug?_ -for loggin
**How about serverEnvironment, performRogueScanning and performHealthScanning?** 


#Ble Client
Used to control ble scanning

## Methods
* bind
* _listenForClosestRegion - remove and do this in startRanging?_
 * `IEnumerable<BeaconRegions>` beaconRegions
* startRanging
 * `IEnumerable<BeaconRegion>` beaconRegions
* stopRanging

**currently in Android: listenForLocations / stopListeningForLocations and listenForClosestRegion / stopListeningForClosestRegion**

**Should we expose individual beacon ranging instead of just new regions?**

## Callbacks 
* didStartRanging _remove?_
* didStopRanging _remove?_
* didEnterLocation 
 * SLMLocation location
* didEnterNewClosestRegion 
 * SLMBLERegion region
* didEnterRegion _probably remove?_
 * SLMBLERegion region
* didExitRegion _may be difficult in Android_
 *SLMBLERegion region

# Exchange Client
Used to access the SOLOMO Web Api

## Application
* GetApplication
 * Guid ApplicationId

## Locations
* GetLocation
 * Guid locationId
* getLocations
 * Guid applicationId
* getLocations
 * double latitude 
 * double longitude 
 * double searchRadius  
* getLocations
 * double latitude 
 * double longitude 
 * double searchRadius
 * int startIndex 
 * int max

## Beacons
* GetBeacons
 * Guid locationId

##Content
* getContent
 * double latitude 
 * double longitude 
 * double searchRadius 
 * int startIndex 
 * int max   
* getContent
 * `IEnumerable<string>` tags 
 * double latitude 
 * double longitude 
 * double searchRadius 
 * int startIndex 
 * int max  
* getContent
 * `IEnumerable<string>` tags 
* getContent
 * `IEnumerable<string>` tags
 * int max
    
* getContent
 * `IEnumerable<string>` tags
 * int startIndex 
 * int max
* getContent
 * String tag
* getContent
 * String tag 
 * int max
* getContent
 * String tag
 * int startIndex 
 * int max
* getContent
 * UUID locationId

##Businesses
* getBusiness
 * Guid businessId
* getBusiness
 * `IEnumerable<string>` locationTags
* getBusiness
 * double latitude 
 * double longitude 
 * double searchRadius  
* getBusiness
 * double latitude 
 * double longitude
 * double searchRadius 
 * int startIndex
 * int max
    
## Content Consumption
* contentDelivered
 * Content content 
 * Guid locationId
* contentViewed/
 * Content content 
 * Guid locationId

##Check In
* checkIn
 * Guid locationId
 * Guid applicationId
 * String deviceId
 * String userId


#Identity Client
Used to control register user, claim devices, manage permissions

## Methods
* Register User 
 * Called when the app is first installed, anonymous, doesn't pass profile information 
 * overload with `(NSString* externalProfileType, NSString* externalProfileId)`
 * returns `NSUUID *UserId`
* Update User
 * Call if anonymous user decides to log in
 * `(NSUUID* solomoUserId NSString* externalProfileType, NSString* externalProfileId)`
* Claim Device
 * Called to register a device to a user
 * use internal solomoUserId and deviceId so sdk clients can't register devices to whoever they want
* ClaimedDevice Ping
 * done internally in the sdk?
 * call daily to update identity that owner still owns device
* Permission Org
 * Call to permission solomoUserId to organization 
 * popup only shown once, call permission for org that owns app and any orgs that own app locations
* Revoke Permissioned Org 
 * Call to revoke org permissions
   
## Auth0 **?better name?** - Not in API, just example in sample app
* Authorize (opens widget, closes with auth0 id)
* getProfile 
 * String auth0UserId
*logout
**What about getProfileByToken?** 

## Micello Maps - Not in API, just example in sample app
Can we not?
or simplest form - if you want more customization you can't use it
* openView - creates a webview you can imbed
 * SLMLocation location
* addItem
 * id
 * image
 * x 
 * y
 * annotation text
* removeItem
 * String itemId (this was returned from addItem)