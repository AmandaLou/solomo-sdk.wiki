SOLOMO SDK

# Introduction

blah


## BLE Client
 * Ranging Beacons
 * Settings (scanning frequency, etc)
  * helps Android Battery life
  * frequency/kind of updated sent to Geo

## ExchangeClient
 * [[Application|Home#application]]
 * [[Locations|Home#locations]]
 * [[Beacons|Home#beacons]]
 * [[Business(es)|Home#businesses]]
 * [[Content|Home#content]]

 * Check In
 * Content Impression
 * Content Click Through

 * Map things
 * Auth0 things

## Android Specific
 * Rogue Scanning
 * Health Scanning

## Shared
 * Logging
 * Version Plan

# Open Questions
 * Where does getting app info belong?
 * Getting beacons?


# More 

# Exchange Client
Used to access the SOLOMO Web Api

## Application
* GetApplication
 * Guid ApplicationId

## Locations
* GetLocation
 * Guid LocationId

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
Get Beacons

##Content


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
    


