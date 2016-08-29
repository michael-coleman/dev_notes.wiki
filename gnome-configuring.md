[Back to home](Home) | [Back to linux graphical system](linux-graphical-system)

Configuring gnome applications using GIO / gsettings / dconf 
=============================================================

Documentation
--------------

* introduction / overview to gsettings - from the perspective of gnome/gtk's C  
api - <https://developer.gnome.org/GSettings/>
* <https://developer.gnome.org/gio/unstable/GSettings.html#GSettings.description>

-----------------------------------------------------------------------------
Usage
------

Reminder for basic usage try:

    gsettings --help


e.g.

```
% gsettings list-recursively org.gnome.Terminal.Legacy.Settings
org.gnome.Terminal.Legacy.Settings new-terminal-mode 'window'
org.gnome.Terminal.Legacy.Settings menu-accelerator-enabled true
org.gnome.Terminal.Legacy.Settings tab-position 'top'
org.gnome.Terminal.Legacy.Settings confirm-close true
```

------------------------------------------------------------------------------
gsettings / dconf - definitions
--------------------------------

* [relocatable schema]
(https://developer.gnome.org/gio/stable/GSettings.html#gsettings-relocatable)  
(from the point of view of the C api)