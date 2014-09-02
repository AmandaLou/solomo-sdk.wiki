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

#  Open Questions
 * Where does gettting app info belong?
 * Getting beacons?


#  More 

# Exchange Client
Used to access the SOLOMO Web Api

## Application
Type | Name | Description
--- | --- | ---
string | ApplicationName |  
Guid | ApplicationId | 
Guid | OrganizationId |  
`IEnumerable<Guid>` | Campaigns |
`IEnumerable<string>` | Tags |

## Locations
Get Locations

## Beacons
Get Beacons

##Content




`var a = b;`
