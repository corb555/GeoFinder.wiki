<a name="top"></a>
# GeoFinder - v 1.x
GeoFinder reads the place names in a GEDCOM or Gramps XML genealogy file, validates and corrects them and adds their latitude and longitude. For unrecognized places, it supports wildcard searches, phonetic searches, and search by feature type from the 20M entry geoname.org database.

### Contents  
[Features](#features)  
[Overview](#overview)  
[Installation](#installation)  
[Config Tab Usage](#config)   
[Advanced Configuration](#advanced)  
[GeoFinder Usage](#geofinder)   
[Matching Guidelines](#match)  
[Feature Codes](#codes)  
[Notes](#notes)    
[Adding Missing Locations](#missing)  
[Reporting Issues](#issues)   
[Developers](#developers)   

<a name="features"></a>
## Features
* Rich global place name database from geonames.org optimized for Genealogy including cemeteries, historic locations, and religious locations.
* Designed for correcting large files.  Keeps track of your progress.
* Automatic matching wherever possible adds missing information such as missing state/province or county.
* Standardizes place names
* The original file is never touched.  When you are ready with your fixes, you can generate a separate file for import to your Gedcom or Gramps software
* Adds latitude/longitude 
* Wildcard search of place database
* Phonetic search of place database
* Advanced search of place database with location type (e.g. cemeteries, churches)
* Highlights locations where the event date is before European settlement (only supported for the US and Canada, only for GEDCOM files)

<a name="overview"></a>
## Overview  
GeoFinder reads a GEDCOM or Gramps XML export file and looks up each place using data from geonames.org.  It is used to help fix place name errors in large files and to fill in the latitude and longitude for any places that are found.  

It reads through the file and automatically matches places where possible and adds missing data such as county and lat/long.  For unmatched items, it presents each unknown place with closest matches and allows the user to edit the place including using wildcards to find a match.  Any subsequent cases of that error are automatically replaced with the fix.  If no fix is apparent, the user can press “Skip” and the item will be skipped.  
You can stop at any time and when you restart, it will apply all the changes and bring you back to the last error you encountered.  All your changes are kept in a separate file so you can work over multiple days or weeks.  When you are happy with your changes you can then generate a file for importing back to your Gedcom or Gramps ancestry software.

![](https://github.com/corb555/GeoFinder/blob/master/geofinder/docs/Geofinder_screen.png)
<a name="installation"></a>
## Installation:

Prerequisites: Python 3.6 or higher  

1. If you are on Windows, you will first need to install Python. Download python from python.org.  Run install: Select the options to: 1) Install launcher for all users, 2) add Python to PATH  

1.  Windows/Mac: Bring up the Command Prompt (Windows) or Terminal (Mac) and type:   
  `pip3 install geofinder --upgrade`  
1.  Linux: Bring up the Terminal and type:   
  `sudo pip3 install geofinder --upgrade`  
1. Run geofinder   
  `geofinder`  
1. GeoFinder will start up.  Click on the Config button.  
1. Click on the geonames.org button or go to [geonames.org](https://download.geonames.org/export/dump/) and download the files below, unzip them and install in the specified folder  
*  allcountries.zip  
*  alternateNamesV2.txt (Be sure to get V2, not V1)  
1. Add the countries you are interested in, as described below.  
1. Click on Quit and restart geofinder.  

<a name="config"></a>
## GeoFinder Config Usage  
The GeoFinder Config button does the initial setup and allows you to change configuration settings at any time. 
Start up GeoFinder and select Config from the startup screen.  

![](https://github.com/corb555/GeoFinder/blob/master/geofinder/docs/startup_screen.png)
     
The following tabs are displayed.  
    
1. *Errors tab* - displays any configuration errors.  Fix any errors shown.  You will need to restart Geofinder to re-verify the error status.   
1. *Countries tab* - Select every country in the bottom pane that you are interested in and click "add". You can Ctl-click on multiple countries and then click Add.  To remove countries from the list, click on the countries in the top pane and then click on Remove. GeoNames has over 25M entries and this helps reduce the database footprint to only the countries you need.  Click Add and click Quit when you are done or your changes will not be saved!  Changing the country list will cause GeoFinder to rebuild the geonames database.
![](https://github.com/corb555/GeoFinder/blob/master/geofinder/docs/country_tab.png)
1.  See [Advanced Configuration](#advanced) section below for the description of the other tabs

<a name="geofinder"></a>
## GeoFinder Usage:

1. Launch geofinder from the command line.    
`geofinder`  
1. Press Choose to select the exported file you want to work on.  (You will need to use your Ancestry software to export a Gedcom or Gramps file.  GEDCOM export files must end in .ged.  Gramps export files must end in .gramps and must not be media packages.  
1. Press Open to open the export file.  
1. The first time GeoFinder is run, it will read in the geoname data files and create a geonames database.  The first time you do this it will take about 5-10 minutes loading allCountries.txt and 5-10 minutes loading AlternateNamesV2.txt. Subsequent startups will be instantaneous.  
1. The tool will read through your file and try to find each location in the geonames database.  It will present the first place that it can't match with high confidence.   The best matches will be listed sorted by closest match. If one of those is what you are looking for, double-click on it and your selection will be saved. any subsequent cases of the error will be automatically replaced with that fix.  If you are not sure, click on it and then click Verify.  You can then click the Map button to see its location.  If none of the items in the list look good or the list is blank, you can edit the place in the entry box in the middle of the screen and click Verify to do a new search.  See Matching Guidelines below for further help.  
1. *Verify Button* - If none of the items look good,  edit the item and click Verify (or press Enter) to see if the new entry is found.  Repeat edit/verify until a good match is found.  Ctl-Z will undo text edits and Ctl-Y will redo (even on the Mac use Control, not Command).  
1. *Save Button* - After you click Verify, you can click “Save” or double-click the place in the lower list.   Review the details carefully before clicking save.  Verify that the prefix is a street name and not part of a place name.  Once Save or Skip is pressed, the utility will scan for the next place with an error.  
1. *Search Button* - Click on Search to bring up an Internet search for the entry.
1. *Map Button* - Click on Map button to bring up a browser with a map of the matching place.  This button is only enabled when there is a match and you click Verify and GeoFinder has a lat/lon for mapping.
1. *Skip Button* - If you are unable to find a good match for the location,  press “Skip” and the item will be skipped.  Any subsequent cases of the error will also be skipped. If you later find a fix, run GeoFinder, select Config and Skip List to remove the item from the Skip list.
1. *Quit Button* -  You can stop at any time by pressing “quit”.  When you select quit, it will ask whether you want to quit immediately or generate a file for importing into Gedcom/Gramps.  In either case your work is preserved - the next time you start GeoFinder it will scan the GEDCOM/Gramps export file, apply all your changes and bring you to the last item you worked on.  
1. Generating an output file - If you choose to create a file for importing to ancestry software, Geofinder will go through the remainder of the file and apply any global changes and high confidence matches and write out the GEDCOM/Gramps file for importing back to your ancestry software.  This takes about a minute per 1000 places to create an import file.  IMPORTANT - always be sure you are working on a fresh export from the ancestry software.  If you're not sure if your exported file is up to date, it is always a good idea to do a new export from your ancestry software and use that with GeoFinder.  All your previous changes will be used for the new export.
  

<a name="match"></a>
## Matching Guidelines:  
* The ideal format for entries is a comma separated, hierarchical order in the format below, but this is not a requirement.  The following format will present the best matches.  If you are not getting an appropriate match try to add commas to create this format (even if items like county or state are just spaces:  
  1. Prefix, City, County, State/Province, Country 
* Parts of the hierarchy can be left blank  and GeoFinder will attempt to find the best match.  If there is no match, it will then try a wildcard search and then try a phonetic search to eliminate spelling errors. It will also attempt searches assuming the items are out of order. You can frequently improve your match by replacing Counties (which change frequently) with a blank.  For example, London,   ,England, United Kingdom.  
* Wildcards are supported.  You can use multiple * wildcard characters anywhere in the city name or other fields to help your search.  For example, "St Pauls, London, England" will not be found.  However, "St Paul*, London, England" will show a number of matches, including "St Paul's Cathedral".  Try adding wildcards and replacing the county and province and instead put 3 commas then country.  For example, "St Paul*,,,United Kingdom"  
* Prefix -  When a match occurs, the "Prefix" section contains unmatched portions.  It will be pre-pended to the match when the item is written out. E.g. 10 Downing St, London, England, United Kingdom, where 10 Downing St is the Prefix.  
* If there is a prefix in the match, carefully check that GeoFinder matched what you expected and that the prefix does not include the city.  If the result is unintended, try deleting  commas to move the item from the prefix position to the city position. If there is a misspelling in one of the locations terms, this may end up in the prefix.  You should correct the entry spelling to remove the prefix.  
* For the United Kingdom, the United Kingdom is the Country and, for example, England would be in the state/province hierarchy above.  Generally you can just enter Scotland or England, etc. without adding United Kingdom.  Note that a common error is to have a Scottish or Welsh town listed as England.  In this case Geofinder will not find a match.  Try removing England from the search but keep United Kingdom in the search.
* GeoFinder defaults to modern English names for most entries.   For example, you will need to use Florence, Italy - not Firenze.  Unfortunately this is not entirely consistent and you may need to use a local name.   
* You can add names in other languages (see [Advanced Configuration](#advanced) below).  
* All searches are case insensitive.  
* Advanced lookup (v0.8) -  You can do an advanced lookup by entering the following format into the place name entry.  You can use this to look for a particular feature type, for example CMTY to find all cemeteries.  
    
`placename,--feature=abc,--iso=xyz` 
  
_placename_ - the location you want to look up.  Do not use commas.  
--_feature_ - _optional_ the feature type you want to look up.  For example:  CH for church, CSTL for castle, CMTY for cemetery.  [See full list below](#codes)  
--_iso_ - The two letter ISO country code.  For example:  NL for the Netherlands  
  
_Examples_:  
`new*,--feature=adm1,--iso=us`    lists all states in the US starting with new  
`st*,--feature=ch,--iso==gb`   lists all churches in the UK starting with st  
`be*,--feature=pp*,-iso=gb`  lists populated locations PPL, PPLQ, etc in UK starting with be   
  
  
**GEDCOM only features, not supported for Gramps XML**   
* At the bottom of the screen you will see the persons name, date and event that the place refers to .  This can be helpful for tracking down incomplete place names. 
* The Event date is used to validate that the location name existed when the event occurred.  For example, if you list a birth of 1520 in Boston, Massachusetts, it will display, "VERIFY DATE".  Location dates are currently checked for State/Province in US/Canada and are based on data from (https://en.wikipedia.org/wiki/List_of_North_American_settlements_by_year_of_foundation)

**Gramps only features (v.0.7 and higher)**  
GeoFinder will generate a CSV file for import to Gramps.  This file only contains Place items that GeoFinder has matched.  It can be imported over the existing Gramps tree.  It will also generate the Enclosure hierarchy in Gramps.


<a name="advanced"></a>
## Advanced Configuration Tabs

1. *Skip List tab* - The skip list is a list of the places that GeoFinder was unable to match and that you marked to skip (write out as-is). If you had selected "Skip", but you now know the correct name, you can delete it from the skiplist here and then re-run GeoFinder to fix it.  To remove items from the list, click on the items and then click on Remove. You can control-click to select multiple items to remove.  The list is blank until you have run GeoFinder and skipped items. Be sure to click the "Remove" button before quitting. 
1. *Replace tab* - This is the list of all entries that you found fixes for.  The left shows the original entry and the right shows your update.  If you determine that a replacement was erroneous, you can delete it here. To remove items from the list, click on the items and then click on Remove.  You can control-click to select multiple items to remove.  The list is blank until you have run GeoFinder and replaced items. Be sure to click the "Remove" button before quitting. The brackets denote the prefix (text which did not match gazeteer).  Their contents are output to the Gedcom/Gramps file prepended to the location (with the brackets removed).  
2. *Features Tab* - Places in geonames.org are categorized into one of 645 feature types (village, harbor, etc). GeoFinder only reads in feature codes that would be useful for Genealogy and ignores others (such as Refinery). It will only read in an entry into the database if it is in the Features list.  Normally you should not need to change this but if you find a key feature missing (for example if you have ancestors that were born at Refineries), you can add the feature class here.  You can go to geonames.org to see a description of the feature codes.  If you run across a missing feature class that you think would be generally useful, please file an Issue to have it added as a default.  Changing this will cause GeoFinder to rebuild the geonames database.  
3. *Languages Tab* - The AlternateNamesV2.txt file has alternative place names in various languages.  Only the languages listed in this tab will be loaded.  Enter the [ISO 2 letter language code]https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes)  that you are interested in in the bottom pane and click "add".   To remove items from the list, click on the items in the top pane and then click on Remove.  Note that this only effects alternate names.  The main database will still contain English names. Changing this will cause GeoFinder to rebuild the geonames database.  
4. *Output Tab* - This allows you to specify text replacements for the output to Gedcom or Gramps. This lets you modify output phrases, for example you could change "United Kingdom" to "UK" on output. Enter the original text in the first box and the replacement you want in the second box, then click Add.   To remove items from the list, click on the items in the top pane and then click on Remove.  

<a name="notes"></a>
## Notes:
* This is untested software.  VERY CAREFULLY COMPARE THE OUTPUT TO THE ORIGINAL BEFORE USING IT.  MAKE SURE YOU HAVE A BACKUP.  If you find a problem, please report an issue here:  
[Report Issue](https://github.com/corb555/GeoFinder/issues)  
* Read the usage terms at geonames.org and send them a contribution to help keep their amazing system going if you think their work is worthwhile.
* You may notice a folder named "cache" created in the geonames_data folder.  This folder contains data files that GeoFinder uses, including files that store all the work you have done.  You should not modify these files. 

<a name='missing'></a>
## Adding Missing Locations
* If a place is missing from this system, please verify if it is in geonames.org and add it to geonames in accordance with their usage guide.   You will need a geonames user id to do this.  To edit geonames:
  
1. Go to [http://www.geonames.org/2643743/london.html](http://www.geonames.org/2643743/london.html)
1. Click on the pinpoint icon - just to the right of the .rdf icon
1. in the search window at the top, type in the latitude and longitude of the item to add.
1. Right click on the location to add it.
1. The new location will be in the geonames.org download within a day or two. You will need to re-download the allcountries.txt file.

<a name='issues'></a>
## Reporting Issues  
If you see a problem or have an enhancement suggestion, please report the issue here by clicking on the New Issue button:  
[Report Issue](https://github.com/corb555/GeoFinder/issues)  

On Windows you can get a diagnostic log by starting geofinder as follows:  
`geofinder > geofinder.log 2>&1`  

## Developers

Pull requests are welcome!   
See [Developer Documentation](https://corb555.github.io/GeoFinder/) for more information   

<a name='codes'></a>
## Feature codes
Geofinder will load locations from Geonames with the following codes and use them to rank results.  These are also the codes used in Advanced Search.  Note: ADM0, PP1M, P1HK, P10K do not exist in Geonames and are created by geofinder.  
ADM0 - Country  
ADM1 - State/Province  
ADM2 - County  
ADM3 - Township   
ADM4 - Precinct  
ADMF - Administrative Facility  
CH - Church   
CSTL - Castle  
CMTY - Cemetery  
EST - Estate  
FT - Fort   
HSP - Hospital  
HSTS - Historic site  
ISL - Island  
MSQE - Mosque   
MSTY - Monastery   
MT - Mount/Mountain  
MUS - Museum   
PAL - Palace  
PPL - Populated Location - Town  
PPLA - Populated Location - Administrative1  
PPLA2 -  Populated Location - Administrative2  
PPLA3 -  Populated Location - Administrative3  
PPLA4 -  Populated Location - Administrative4  
PPLC -  Capital  
PPLG -  Seat of Government  
PPLH -  Historical  
PPLL - Populated Location - Village  
PPLQ - Populated Location - Historical  
PPLX - Neighborhood  
PP1M - Cities with population over 1M  
P1HK - Cities with population over 100K  
P10K - Cities with population over 10K  
PRK - Park  
PRN - Prison  
PRSH - Parish, Ecclesiastical district  
RUIN - Ruin  
RLG - Religious site  
SQR - Square  
SYG - Synagogue  
VAL - Valley  

[Top](#top) 