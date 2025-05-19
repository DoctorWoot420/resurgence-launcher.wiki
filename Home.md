Not a real wiki, just a roadmap:

TBD
* Make bh config updates easier to consume
** Should we include as a patch update?
** Secondary button on main screen that shows when update is available?
* Clean up logging statements, verify proper debug mode
* Handle when game/d2.exe is removed after setup
* See if there is any detection we can do around missing c++ runtime
* Define filter blocks dynamically in qml - hardcoded in GameSettings.qml
* Update app icon, its a orangeified copy of slash still
* Introduce warning when a user adds 2 d2  folders from the same folder and/or avoid the issue with conflicting maphach/hd versions between the folders
* refactor the bh_settings change for default game/pass - thinking this moves to an http endpoint just like bh.cfg