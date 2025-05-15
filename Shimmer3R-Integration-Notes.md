# Bluetooth Advertising ID
For most use cases we currently advice using Shimmer3R-XXXX-BT, we reserve Shimmer3R-XXXX-BLE, for Bluetooth Low Energy (communication).

![image](https://github.com/user-attachments/assets/c978562f-2c88-4eac-bf2a-bacd1860917d)

# Pairing
Pairing via 1234 key is no longer required for the Shimmer3R. As part of the connection process you will be prompted to pair, but you won't require a pairing key.

![image](https://github.com/user-attachments/assets/5f01e1c2-e80c-4b09-953e-20b2a513a096)

# Code
There is no change in classes when using the Shimmer3R, you can continue to use Shimmer.java
```
Shimmer shimmer = new Shimmer(mHandler,MainActivity.this);
shimmer.connect(macAdd, "default");    
```




