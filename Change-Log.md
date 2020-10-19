Script Name    :  curate-videos.sh
Orginal Author :  Andy Sibthorp

Description
This script has 2 modes.
#
Command Line Mode
  This is the default mode of operation.
  See the usage instructions to see what can be done.  (look in the fDisplayUsage function)
#
Auto Mode
	This script looks for mkv and mp4 files in the directory specifed in the settings section.
	Any file names that contain a Series / Episode number string will be treated as Shows, all other files will be treated as Films.
	Films will be moved to the directory specified in the settings section.
	Shows will be moved to the directory specified in the settings section.
	Any mkv and mp4 files that are too small will be ignored (Size can be specified).
	Files bigger than a specified size will have their subtitle streams removed using mkvmerge before they are moved into the right place.
	All output is logged to a file as well as display on screen.


Version : 2.6
Date    : 18/10/2020
Author  : Andy Sibthorp
Release Notes:
  Added function to exclude files using key strings. Key Strings must be saved in a file which is specified using the -E switch

Version : 2.5
Date    : 26/06/2020
Author  : Andy Sibthorp
Release Notes:
  Bug fixes for the manual mode not passing the parameters correcly.

Version : 2.4
Date    : 12/06/2020
Author  : Andy Sibthorp
Release Notes:
  Changed match filter switch from -m to -f
  Added -m option to allow for manual selection of track that are included in the mkvmerge processing. This option presents a menu so requires user interaction. Works with both file and dir, auto and commandline modes.

Version : 2.3
Date    : 08/06/2020
Author  : Andy Sibthorp
Release Notes:
  Changed the way the script handles isrunning detection. It now looks for the process using pgrep rather than a file created by the script. It also logs to the systemd journal when another instance of the script is detected.

Version : 2.2
Date    : 06/06/2020
Author  : Andy Sibthorp
Release Notes:
  Added ability to skip files with the word "sample" in the filename. The default behaviour is to skip those files but the -S option will include those files instead. Can be set in the user settings for auto mode.
  Fixed cosmetic issues with displaying source file and source path on screen / in logs.
  Fixed auto mode setting that allows for a single target directory to be used instead of the 2 directory - Films and Shows. (Turns out I didn't finish implementing it).

Version : 2.1 (Gray's Birthday Extended Edition)
Date    : 31/05/2020
Author  : Andy Sibthorp
Release Notes:
  Added option to retain english and undetermined audio and subtitle tracks but remove all other languages (Option is -e).

Version : 2.0 (Gray's Birthday Edition)
Date    : 25/05/2020
Author  : Andy Sibthorp
Release Notes:
  Significant features added. (As requested by Graham Prior)
		Command line options now avaible for those special one off runs.
	General changes
		Removed the echolog function and replaced it with a solution that catches output from anyting the script does that outputs a message. ( exec > >(tee -a "$strLogFileNameAndPath") 2>&1 )
		When mkvmerge removes the subtitles (SRT) the original file gets .WithSRT added to the filename.
		Changed some variable names to be more generic (e.g. completeddownloads are now just sources)
		Added ERROR and WARNING messages with a shit load of conditional checks.
		Pretty much a total re-write, actually.

Version : 1.4
Date    : 23/05/2020
Author  : Andy Sibthorp
Release Notes:
  Added fCheckPaths function to report if any of the paths defined in the user settings variables are invalid.
  If any paths are invalid a log file will be created at PWD titled curate-videos-ERRORS.log containing the list of invalid paths.

Version : 1.3
Date    : 14/05/2020
Author  : Andy Sibthorp
Release Notes:
	Now creates log files.
	Location for log files is be specified in the settings section.
	Number of log files to keep is be specified in the settings section.

Version : 1.2
Date    : 12/05/2020
Author  : Andy Sibthorp
Release Notes:
	Removed the step that checked if there are any subtitles in the file because mkvinfo is not good at this. This means ALL files above the specifed size will be mkvmerged even if they don't have subtitles in them.
	Now supports files not in a sub folder. Previously it was assumed all downloads what have their own subfolder but this is not 100% true.
	Moved delete phase to the end of the script.
	Cleaned up the messages

Version : 1.1
Date    : 11/05/2020
Author  : Andy Sibthorp
Release Notes-
	Added function to detect if the script is already running. (User setting strScriptIsRunningMarkerFileAndPath specifies the file and path)
	Loops multiple times until all files are gone in case more files are added after the script started.
	Limited the number of loops (User setting intLoopLimit allows you to change this)

Version : 1.0
Date    : 11/05/2020
Author  : Andy Sibthorp
Release Notes
	First production release