## Steps to run API examples in Android Studio

1. Import the ShimmerAndroidAPI repository to Android Studio with the Project from Version Control as shown.

![image](https://user-images.githubusercontent.com/43565312/169743590-85020a3e-643e-4c56-b932-debdf728c78a.png)

2. Clone the repository by copying the link and paste it into Android Studio.

![image](https://user-images.githubusercontent.com/43565312/169743566-2c436d10-b6bc-479e-91b9-9ffcd50e7335.png)

![image](https://user-images.githubusercontent.com/43565312/169743539-87bf54b4-7995-4924-9fa3-77ac3016dc9e.png)

3. Once done, close Android Studio and open the folder where the repository is downloaded. Click the settings.gradle file and open with Android Studio.

![image](https://user-images.githubusercontent.com/43565312/169743749-33018081-7aeb-41ed-8761-76dc25bee204.png)

4. Switch to branch AA-269.

5. Gradle files will sync automatically, wait until all files are downloaded.

6. Run and deploy ShimmerServiceExample on your Android device. If having any problems, please see [FAQ here](https://github.com/ShimmerEngineering/ShimmerAndroidAPI/wiki/FAQ).

![image](https://user-images.githubusercontent.com/87511087/172751061-51524e36-3e50-47c3-87a9-1b9bc48f454e.png)

7. Connect to a Verisense device (Only paired devices can be connected)

![paired devices](https://user-images.githubusercontent.com/87511087/172750484-96f55501-e1f8-435d-83ba-ca4066007138.JPEG)

8. If the device is not paired, pair it first through the Android Bluetooth settings

9. Start streaming the selected device

![streaming](https://user-images.githubusercontent.com/87511087/172750105-9c3a6968-5310-474b-971d-48f41528a2de.JPEG)

10. Run data sync. After the data sync is completed. A bin file is being created at the directory

![bin file path](https://user-images.githubusercontent.com/87511087/172750119-ff4629c0-e891-47f8-af45-5999ac9f1128.JPEG)

![image](https://user-images.githubusercontent.com/87511087/172763902-30d105ea-88c5-40d1-b4ae-8d7a46537002.png)

11. The binary file can be parsed using this [file parser](https://github.com/ShimmerEngineering/Shimmer-C-API/tree/master/ShimmerBLE/FileParser)

![file parser](https://user-images.githubusercontent.com/87511087/172771209-d362c30b-86cb-4067-b32d-6310dc0bd943.png)

