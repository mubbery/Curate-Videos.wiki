This script will organise a set of mkv and mp4 files into the desired location with an option to remove any subtitles from those files in the process using mkvmerge. The conditions for each of those actions can be set by the user.

There are 2 modes of operation:
'Command Line' mode uses the options described below. This is the default mode of operation.
'Auto' mode uses the settings defined inside the script. Those settings located after the comments section. Use the -a option to enable Auto mode. In Auto mode the script will output log files and loop several times.

Usage:
  curate-videos [OPTIONS]... {-s [DIR or FILE (Default is current dir)]...} {-t [DIR (Default is current dir)]...}

   -h   Show this help information
   -w   What If mode - Runs without actually doing anything.
   -a   Auto Mode - The script will use the user settings inside the script and iIngores all other command line options, except for -m -w options
   -e   Keep english and undetermined audio and subtitle tracks but remove all other languages
   -S   Include files with sample in the filename - Default is to skip those files.
   -o   Overwrite target file(s) -- Default is NOT overwrite
   -x   Delete source Directory / file(s) -- Default is NOT delete
   -r   Recurse Source directory -- Find files within source the specified directory and its sub-directories -- Default is NOT recurse
   -m   Manually select the tracks to include in the mkvmerge output -- Overrides -e option

   -d <number>           Depth - Limit recurse to the number of directories -- 1 = do not recurse
   -E [Path/Filename]    A file of strings used to exclude files from being processesd by mkvmerge. The files will still be moved.
   -s [FILE or DIR]      Source directory or File -- Default is current directory
   -t [DIR]              Target directory -- Default is current directory
   -f <all/shows/films>  Match using the built in filters -- See filter types below
   -T [DIR]              Temp directory for mkvmerge -- Default is current directory

Filters: This script contains the following 3 built in filters.
   all      No filters. Select all mkv and mp4 files in the specified source directory (This is the Default in command line mode)
   shows    Filter for mkv and mp4 files with filenames contain the season / episode pattern. e.g. S01E06 and similar
   films    Filter for mkv and mp4 files with filenames the does NOT contain the season / episode pattern. e.g. S01E06 and similar

NOTE: mkvmerge required for the subtitle removal function to work.
      -m requires user input. It will work with auto mode but so is not suitable for use with a cron job.

WARNING: This script will delete entire directory structures without prompting if instructed to do so. Be careful!