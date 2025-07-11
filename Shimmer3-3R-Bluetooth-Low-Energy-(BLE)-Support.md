We have begun BLE support for our devices. 

# Prerequisites 
A Shimmer3 with a RN4678 radio and the appropriate [firmware](https://github.com/ShimmerResearch/shimmer3/releases). 
A Shimmer3R

# Getting Started
A good starting point would be the [ShimmerServiceExample/ShimmerCapture](https://github.com/ShimmerEngineering/ShimmerAndroidAPI/tree/master/ShimmerAndroidInstrumentDriver/shimmerServiceExample), please note to use the following below in the MainActivity
```
 public static APP_RELEASE_TYPE appReleaseType = APP_RELEASE_TYPE.INTERNAL;
```
also note that when using BLE in your own application you will require calling
```
BleManager.getInstance().init(getApplication());
```

# Known Issues
