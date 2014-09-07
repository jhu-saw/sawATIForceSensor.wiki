Welcome to the sawATIForceSensor wiki!


#### 3D Model   
http://productpage.3dpublisher.net/3dproductpage/QSvalidlogin.asp?GUID=1181333597524



#### LCSR ATI Force Sensor List

Nano17 FT15360 

#### Troubleshooting Tips

* Delete the xmlns(namespce) attribute from the dsNetFTCalibrationFile node.... Will be in the  starting 2-3 lines of the calibration file.
* Typo in the calibration file - Change FX -> Fx (Type was is the calibration file provided for FT15360, they might have fixed in the later devices, check it)

#### TODO()

* Take in a transformation and also publish the transformed data
* Move the typdefs to code file
* In config, include<cisstVector.h> should not be included. Include only the necessary cisstVector
* Safety Threshold
* For logging, edge cases, meaning , log saturated when it fully sturates
* Rebias has to be changed
* Saturation has be done by matching with the bit pattern (0x00020000) -- Look at the netFTManual