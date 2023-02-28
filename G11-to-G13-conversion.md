# Prepare SD card(s)
:information_source: SD card with min. 8GB is required

:warning: **Do not use microSD card**, only full seize.

![grafik](https://user-images.githubusercontent.com/98130152/173999331-cd5ca75e-af2b-4292-8151-f3bd526ca777.png)

:warning: **Format SD with FAT32** - other file systems will not work with M.I.B

![grafik](https://user-images.githubusercontent.com/98130152/173432116-074cfb31-6614-4348-9fd7-57d542429647.png)

:information_source: **Always freshly format SD** and make sure you select a good one. Most issues after this point are related to bad SD cards or broken files/filesystem!

:heavy_exclamation_mark: Do NOT put SD in write protected mode!

# Update to latest G11 FW 1st!
The conversion from G11 to G13 always has to start from the latest G11 FW version:<br>
* VW: MHI2_ER_VWG11_K3342<br>
* Skoda: MHI2_ER_SKG11_K3343<br>

If you start from older version, there is a high risk, that IOC update will fail and your screen and button inputs will not work.

## 1. Download FW:

:information_source: Always check for latest AIO [versions](https://mibsolution.one/#/1/9/MHI2%20-%20HARMAN/Firmware)

![grafik](https://user-images.githubusercontent.com/98130152/173429464-dfb4c52d-99cd-4f69-8c7f-62091251067e.png)

### Download latest patch collection:
:information_source: You might also want to get latest [patch collection ](https://mib.mibsolution.one)<br />
![image](https://user-images.githubusercontent.com/98130152/173449188-c3ebf037-d4ed-43e1-a35a-40c42d1811c5.png)<br />
⚠️ mibsolution.one can be very slow - use [this solution](https://mibwiki.one/share/99dda9a7-06e2-4673-a5df-2ea7e0eb18cb) to get faster downloads<br />

# metainfo2.txt

## Check metainfo2.txt and change:
1. --------------
- remove # before `checkAllUpdates = "true"`
- add # before `checkIfNotEqual = "true"`

![image](https://user-images.githubusercontent.com/98130152/221278474-c6a50c96-11da-462f-8432-d0d2014f6d5f.png)

2. ---------------
- remove # before `SupportedTrains = "SupportedTrains = "MHI2_ER_VWG11_K3342"`
- add # before `SupportedTrains = "MHI2_ER_VWG13*`

![image](https://user-images.githubusercontent.com/98130152/221278608-ad8b13a8-653c-4fb2-83a8-3bb60c25e413.png)


FW update will check for G11 FW installed on unit during installation.
NAND will only be formatted in case G11 is found on unit.

# During Installation

After the x reboot the old 8'' screen will stop working.<br>
While the FW update continues you can switch the screen to the new 9.2'' to be able to see the screen output for the last section of the FW update.

As the old screen was connected during the start of the update, the unit will complain that it is missing...<br>
The unit will reboot after the IOC update is finished:<br>
![image](https://user-images.githubusercontent.com/98130152/218586482-d7abf6ec-aef5-44ad-911d-1ddd961b2805.png)

After this reboot is completed and you have switched screens you will see this "error" on screen:<br>
![image](https://user-images.githubusercontent.com/98130152/218586311-56605687-5177-45a6-b953-3ed00e960735.png)
NO reason to panic! Just press SKIP to let the FW update continue!<br>
NEVER EVER CANCEL the update --> a bricked unit is most likely the result.

# After conversion

You have to install latest navigation DB, as it was deleted during this process.<br>
Latest GraceNote and RadioStationDB are part of the FW package.
