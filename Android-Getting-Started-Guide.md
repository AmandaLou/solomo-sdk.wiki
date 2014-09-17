## Overview

This document describes how to setup, configure and use the Android SOLOMO Exchange SDK. 
For more details please see the sample application that comes with the SDK. 

## Setup

The preferred way of using the SDK is integrating it as an Android Library into an Android Studio project that uses Gradle. We also provide instructions and JAR files if you are still using Eclipse.   

### Using Android Studio / Gradle

Add the solomo-exchange-sdk-1.0.aar and android-ibeacon-library-1.0.aar files (Android Library Projects) to your Android project.

Add these dependencies to you Android project:  
* org.springframework.android:spring-android-rest-template:1.0.1.RELEASE   
* org.codehaus.jackson:jackson-mapper-asl:1.9.13   
* org.codehaus.jackson:jackson-core-asl:1.9.13   
* joda-time:joda-time:2.3

### Using Eclipse

Add the solomo-exchange-sdk-1.0.jar and android-ibeacon-library-1.0.jar files to your Eclipse Android project (just add them into the lib folder).  

Additional, add these depended JARs to you lib folder:   
* jackson-core-asl-1.9.2.jar 
* jackson-jaxrs-1.9.2.jar 
* jackson-mapper-asl-1.9.2.jar 
* jackson-xc-1.9.2.jar 
* joda-time-2.2.jar 
* spring-android-core-1.0.1.RELEASE.jar 
* spring-android-rest-template-1.0.1.RELEASE.jar

You will also need to add these additional entries to your application’s AndroidManifest.xml file:

## Configure SdkContext

## Use ExchangeClient

## Use BleClient  