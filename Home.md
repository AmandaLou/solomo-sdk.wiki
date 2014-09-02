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
 * Where does getting app info belong?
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
Type | Name | Description
--- | --- | ---
Guid | Id | 
Guid | OrganizationId | 
string | Name | 
string | BannerUrl | 
string | LogoUrl | 
double | Longitude | 
double | Latitude | 
string | ImageUrl | 
string | ImageName | 
int | MicelloCommunityId |
int | MicelloLevelId | 
Point2D | MicelloScale | 
Point2D | MicelloOffset | 
int | MicelloRotation |   
double | Height |    
double | Width |       
string |Description |      
`IEnumerable<string>` | Address |      
string | WebSite |     
string | Phone |     
string | Fax |
string | TimeZone |
`IEnumerable<string>` | Tags |       
double | Distance |

Get Locations

## Beacons
Get Beacons

##Content
Type | Name | Description
--- | --- | ---
string | Name | 
Guid | ContentId |
Guid | CampaignId | 
bool | Enabled |
string | ContentDescription |
string | RedeemedDescription |
string | Age |
string | Gender |
string | PushNotificationText |
IEnumerable<string> | Tags |
DateTime | StartDate |
DateTime | EndDate |
string | ContentImage |
string | RedeemImage |
string | RedeemUrl |

##Businesses
Type | Name | Description
--- | --- | ---
string | Name | The name of the business.
Guid | BusinessId | The business ID.
Guid | OrganizationId | The ID of the organization that is authorized to administrate this business record.
string | ThumbnailImageUrl |The URL of a small image that represents the business. Used by applications in lists  of businesses.
`IEnumerable<string>` | Tags |Tags associated with the business.
`IEnumerable<LocationRef>` | LocationRefs |The locations in the collection.
double | Distance | 


