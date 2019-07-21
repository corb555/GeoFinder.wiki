<a name="top"></a>
# GeoFinder - v 0.1
GeoFinder validates all the place names in a GEDCOM genealogy file and adds their latitude/longitude.

### Contents  
[Overview](#overview)  
[Installation](#installation)  
[GeoUtil Usage](#geoutil)   
[GeoFinder Usage](#geofinder)   
[Matching Guidelines](#match)  
[Normalization](#normalization)  
[Notes](#notes)    
[Launching Python](#python)   
[Adding Missing Locations](#missing)  
[Reporting Issues](#issues)

<a name="overview"></a>
## Overview  
GeoFinder reads in a GEDCOM genealogy file and looks up each place using data from geonames.org.  It is used to help fix place name errors in large GEDCOM files and to fill in the latitude and longitude for any places that are found.  

It reads through the GEDCOM file and presents each unknown place with error information and allows the user to edit the place including using wildcards to see if it is found.  Once the user accepts a fix, any subsequent cases of that error are automatically replaced with the fix.

If no fix is apparent, the user can press “Skip” and the item will be skipped.  Any subsequent cases of that error will also be skipped.  

The tool keeps a  file of all items to skip and all the items to  replace.  This allows you to re-run the process on any GEDCOM file and re-use any errors you have already found.  When working on a large file, you can stop at any time and when you restart, it will apply all the changes and bring you back to the last error you encountered.

The tool writes its output to a separate GEDCOM file, leaving the original file untouched.

GeoFinder uses gazetteer files downloaded rather than using an online API.  While this makes the initial installation slightly more complex, it runs much faster since it does not hit throttling that free online services have.  The database is optimized for Genealogy and only includes relevant items including cemeteries, historic locations, and religious locations.

<a name="installation"></a>
## Installation:

1. In your home directory, create a folder named, “geoname_data”.   
1. Go to [http://download.geonames.org/export/dump/](http://download.geonames.org/export/dump/).   Download and unzip the files below and place them in the "geonames_data" folder.  The allCountries.zip file is large (over 340 MB as zipfile and over 1.5 GB unzipped).  For an alternative, see the [Notes](#notes)  section.  
  
* allCountries.zip  

1. Only place geoname.org files in the geoname_data folder!  If you place other files there, it will cause problems.  
1. Download the package of GeoFinder python files:
	1. Go to [https://github.com/corb555/GeoFinder](https://github.com/corb555/GeoFinder)
	1. Click on "Clone or Download"
	1. Click on "Download ZIP"
	1. Create a folder for these and unzip the files. This must be a different folder than the geoname_data folder.
1. Launch GeoUtil.py as described in the next section.

<a name="geoutil"></a>
## GeoUtil.py Usage  
GeoUtil.py does the initial setup and also allows you to change configuration settings at any time. 
  
Launch GeoUtil.py from the command line:   
      `python3 GeoUtil.py`  
See [Launching Python](#python) below for more details.   
        
The following tabs are displayed.  After modifications, click on Exit - don't merely close the application!
    
1. *Errors tab* - displays any configuration errors or missing files.  Fix any errors shown.  You will need to restart GeoUtil to re-verify the error status.   
1. *Countries tab* - **You MUST select every country that you are interested in and click "add"**.  Any country not selected will have NO geoname data loaded. You can click on multiple countries and then click Add.  To remove countries from the list, click on the countries and then click on Remove. GeoNames has over 25M entries and this helps reduce the footprint.  Don't forget to click Add and then click Quit when you are done.
1. *Skip List tab* - The skip list is a list of the places that you marked to skip in GeoFinder. If you had a place that you previously couldn’t resolve, and had selected "Skip", but you now know the correct name, you can delete it from the skiplist here and then re-run GeoFinder.py.  To remove items from the list, click on the items and then click on Remove. The list is blank until you have run GeoFinder and skipped items.  
1. *Replace tab* - This is the list of all entries that you found successful fixes for.  The left shows the original entry and the right shows your update.  If you determine that a replacement was erroneous, you can delete it here. To remove items from the list, click on the items and then click on Remove.  The list is blank until you have run GeoFinder and replace some location names. 
2. *Features Tab* - Places in geonames.org are categorized into one of 645 feature codes. GeoFinder only reads in feature codes that would be useful for Genealogy and ignores others (such as Refinery). It will only read in an entry if it is in the Features list.  Normally you should not need to change this but if you find a key feature missing (for example if you have a lot of relatives that were born at Refineries), you can add the feature class here.  You can go to geonames.org to see a description of the feature codes.  If you run across a missing feature class that you think would be generally useful, please file an Issue to have it added as a default.

![](https://github.com/corb555/GeoFinder/blob/master/docs/Setup%20Screen%20Shot%20.png)

<a name="geofinder"></a>
## GeoFinder Usage:

1. Launch GeoFinder.py from the command line.  See [Launching Python](#python) below for more details.   
`python3 GeoFinder.py`
1.   The tool will read in all the geoname data files in the geonames_data folder.  The first time you do this  may take a few minutes, but subsequent loads will be quick using a database of the geonames files.  If you add any additional geoname data files to the folder or update them it will rebuild the database.  
1. The tool will display an Open Button, and a Choose Button.  Press Choose to select the GEDCOM file you want to work on.  Then press Open to open the GEDCOM file.  
1. The tool presents the first place that doesn't have an exact match and displays error details. The user can edit the place in the entry box in the middle of the screen and click Verify.  If there is no exact match, any partial matches will be listed. If one of those is what you are looking for, click on it and then click Verify.
1. *Verify Button* - If there is an error, edit it to fix it.  Then press Verify to see if the new entry is found.  Repeat edit/verify until the item is found.  You can also press the "Enter" key to verify your edit rather than clicking on the button.  If there is a list of Partial Matches, you can click on the one you want and then click Verify.  Ctl-Z will undo text edits and Ctl-Y will redo (even on the Mac you need to use Control, not Command).
1. *Save Button* - Once the item is found (Match!),  press “Save”.  That item will be updated with your new entry and any subsequent cases of the error will be automatically replaced with that fix. When a match is found, review the details carefully before clicking save.  Once Save or Skip is pressed, the utility will scan for the next place with an error.  
1. *Search Button* - Click on Search to bring up an Internet search for the entry.
1. *Map Button* - Click on Map button to bring up a browser with a map of the matching place.  This button is only enabled when there is a match and GeoFinder has a lat/lon for mapping.
1. *Skip Button* - If you are unable to find a fix for the locations,  press “Skip” and the item will be skipped.  Any subsequent cases of the error will also be skipped. If you later find a fix, run GeoUtil to remove the item from the Skip list.
1. *Quit Button* - When working on a large file, you can stop at any time by pressing “quit”.  When you restart, it will apply all the changes and bring you back to the last error. NOTE:  When you select quit, it will go through the remainder of the file and apply any global changes and may take a while before exiting.  Use the Quit button rather than clicking on the close in the title bar.  When you restart, it will scan the GEDCOM file until it gets to the last item you worked on.  All updates to the GEDCOM file are written to a file name with "new.ged" appended.  

![https://github.com/corb555/GeoFinder/blob/master/docs/GeoFinder.jpg](https://github.com/corb555/GeoFinder/blob/master/docs/GeoFinder.jpg)


<a name="match"></a>
## Matching Guidelines:
* The tool expects place entries to be in comma separated, hierarchical order with one of the formats below.  
  1. Country  
  1. State/Province, Country  
  1. County, State/Province, Country  
  1. City, County, State/Province, Country 
  1. Prefix, City, County, State/Province, Country 
  1. City (only city present)
  1. City, State/Province
 
* State/Province and/or County can be left out but a comma should be used in their place.  
* For the United Kingdom, the UK is the Country and, for example, England would be in the state/province hierarchy.
* If no match is found, review the the entity type (city, county, province) that the match displayed.  If it is not the entity type you expected, either add or remove commas to get the right type.  For example Paris,France will result in: No Match for Provence='Paris'.  Paris,,,France will result in a match.
* Prefix -  When a match occurs, the "Prefix" section will include any items before the matched city.  It will be pre-pended to the match when the item is written out. E.g. 10 Downing St, London, England, United Kingdom, where 10 Downing St is an unverified Prefix.  The prefix section can contain anything.
* If there is a prefix in the match, verify that GeoFinder matched what you expected and that the prefix does not include the city.  If the result is unintended, try deleting  commas to move the city.   
* GeoFinder will list any items with a partial match of the place.  You can use the * wildcard character in the city name or other fields to help your search.  For example, "St Pauls, London, England" will not be found.  However, "St Paul*, London, England" will show a number of partial matches, including "St Paul's Cathedral".  If state/province is blank, it will show matches for the entire country. 
* GeoFinder generally uses modern English names for most entries.   For example, you will need to use Florence, Italy - not Firenze.  Unfortunately this is not entirely consistent and you may need to use a local name, particularly outside of North America and Western Europe.  Modern county names are used for the UK.  Geonames will generally find a UK item even if the county entered was historical. It will flag these as "Partial Match"
* At the bottom of the screen you will see the persons name, date and event that the place refers to.  This can be helpful for tracking down incomplete place names. 
* Beware of apostrophes.  These can easily throw off the match.  For example, you may need to enter St James's, not St James. To widen the search, replace the apostrophe section with with a wildcard.  For example, search for St Jame*

<a name="normalization"></a>
## Text Normalization:    
All text is normalized as follows both in the database and on lookup.  Any of the forms below will match.  The normalized form is used for output.  Title case is used for output (the first letter of each word is capitalized).
1. All text is converted to lowercase (PaRIS will match paris)
1. Multiple spaces are converted to single spaces  
1. Leading and trailing spaces are removed  
1. Commas are removed from city names and are only used to separate city, district2, district1, country.  
1. Saint - ' St ' and ' St. ' is normalized to ' saint '  
1. County - ' Co. ' is normalized to 'county '  In some cases this will erroneously convert Co. meaning Company.
1. County - ' County of X' is normalized to 'X County'  
1. Township - ' Township of X' is normalized to 'X Township'  
1. Cathedral - ' Cathedral of X' is normalized to 'X Cathedral'  
1. grey and gray are treated as equivalent
1. berg, burg, borg are treated as equivalent
1. Hyphens - Hyphens and most punctuation are replaced with spaces.

<a name="notes"></a>
## Notes:
* This is untested software.  Carefully compare the output file to the original before using it.
* The allCountries.zip file is large and will unzip to 1.5 GB.  Alternatively, Geonames.org has individual files per country that provide locations for each country.  These have a two letter ISO country code name.  If allCountries is too large for your system, download just the country files for the countries where you need  entries and place them in the geonames_data folder instead of AllCountries.  The contents are identical for a given country.
* Read the usage terms at geonames.org and send them a contribution to help keep their amazing system going if you think their work is worthwhile.
* For recognized places, the tool will add the lat / longitude using the GEDCOM 5.5.1 MAP notation.  Not all Genealogy systems support 5.5.1 or the MAP entry, however it is normally supported.
* If the entry already had a lat / long, it will be replaced by the new entry.
* GeoFinder reads the file using the UTF-8 character set.  If the file is in another format (e.g. Latin-1), any unrecognized characters will be replaced with a diamond.  You should delete the diamond and replace it with your best guess.
* In addition to towns, GeoFinder loads locations of genealogical interest, such as religious buildings, cemeteries, historical buildings, etc.
* You may notice a folder named "cache" created in the geonames_data folder.  This folder contains cached data files that GeoFinder uses.  You should not modify these files.
* GeoFinder is not affiliated with or endorsed by geonames.org   

<a name='missing'></a>
## Adding Missing Locations
* If a place is missing from this system, please verify if it is in geonames.org and add it to geonames in accordance with their usage guide.   You will need a geonames user id to do this.  To edit geonames:
  
1. Go to [http://www.geonames.org/2643743/london.html](http://www.geonames.org/2643743/london.html)
1. Click on the pinpoint icon - just to the right of the .rdf icon
1. in the search window at the top, type in the latitude and longitude of the item to add.
1. Right click on the location to add it.
1. The new location will be in the geonames.org download within a day or two. You will need to re-download the allcountries.txt file.

<a name="python"></a>
## Launching Python
If you are not familiar with the Windows command line or Mac Terminal, an easy way to run Python is to
use Thonny 
1. Download and install Thonny from [https://thonny.org/](https://thonny.org/)
1. Launch Thonny
1. File open GeoFinder.py
1. Select Run / Run Current Script or click on Green run icon.

<a name='issues'></a>
## Reporting Issues  
If you see a problem, please report an issue here:  
[Report Issue](https://github.com/corb555/GeoFinder/issues)

[Top](#top) 