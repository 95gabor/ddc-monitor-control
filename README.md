# DDC monitor control scripts

## Requirements

- [ddcutil](https://github.com/rockowitz/ddcutil)
- [alsa - amixer](https://www.alsa-project.org/)

## Install

- copy [`./scripts`](./scripts) folder to a directory defined in `$PATH`
- or add [`./scripts`](./scripts) to `$PATH`

## Shortcuts

For Gnome shortcuts you can use the following script:

```bash
#!/bin/bash

shortcut_names=(volume_down volume_up volume_mute)

declare -A shortcuts

# Volume down
shortcuts["volume_down:command"]="monitor-volume-event down"
shortcuts["volume_down:binding"]="AudioLowerVolume"

# Volume up
shortcuts["volume_up:command"]="monitor-volume-event up"
shortcuts["volume_up:binding"]="AudioRaiseVolume"

# Volume mute
shortcuts["volume_mute:command"]="monitor-volume-event mute"
shortcuts["volume_mute:binding"]="AudioMute"

current_keybindings=$(gsettings get org.gnome.settings-daemon.plugins.media-keys custom-keybindings)

for name in "${shortcut_names[@]}"; do
    cmd="${shortcuts[$name:command]}"
    binding="${shortcuts[$name:binding]}"

    keybinding_path="/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/$name/"

    gsettings set "org.gnome.settings-daemon.plugins.media-keys.custom-keybinding:$keybinding_path" name "$name"
    gsettings set "org.gnome.settings-daemon.plugins.media-keys.custom-keybinding:$keybinding_path" command "$cmd"
    gsettings set "org.gnome.settings-daemon.plugins.media-keys.custom-keybinding:$keybinding_path" binding "$binding"

    if [[ "$current_keybindings" == "[]" ]]; then
        current_keybindings="['$keybinding_path']"
    elif [[ "$current_keybindings" != *"$keybinding_path"* ]]; then
        current_keybindings="${current_keybindings%]},""'$keybinding_path']"
    fi
done

gsettings set org.gnome.settings-daemon.plugins.media-keys custom-keybindings "$current_keybindings"
```
