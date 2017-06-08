

[Desktop Entry]
Version=0.1

Name=Stats

Comment=generated program

Exec=/usr/bin/gnome-terminal -e "bash -c '/usr/local/bin/stats; bash'"

Icon=/home/itc-136/Pictures/open-source.png

Terminal=false

Type=Application

Categories=Utility;Application;

This being put into a .desktop file and opened in vim with the above code and icon is where you paste the location of your photo for your icon to appear as. It will then execute stats in the /usr/local/bin/stats.

First we logged in as root and opened a new file with vim and pasted in our code defining our variables and what to do with them via the echo command.

After this you must use chmod+x to make your new command executable 