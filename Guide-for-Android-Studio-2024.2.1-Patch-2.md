
See https://github.com/ShimmerEngineering/ShimmerAndroidAPI/wiki/Quick-Start-Guide on how to import the project, make sure file structure as follow

![image](https://github.com/user-attachments/assets/0f664f37-7ce2-47f3-8d9d-84e469a071b0)

Add gradle.properties file as shown

![image](https://github.com/user-attachments/assets/6a69ec3c-9418-4201-b9d8-ee89056d2626)

Include https://github.com/ShimmerEngineering/ShimmerAndroidAPI/wiki/Upgrading-to-AndroidX into the gradle.properties file

Open Settings -> Build, Execution, Deployment -> Build Tools -> Gradle, use Gradle JDK 11 as shown in https://github.com/ShimmerEngineering/ShimmerAndroidAPI/wiki/Android-Studio-Setup-(2023.1.1-Patch-2)

can get the latest Eclipse Temurin JDK 11 [here](https://adoptium.net/en-GB/temurin/releases/?version=11&package=jdk&os=any)
![image](https://github.com/user-attachments/assets/3229c715-cb38-4b5f-b05f-d3917b491cbc)

Run gradle sync and deploy the basic example, should you see the following error, can refer to https://github.com/ShimmerEngineering/ShimmerAndroidAPI/wiki/FAQ#2-out-of-memory-error-when-building-project

![image](https://github.com/user-attachments/assets/809233c3-5a64-4401-8c62-d8506a2b4a86)



