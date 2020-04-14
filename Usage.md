## Usage
To get the usage for the command, use `$ kadai --help`.
You can also the find the usage directly below.
```
usage: kadai [-h] [-v] [-q] [-g] [-i "path/to/dir"] 
			 [-p] [--override][--clear]

Generate and switch wallpaper themes

optional arguments:
  -h, --help        show this help message and exit
  -v                Verbose Logging
  -q                Allow only error logging
  -g                generate themes
  -i "path/to/dir"  the input file
  -p                Use last set theme
  --override        Override exisiting themes
  --clear           Clear all data relating to KADAI
```

## Important Note
kadai does not work out of the box, as it relies on templates and postscripts to be functional.
This is covered in depth [here](ExtraFiles.md).

## Basic commands
### The Update Command
This is the command that you would most likely be using the most.
This command should be used to update the theme.
The command is as follows.
```
$ kadai -i /path/to/file/or/directory
```
There are two ways this command can be used. The first instance is to directly apply the theme to a specified wallpaper.
This would look like
```
$ kadai -i ~/Wallpapers/a-cool-wallpaper.png
```
The other way this command could be applied is to have it pick a random wallpaper from a directory.
This would look like
```
$ kadai -i ~/Wallpapers/
```

### The Generate Command
The **update** command generates the colorschemes automatically for the wallpaper parsed.
However, if you wanted to save an extra few seconds every time the wallpaper is updated, it might be necessary to pre-generate the themes beforehand. The command to do this is as follows
```
$ kadai -gi /path/to/file/or/directory
```
The most often use-case scenario would be to pre-generate a folder of Wallpapers that will be randomly picked by the update command. This would look like
```
$ kadai -gi ~/Wallpapers/
```

### The Preserve Command
If you are a user that likes to have a consistant wallpaper, then having the same wallpaper load up is a must. Using the preserve command allows for you to load up the last used wallpaper. The command is as follows
```
$ kadai -p
```
If you've never loaded a wallpaper with kadai before, this command will fail as it relies on applying the last used wallpaper.