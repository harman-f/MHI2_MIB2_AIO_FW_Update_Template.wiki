# ⚠️ Requirements ⚠️
**Read this article in FULL! BEFORE you start a conversion!**
* Always get yourself a fresh SD cards - see below for specs
* Keep backup and logs after update - always good to have them - just in case!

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
:information_source: Gracenote2 comes seperatly to reduce file seize of the individual AIO FW packages.<br />
 
![grafik](https://user-images.githubusercontent.com/98130152/224515667-f918b5ad-c70e-4bae-a462-9f2733a5952e.png)

:information_source: This is how the file/folder structure on SD should look like<br />
![grafik](https://user-images.githubusercontent.com/98130152/224515711-a148a759-55f7-481a-b5d3-6ce4f6386b4b.png)