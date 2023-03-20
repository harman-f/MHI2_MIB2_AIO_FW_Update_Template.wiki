# ⚠️ Requirements ⚠️
**Read this article in FULL! BEFORE you start a conversion!**
* Also read general AIO installation instructions: https://github.com/harman-f/MHI2_MIB2_AIO_FW_Update_Template/wiki/AIO-installation
* You will need a 9.2'' display to run G13 FW. Smaller screens are NOT working

| **Model**    | **Part Number** |
|--------------|-----------------|
| VW           | 5G6919606       |
| SupberB      | 3V0919606D      |
| Octavia      | 5E0919606D      |
| Karoq/Kodiaq | 565919606       |
* VW drivers, please note, that a Dynaudio external amp without INDEX **will not** work after conversion!
* Always get yourself a fresh SD cards - see below for specs
* Keep backup and logs after update - always good to have them - just in case!

# Update to latest G11 FW 1st!
The conversion from G11 to G13 has to start certain G11 FW version:<br />
* VW: Any `MHI2_ER_VWG11_*3***`<br />
* Skoda: All `MHI2_ER_SKG11_*****`<br />

If you start from older version, there is a high risk, that IOC update will fail and your screen and button inputs will not work.

# G11 to G13 All-In-One features
_In addition to the [general AIO features](https://github.com/harman-f/MHI2_MIB2_AIO_FW_Update_Template/wiki/AIO-installation#general-aio-features)_

- Part number will be adjusted to fit G13 unit
- Long coding byte 17 will be adjusted to Skin 1

# Adjustment required for G11 to G13 conversion

Although, the AIO already comes mostly pre configured, some part still need user interaction:

## metainfo2.txt - enable G11 -> G13 conversion
:information_source: In delivery condition the G13 AIO are not configured to run G11 to G13 conversions.<br />
During the FW update the AIO will in addition check for G11 FW installed on unit.<br />
:warning: NAND will only be formatted in case G11 is found on unit.<br />
A few changes to the metainfo2.txt have to be made:<br />

### adjust `SupportedTrains` 
- remove # before `SupportedTrains = "SupportedTrains = "MHI2_ER_VWG11_K3342"`<br />
- add # before `SupportedTrains = "MHI2_ER_VWG13*`<br />

![image](https://user-images.githubusercontent.com/98130152/221278608-ad8b13a8-653c-4fb2-83a8-3bb60c25e413.png)

# During Installation

The unit will reboot after the IOC update is finished.<br>
After the x reboot the old 8'' screen will stop working.<br>
While the FW update continues you can switch the screen to the new 9.2'' to be able to see the screen output for the last section of the FW update.<br>

![image](https://user-images.githubusercontent.com/98130152/218586482-d7abf6ec-aef5-44ad-911d-1ddd961b2805.png)

After the reboot the G13 screen is required for a working screen output - on G11 the screen will just stay black.<br>

## VW G11 to G13 - error DUV101
**"OPTIONAL" - does not pop up all the time!**<br>
After switching to G13 screen you will - most likely - see this "error" on screen:<br>
![image](https://user-images.githubusercontent.com/98130152/218586311-56605687-5177-45a6-b953-3ed00e960735.png)
NO reason to panic! Just press SKIP to let the FW update continue!<br>
**⚠️ NEVER EVER CANCEL the update --> a bricked unit is most likely the result.<br>**

# After conversion

**You have to install latest [maps](https://mibsolution.one/#/1/15/MHI2(Q))**, as they were deleted during the conversion process.<br>

