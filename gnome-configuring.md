[Back to home](Home) | [Back to linux graphical system](linux-graphical-system)

Configuring gnome applications using GIO / gsettings / dconf 
=============================================================

Documentation
--------------

* introduction / overview to gsettings - from the perspective of gnome/gtk's C  
api - <https://developer.gnome.org/GSettings/>
* <https://developer.gnome.org/gio/unstable/GSettings.html#GSettings.description>

------------------------------------------------------------------------------
gsettings / dconf - definitions
--------------------------------

* [relocatable schema]
(https://developer.gnome.org/gio/stable/GSettings.html#gsettings-relocatable)  
(from the point of view of the C api)

-----------------------------------------------------------------------------
Usage 
------

Reminder for basic usage try:

    gsettings --help

### How to get all schemas related to an application and then list keys

### list-relocatable-schemas

```
% gsettings list-relocatable-schemas | grep -i terminal
org.gnome.Terminal.SettingsList
org.gnome.Terminal.Legacy.Profile
org.gnome.Terminal.Legacy.Keybindings
```

### then, non-relocatable schemas

```
michael@X54C:~/www/experiments% gsettings list-schemas | grep -i terminal                        
org.gnome.Terminal.ProfilesList
org.gnome.Terminal.Legacy.Settings
org.gnome.desktop.default-applications.terminal
```

### get keys for a non-relocatable schema

```
% gsettings list-recursively org.gnome.Terminal.Legacy.Settings
org.gnome.Terminal.Legacy.Settings new-terminal-mode 'window'
org.gnome.Terminal.Legacy.Settings menu-accelerator-enabled true
org.gnome.Terminal.Legacy.Settings tab-position 'top'
org.gnome.Terminal.Legacy.Settings confirm-close true
```

