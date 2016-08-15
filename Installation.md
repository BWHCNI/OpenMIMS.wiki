This page contains instructions for installing the OpenMIMS plugin in either
Fiji (recommended) or ImageJ. **However, we _strongly_ recommend using Fiji.**

# Fiji Installation Instructions
------------------------------
### Linux:
On linux just run:
```
curl https://raw.githubusercontent.com/BWHCNI/OpenMIMS/master/util/getOM.sh | bash
```
This will download a copy of Fiji to ~/bin/, update, and add OpenMIMS.

------------------------------
### OS X and Windows:
1.    If Fiji is not already installed, download from [http://fiji.sc/Downloads](http://fiji.sc/Downloads)
      Otherwise, skip to step 5
2.    Follow installation instructions for your system
3.    Start Fiji (on Linux or Windows, look inside the Fiji.app folder and run ImageJ-\<systemtype\>)
4.    Fiji will probably ask to update; let it run, and restart if prompted
5.    Reopen Fiji, choose Update Fiji from the Help menu
6.    In the Update window, click 'Manage update sites'
7.    Click 'Add' (not 'Add my site')
8.    Add one of our update sites: 
      - Newest possible version: 
```Name: OpenMIMS  URL: http://nrims.partners.org/OpenMIMS-Fiji/```
      - Last stable release: 
```Name: OpenMIMS-stable  URL: http://nrims.partners.org/OpenMIMS-Fiji-stable/```
9.    Make sure OpenMIMS is checked, then click 'Close' (it should run, but may not actually download any files)
10.   Click 'Advanced mode', select 'View files of the OpenMIMS site'
11.   You should see the OpenMIMS files listed. Make sure all are selected, click Install, then Apply Changes

If you have problems contacting the Fiji update site, you can manually configure proxy settings by going to Edit-\>Options-\>Proxy Settings in the ImageJ menu.

# ImageJ Installation Instructions
--------------------------------

We no longer provide plain jar files to install in ImageJ. Please install [Fiji](http://fiji.sc/).