# ⚠️ Requirements ⚠️
*** Read this article in FULL! BEFORE you start a conversion!**
* You will need a 9.2'' display to run G13 FW. Smaller screens are NOT working
* Always get yourself fresh SD cards - see below
* keep backup and logs after update - always good to have them - just in case!


# Update to latest G11 FW 1st!
The conversion from G11 to G13 has to start certain G11 FW version:<br />
* VW: Any `MHI2_ER_VWG11_*3***`<br />
* Skoda: All `MHI2_ER_SKG11_*****`<br />

If you start from older version, there is a high risk, that IOC update will fail and your screen and button inputs will not work.

# Download latest G11 FW and AIO:

:information_source: Always check for latest AIO [versions](https://mibsolution.one/#/1/9/MHI2%20-%20HARMAN/Firmware)<br />
⚠️ mibsolution.one can be very slow - use [this solution](https://mibwiki.one/share/99dda9a7-06e2-4673-a5df-2ea7e0eb18cb) to get faster downloads<br />

# All-In-One features

- Automatic starting FW update after plugging in SD - enable [Swdlautorun.txt](https://github.com/harman-f/MHI2_MIB2_AIO_FW_Update_Template/wiki/G11-to-G13-conversion#automatic-install-recommended)
- Patched IFS-Root (FEC & CP patch) will be used during the installation.
- FecContainer will be adjusted with missing FECs during the installation including code for latest maps (073000EE).
  - addFecs.txt in /common/tools/ can be adjusted as needed. Change add FECS with e.g. notepad.
- CarPlay and AndroidAuto will be enabled during the installation.
- Developer Mode with GEM (hidden Green Engineering Menu) will be enabled during the installation. No need for OBDeleven, VCDS, VCP.
- WLAN will be enabled
- Navigation will be enabled
- Part number will be adjusted to fit G13 unit
- Long coding byte 17 will be adjusted to Skin 1
- Basic backup will be run during installation before any changes to units coding is applied
- M.I.B. - More Incredible Bash will be enabled to run from SD
- M.I.B. AIO version - with reduced functions - will be available directly from FW SD card
  - SVM fix, Backup functions, some basic coding checks
- Gracenote2 V21 EU
- RadioStationLogo EU v1.10.40

# Prepare SD card(s)
:information_source: SD card with min. **16GB** is required

:warning: **Do not use microSD card**, only full seize.

![image](https://user-images.githubusercontent.com/98130152/222974693-775075b6-5a89-410e-ab99-4a941a48ddfe.png)

:warning: **Format SD with FAT32** - other file systems will not work with M.I.B

![grafik](https://user-images.githubusercontent.com/98130152/173432116-074cfb31-6614-4348-9fd7-57d542429647.png)

:information_source: **Always freshly format SD** and make sure you select a good one. Most issues after this point are related to bad SD cards or broken files/filesystem!

:heavy_exclamation_mark: Do NOT put SD in write protected mode!

## extract FW to SD card
Open custom FW archive with 7zip and extract all files to SD card.<br />
:information_source: Exact file/folder structure will look slightly different for each FW.<br />

![grafik](https://user-images.githubusercontent.com/98130152/224515386-8e4e6b38-ad35-49ba-9aee-d0d103672eb6.png)

:information_source: This is how the file/folder structure on SD should look like<br />
![grafik](https://user-images.githubusercontent.com/98130152/224515607-93f62a0e-c056-43a9-8fbd-5a96fc2d64b8.png)

## extract Gracenote to SD card
Open Gracenote2 AIO payload archive with 7zip and extract all files to FW SD card into folder `/Gracenote2/`.<br />
:information_source: Gracenote2 comes seperatly to reduce file seize of the individual AIO FW packages.<br />
 
![grafik](https://user-images.githubusercontent.com/98130152/224515667-f918b5ad-c70e-4bae-a462-9f2733a5952e.png)

:information_source: This is how the file/folder structure on SD should look like<br />
![grafik](https://user-images.githubusercontent.com/98130152/224515711-a148a759-55f7-481a-b5d3-6ce4f6386b4b.png)

# Adjust FW before install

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

## Navigation region

Custom AIO are available for ER and US FW.<br />
As standard they are configures to enable EU and NAR map regions during installation. <br />
<br />
**:warning: Only proceed, if your want to use your car outside of these regions.<br />**
:information_source: You need to manually edit the following file to contain the map region needed:<br />
<br />
AIO SD card `/common/tools/finalScriptSequence.sh`<br />
Use Notepad++ to edit the file - other editors might change EOL type and currupt the script<br />
The value in the command given below - here **2 / NAR** - will define the map region.<br />
`${2}/apps/navon -a 2 -noboot`<br />

![grafik](https://user-images.githubusercontent.com/98130152/225434218-a4cfa2a8-8bcd-4c8c-8be7-1c6bd1e800a6.png)

Slect the fitting value from the list below:<br />

| Navigation Country | value
| --- | ---
| Nav disabled | 0
| EU | 1
| NAR | 2
| MSA | 3
| Korea | 4
| China | 5
| Japan | 6
| AsiaPacific | 7
| Australia | 8
| South Africa | 9
| NEAST | 10
| NMAfrica | 11
| MEAST | 12
| CentralAsia | 13
| India | 14
| Israel | 15
| Taiwan | 16
| MSA 2 (Chile | 17
| China 2 | 18
| China 3 | 19
<br />
:information_source:  In case you are unsure about the value/region.<br />
Install M.I.B before conversion/FW update and get the value from GEM screen:<br />
`M.I.B. -> NAVIGATION -> NAVIGATION STATUS`<br /> will show you the currently coded value<br />

## Start installation

### Automatic install (recommended)

`Swdlautorun.txt` in root will trigger an automatic installation of M.I.B without further user interaction.<br />
ℹ️ This function is **deactivated** by default.<br />
<br />
To enable automatic install rename `_Swdlautorun.txt` to `Swdlautorun.txt`<br />
![image](https://user-images.githubusercontent.com/98130152/222006645-e7a25d49-bd55-441d-80f0-0ea50403744f.png)

ℹ️ Installation will start within 60s after plugging in SD card. Unit will reboot into FW update (SWDL) mode.<br />
The unit might briefly display a message on screen notifying you that the system is not (yet) ready for installation or is preparing installation.<br />
This is normal, just wait for the reboot.<br />
⚠️ Do NOT remove SD card

Screen layout and message will differ between MHI2 brands - on SKODA it looks like this:<br />
![image](https://user-images.githubusercontent.com/98130152/181376555-7d6c7f84-9e48-4fb0-bff5-72887a3cfb81.png)


# During Installation

The unit will reboot after the IOC update is finished.<br>
After the x reboot the old 8'' screen will stop working.<br>
While the FW update continues you can switch the screen to the new 9.2'' to be able to see the screen output for the last section of the FW update.<br>

![image](https://user-images.githubusercontent.com/98130152/218586482-d7abf6ec-aef5-44ad-911d-1ddd961b2805.png)

After the reboot the G13 screen is required for a working screen output - on G11 the screen will just stay black.<br>

## VW G11 to G13 - error DUV101

After this reboot is completed and you have switched screens you will - most likely - see this "error" on screen:<br>
![image](https://user-images.githubusercontent.com/98130152/218586311-56605687-5177-45a6-b953-3ed00e960735.png)
NO reason to panic! Just press SKIP to let the FW update continue!<br>
**⚠️ NEVER EVER CANCEL the update --> a bricked unit is most likely the result.<br>**

## stuck on reboot - welcome screen

ℹ️Sometimes the reboot - even during FW update - can get stuck<br>
Unit will show `Welcome Screen`.
Wait for 5 minutes, if nothings happens:
* Keep SD card in unit!
* Reboot unit by pressing power button for 10s<br>
<br>
After reboot installtion should continue. If not, get in contact with an expert!<br>

# After conversion

You have to install latest navigation DB, as it was deleted during this process.<br>
Latest Gracenote2 and RadioStationDB are part of the FW package and do not require any additional updates.<br>
