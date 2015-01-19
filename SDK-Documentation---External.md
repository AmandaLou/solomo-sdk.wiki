# Change log

### Release 1.1 (01/26/2015)
Added support for custom BLE Proximity ranges.  
Added heartbeat.  
Added global region exit. 

### Release 1.0 (10/30/2014)
Initial release. 

# Introduction 

The SOLOMO Exchange SDK can be used to create applications that use SOLOMO Exchange and BLE engagement.  

It is currently available for iOS and Android.  

As the SDK consumer, you mainly interact with two classes:
* the Exchange Client and
* the Ble Client

#  Exchange Client
Use the Exchange Client to communicate with SOLOMO Exchange. 
It provides methods to retrieve 
* application data
* BLE regions 
* BLE beacons 
* locations 
* content
* businesses 

as defined in Exchange. 

You would also use it to 
* initiate a device check-in and
* post content analytics (content delivered / viewed) 

to Exchange. 

# BLE Client

Use the BlE Client to start and stop BLE scanning and to retrieve scanning results.  
You have the option to receive notifications for the following three events: 

**on location entered**  
You will get notified when the device enters a new location as defined in Exchange. In this case, you might want to welcome the user to the location and/or ask the user to check into the location. 

**on new closest region**  
You will get notified when the device enters a new region that is closer than the currently closest region. In this case, you might want to show new / different content to the user.  

**on ranged beacons**  
You will get notified after each scan cycle if beacons were discovered during that cycle. It provides the list of the discovered beacons ordered by distance to the device. 

# BLE Scanning
On iOS, BLE scanning is controlled by the operating system. The SDK works with the operating system and provides convenient methods to receive and optimize scan results. 

On Android, BLE scanning is more configurable. The SDK default setting are as follows:  

_In foreground_   
scan period: 1100 milliseconds  
pause between scanning: 0 milliseconds

_In background_  
scan period: 2000 milliseconds  
pause between scanning: 1 minute

The SDK can be switched between foreground and background modes. 

Every 3 seconds the collected scan data is being evaluated and events might be raised (see above).  

All of these settings are configurable.    

# BLE analytics 

The SDK can be configured to send BLE analytics data to SOLOMO Exchange so that it shows up in the Exchange analytics dashboards and on the real-time maps.  

This can be enabled / disabled.  

# Limitations 

On iOS, background BLE scanning is controlled by the operating system and it might take up to 15 minutes for a location or region entry to be detected.  

# Getting Started 
See the getting started guides for both Android and iOS for more detailed information. 