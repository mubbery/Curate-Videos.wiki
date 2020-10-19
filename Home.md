Welcome to the Curate-Videos wiki!

Script Name - curate-videos.sh
Orginal Author - Andy Sibthorp

Description
This script has 2 modes.

Command Line Mode
* This is the default mode of operation.
* See the usage instructions to see what can be done.  (look in the fDisplayUsage function)

Auto Mode
* This script looks for mkv and mp4 files in the directory specifed in the settings section.
* Any file names that contain a Series / Episode number string will be treated as Shows, all other files will be treated as Films.
* Films will be moved to the directory specified in the settings section.
* Shows will be moved to the directory specified in the settings section.
* Any mkv and mp4 files that are too small will be ignored (Size can be specified).
* Files bigger than a specified size will have their subtitle streams removed using mkvmerge before they are moved into the right place.
* All output is logged to a file as well as display on screen.