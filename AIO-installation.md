# ⚠️ Requirements ⚠️
**Read this article in FULL! BEFORE you start a conversion!**
* Always get yourself a fresh SD cards - see below for specs
* Keep backup and logs after update - always good to have them - just in case!

**Pause a moment and think** - Do I really need the AIO or would [M.I.B](https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash/wiki/Prepare-M.I.B-SD-card-&-install-M.I.B#add-patch-files) be just fine to patch my unit?<br />
* The AIOs are made to create an overall safe and easy experience.
* If you run a really old FW, latest FW might give you some small advantages.
* VAG is never publishing a FW changelog - so what is better is mostly guess work or based on observations from us users.
* Overall most FW seem to unchanged even is there are years between the versions.

If you are on one of the latest versions, it might just be better to use M.I.B to patch the stock FW and activate the features/coding you want.
However, AIO will always work ;)

# Download latest AIO FW available:

:information_source: Always check for latest AIO [versions](https://mibsolution.one/#/1/9/MHI2%20-%20HARMAN/Firmware)<br />
⚠️ mibsolution.one can be very slow - use [this solution](https://mibwiki.one/share/99dda9a7-06e2-4673-a5df-2ea7e0eb18cb) to get faster downloads<br />

# General AIO features
_Feature will be slightly different between FW_

- Automatic starting FW update after plugging in SD - enable [Swdlautorun.txt](https://github.com/harman-f/MHI2_MIB2_AIO_FW_Update_Template/wiki/G11-to-G13-conversion#automatic-install-recommended)
- Patched IFS-Root (FEC & CP patch) will be used during the installation.
- FecContainer will be adjusted with missing FECs during the installation including code for latest maps (073000EE).
  - addFecs.txt in /common/tools/ can be adjusted as needed. Change add FECS with e.g. notepad.
- CarPlay and AndroidAuto will be enabled during the installation.
- Developer Mode with GEM (hidden Green Engineering Menu) will be enabled during the installation. No need for OBDeleven, VCDS, VCP.
- WLAN will be enabled
- Navigation will be enabled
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
:information_source: Gracenote2 - [Gracenote2_AIO_payload.7z](https://mibsolution.one/#/1/10/MQB_Solution/MHI2%20-%20HARMAN/Firmware) -  comes seperatly to reduce file seize of the individual AIO FW packages.<br />
 
![grafik](https://user-images.githubusercontent.com/98130152/224515667-f918b5ad-c70e-4bae-a462-9f2733a5952e.png)

:information_source: This is how the file/folder structure on SD should look like<br />
![grafik](https://user-images.githubusercontent.com/98130152/224515711-a148a759-55f7-481a-b5d3-6ce4f6386b4b.png)

# Adjustment AIO FW

Some configuration of the AIO FW is still required.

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

# Start installation

## Automatic install (recommended)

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

# During installation

* Wait for the update to be installed - **be patient**.<br />
* Unit will reboot **three** times during the firmware update procedure.<br />
* Depending on FW version on unit the update will take between 10 - 40 minutes (this is why an external charger is required).<br />
* Basic unit backup will already be created during installation and stored on SD card `/backup/`. <br />
* The installation will finish with a 'Summary of devices' screen - showing all installed packages and their installation status.<br />
   * Updates packages have to show Y(es)<br />
   * Packages will be different based on original FW version<br />
   * Exit this screen by pressing 'Continue' on screen<br />
* Last screen will show 'Start backup documentation / Start diagnostic tester: Main unit/version...'<br />
   * Exit this screem by pressing 'Cancel backup documentation' on screen<br />
   * Yes, CANCEL is correct here!<br />
   * Unit will reboot one more time<br />
* Unit boots up into normal user interface<br />

# SVM fix

After the FW update there will be an error - Software Version Management Error (SVM) - in your 5F device visible via OBD.

Use built-in M.I.B AIO version to run SVM fix.<br />
Enter GEM select function:<br />
![image](https://user-images.githubusercontent.com/98130152/178356676-128374db-d50b-4f4f-981b-377d0ef83e5d.png)<br />
This will run for a few minutes and the unit will reboot one last time<br />

# After AIO installation

You might want to update your [maps](https://mibsolution.one/#/1/15/MHI2(Q)).<br />
Or use [M.I.B](https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash)