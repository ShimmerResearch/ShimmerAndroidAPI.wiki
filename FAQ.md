### 1. Google Firebase compatibility issue - Gradle duplicate classes
To resolve this, exclude the GRPC packages from the ShimmerBluetoothManager and ShimmerDriver imports in the build.gradle file by adding the statement below.

`exclude group: 'com.google.api.grpc'`