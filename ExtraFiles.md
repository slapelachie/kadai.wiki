There are two important factors that make kadai so minimal, and that is the use of user selected template files and scripts.
Applications of the combination of these features can be found [here](ExtraFiles-Applications.md).

## Templates
Note: Preconfigured template files can be found in `examples/templates/`

The output of the command relies on template files for the basic layout of where the colors should be specified.
To create a template file, make a new file with the extensions `.base` and place it under `$HOME/.local/share/kadai/templates/`.

A template file can be written in any language, from shell to css.
To use the template files to their fullest, they come with multiple pre-defined variables that are generated in kadai.
The variables include
```
[background], [background_light], [foreground], [foreground_light], [color1-15]
```

These files are exported to `$HOME/.cache/kadai/themes/` for each individual theme. When a theme is applied, it gets linked to `$HOME/.cache/kadai/` under its respective name minus the `.base`

### Example: colors.sh.base
This is an example of a shell script that assigns colors to variables.
The advantage of using a shell script is being able to source it in another file (`source colors.sh`)
```
#!/bin/bash

background=[background]
background_light=[background_light]
foreground=[foreground]
foreground_dark=[foreground_dark]

color0=[color0]
color1=[color1]
color2=[color2]
color3=[color3]
color4=[color4]
color5=[color5]
color6=[color6]
color7=[color7]
color8=[color8]
color9=[color9]
color10=[color10]
color11=[color11]
color12=[color12]
color13=[color13]
color14=[color14]
color15=[color15]
```

## Postscripts
Note: For examples of postscripts look under `examples/postscripts/`

Post scripts are executables that are run on the completion of the update command.
This is really where most of the configuration of kadai will be centered around.
If the templates are used correctly, it can be used with a great combination to this scripting feature.

To create a post script, do the following:
1. Create a file with the following naming convention: `##-name`.

	 - Where `##` is a number from 00-99 (The files are run in numerical order)
 	 - Where `name` is the name of it

2. Add this file under `~/.local/share/kadai/postscripts/`
3. Make it executable (e.g. `chmod +x filename`)

### Example: 00-execute
This is an example of a basic setup for what a post script may look like.

```
#!/bin/bash
xrdb -merge "$HOME/.cache/kadai/Xdefaults"
feh --bg-fill "$HOME/.cache/kadai/image"

i3-msg reload

notify-send "Theme Updated" "Theme has been successfully updated" -t 2000
```

Note: The `Xdefaults` file is generated through a template.