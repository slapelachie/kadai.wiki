## Xdefaults
The Xdefaults setup is probably one of the most needed things for a theme engine. Adding support for Xdefaults is pretty simple and identical to adding lines to a normal Xdefaults file.

### The Template File: Xdefaults.base
```
$HOME/.local/share/kadai/templates/Xdefaults.base
```
```
*background: [background]
*.background: [background]
*foreground: [foreground]
*.foreground: [foreground]
*foreground_dark: [foreground_dark]

*color0: [color0]
*.color0: [color0]
*color1: [color1]
*.color1: [color1]
*color2: [color2]
*.color2: [color2]
*color3: [color3]
*.color3: [color3]
*color4: [color4]
*.color4: [color4]
*color5: [color5]
*.color5: [color5]
*color6: [color6]
*.color6: [color6]
*color7: [color7]
*.color7: [color7]
*color8: [color8]
*.color8: [color8]
*color9: [color9]
*.color9: [color9]
*color10: [color10]
*.color10: [color10]
*color11: [color11]
*.color11: [color11]
*color12: [color12]
*.color12: [color12]
*color13: [color13]
*.color13: [color13]
*color14: [color14]
*.color14: [color14]
*color15: [color15]
*.color15: [color15]
```

### The Post Script
```
$HOME/.local/share/kadai/postscripts/00-execute
```
```
xrdb -merge "$HOME/.cache/kadai/Xdefaults"
```

## i3-wm
As most people using this script would probably be in a desktop environment, it would make sense to add suport for you desktop environment.
If you have the Xdefaults file setup like above, setting the colors for i3-wm is easy. Jusr replace or add the following to your i3 config

### The Config File
```
$HOME/.config/i3/config
```
```
set_from_resource $font0				i3wm.font0				"pango:Roboto 10"
set_from_resource $bgcolor 				i3wm.background 		#000000
set_from_resource $inactive-bgcolor 	i3wm.background 		#000000
set_from_resource $textcolor			i3wm.foreground 		#FFFFFF
set_from_resource $inactive-textcolor	i3wm.foreground_dark 	#FFFFFF
set_from_resource $urgent-bgcolor		i3wm.color1 			#FF0000
set_from_resource $urgent-color			i3wm.color8
set_from_resource $primarycolor			i3wm.color1				#0000FF
set_from_resource $primarycolor-dark	i3wm.color9				#000099
set_from_resource $secondarycolor		i3wm.color2
set_from_resource $secondarycolor-dark	i3wm.color10

client.focused          $primarycolor		$bgcolor          $textcolor          	$secondarycolor		$primarycolor
client.unfocused        $primarycolor-dark 	$inactive-bgcolor $inactive-textcolor	$bgcolor
client.focused_inactive $primarycolor-dark 	$inactive-bgcolor $inactive-textcolor 	$bgcolor
client.urgent           $urgent-bgcolor    	$urgent-bgcolor   $textcolor          	$inactive-bgcolor	$urgent-bgcolor
```

### The Post Script
```
$HOME/.local/share/kadai/postscripts/00-execute
```
```
i3-msg reload
```

## bspwm

### The Config File
```
$HOME/.config/bspwm/bspwmrc
```
```
source $HOME/.cache/kadai/colors.sh
bspc config normal_border_color ${color1}
bspc config focused_border_color ${color9}
bspc config urgent_border_color ${color10}
bspc config presel_border_color "${color9}"
```

### The Template File: colors.sh.base
```
$HOME/.local/share/kadai/templates/colors.sh.base
```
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

### The Post Script
```
$HOME/.local/share/kadai/postscripts/00-execute
```
```
bspc wm -r
```

## spicetify
With a pre-existing theme, change the colors.ini to match loosely with the following below. This requires that you have setup the Xdefaults with kadai.

```
$HOME/.config/spicetify/Themes/[theme-name]/color.ini
```
```
[Base]
main_fg                               	= FAFAFA
secondary_fg                          	= ${xrdb:foreground:#c2c2c2}
main_bg                               	= ${xrdb:background:#000}
primary									= ${xrdb:color2:#cc2222}
sidebar_and_player_bg                 	= ${xrdb:background:#000}
cover_overlay_and_shadow              	= a2a2a2
indicator_fg_and_button_bg            	= ${xrdb:color9:#cc2222}
pressing_fg                           	= 00ff00
slider_bg                             	= 111111
sidebar_indicator_and_hover_button_bg 	= ${xrdb:color2:#aa2222}
scrollbar_fg_and_selected_row_bg      	= 212121
pressing_button_fg                    	= ${xrdb:color9:#aa2222}
pressing_button_bg                    	= ${xrdb:color9:#ff2222}
selected_button                       	= 0000ff
miscellaneous_bg                      	= ff0000
miscellaneous_hover_bg                	= 00ff00
preserve_1                            	= FFFFFF
```

## GTK
For this, I decreased the script [wpgtk](https://github.com/deviantfero/wpgtk) to a single line (for the live-reload) and used the FlatColor template found [here](https://github.com/deviantfero/wpgtk-templates). Upon downloading the templates move the FlatColor template to `$HOME/.themes/`.
If you want live-reloading, install `xsettingsd` through your package manager.

### The Theme Files
```
$HOME/.themes/FlatColor/gtk-3.20/gtk.css
```
Remove the lines containing `color[0-15]`, `color_fg` and `color_bg`.
Add to the top of the file
```
@import url("/home/[username]/.cache/kadai/gtk.css")
```

Repeat this for `$HOME/.themes/FlatColor/gtk-3.0/gtk.css`

### The Template File: gtk.css.base
```
$HOME/.local/share/kadai/templates/gtk.css.base
```
```
@define-color color0 [color0];
@define-color color1 [color1];
@define-color color2 [color2];
@define-color color3 [color3];
@define-color color4 [color4];
@define-color color5 [color5];
@define-color color6 [color6];
@define-color color7 [color7];
@define-color color8 [color8];
@define-color color9 [color9];
@define-color color10 [color10];
@define-color color11 [color11];
@define-color color12 [color12];
@define-color color13 [color13];
@define-color color14 [color14];
@define-color color15 [color15];
@define-color bg_color [background];
@define-color fg_color [foreground];
```

### The Post Script (Only needed for live-reload)
```
$HOME/.local/share/kadai/postscripts/00-execute
```
```
timeout 0.2s xsettingsd -c ~/.config/xsettings
```

### The xsettings Config
```
$HOME/.config/xsettings
```
```
Net/ThemeName "FlatColor"
```

## zathura
This uses a script that can be placed anywhere (recommended to put under `$HOME/.scripts/`).
This script also relies on the `color.sh.base` template file.

### The Script File
```
genzathurarc.sh
```
```
#!/bin/sh

source "$HOME/.cache/kadai/colors.sh"

cat <<CONF
set completion-bg "$background"
set completion-fg "$foreground"
set completion-group-bg "$background"
set completion-group-fg "$color2"
set completion-highlight-bg "$foreground"
set completion-highlight-fg "$background"
set default-bg "$background"
set default-fg "$foreground"
set inputbar-bg "$background"
set inputbar-fg "$foreground"
set notification-bg "$background"
set notification-fg "$foreground"
set notification-error-bg "$color1"
set notification-error-fg "$foreground"
set notification-warning-bg "$color1"
set notification-warning-fg "$foreground"
set statusbar-bg "$background"
set statusbar-fg "$foreground"
set index-bg "$background"
set index-fg "$foreground"
set index-active-bg "$foreground"
set index-active-fg "$background"
set render-loading-bg "$background"
set render-loading-fg "$foreground"

set smooth-scroll true
set window-title-home-tilde true
set statusbar-basename true
set selection-clipboard clipboard
CONF
```

### The Post Script
```
$HOME/.local/share/kadai/postscripts/00-execute
```
```
/path/to/genzathurarc.sh > "$HOME/.config/zathura/zathurarc"
```

## dunst
This uses a script that can be placed anywhere (recommended under `$HOME/.scripts/`). This script requires the `colors.sh.base` template.

### The Script File
```
dunst_launch.sh
```
```
#!/usr/bin/bash

source "$HOME/.cache/kadai/colors.sh"

color_bg=$background
color_fg=$foreground
color_p=$color9
color_u=$color1

killall -q dunst; dunst \
	-lb "$color_bg" -lf "$color_fg" -lfr "$color_p" -lto 5 \
	-nb "$color_bg" -nf "$color_fg" -nfr "$color_p" -nto 5 \
	-cb "$color_bg" -cf "$color_fg" -cfr "$color_u" \
	-format "<b>%s</b>\n%b" -shrink -follow "keyboard" \
   	-font "mono 10" -idle_threshold 120 \
	-geometry "350x5-10+40" &
```

### The Post Script
```
$HOME/.local/share/kadai/postscripts/00-execute
```
```
/path/to/dunst_launch &
```

## BetterDiscord
Download the files from the gist [here](https://gist.github.com/slapelachie/7752c1ee0a2be8f32f62309dc1d7e770) and place them somewhere (recommened under `$HOME/scripts/`).

### The Template File: discord-colors.css
```
$HOME/.local/share/kadai/templates/discord-color.css
```
```
:root {
	--background: [background];
	--foreground: [foreground];
	--color1: [color9];
	--interactive-active: [foreground];
	--channels-default: [foreground_dark];
	--header-primary: [foreground];
	--header-secondary: [foreground_dark];
	--text-normal: [foreground];
	--text-muted: [foreground_dark];
	--interactive-normal: [color9];
	--interactive-hover: [color9];
	--interactive-muted: [color1];
	--background-secondary: [background]; 
	--background-floating: [background];
}
```
### The Post Script
```
$HOME/.local/share/kadai/postscripts/00-execute
```
```
/path/to/xcolors-discord.sh > $HOME/.config/BetterDiscord/themes/xcolors.theme.cs
```