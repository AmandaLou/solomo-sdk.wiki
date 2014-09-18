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

You would also use it to post 
* device check-in information and
* content analytics (content delivered / viewed) 

to Exchange. 

# BLE Client

Use the Ble Client to start and stop BLE scanning and to provide a callback in order to retrieve scanning results.  
You you have the option to receive notifications for the following three events: 

**on location entered**  
You will get notified when the device enters a new location as defined in Exchange. In this case you might want to welcome the user to the location or ask the user to check into the location. 

**on new closest region**  
You will get notified when the device enters a new region that is closer than the currently closest region. In this case you might want to show new / different content to the user.  

**on ranged beacons**  
You will get notified after each scan cycle if beacons were discovered during that cycle. It provides the list of the discovered beacons ordered by distance to the device. 

# BLE Scanning


# Limitations 


# Getting Started 
See the getting started guides for both Android and iOS for more detailed information. 