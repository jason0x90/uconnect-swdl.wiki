I just wanted to share my experience with picking apart the uconnect software.

As everyone knows, you can easily extract the .iso and poke around and look at things, thats cool.   You might even be able to save things and "customize" it, but thats useless if you can't write an .iso where the uconnect will take it in as an upgrade.

When the uconnect does a software update, it does some ISO verification, the first 64 bytes are written with a digest hash of the file, by default, the ISO specification allows anything within the first 32768 bytes for whatever use you want, they chose to write the first 64 as a digest hash.

I recently upgraded my system to 14.05.03, and I found something very interesting that may help us open this system up to modifications. [In this file system_module_check.lua they recently changed it to allow a "ISO authentication bypass"](https://github.com/jasonswan/uconnect-swdl/blob/master/RA4/usr/share/scripts/update/installer/system_module_check.lua#L91-L102), if, according to their script, a letter "S" is on byte 128, it should allow a bypass of any hash checks.

However, I've done just that, I've made some modifications to the original ISO, packed up the iso exactly as they would "mkisofs -r -J -o swdl.iso" (As seen in the .iso distributed from the vendor) , and applied a "S" to byte 128.  And still received authentication failed. See diff here: http://puu.sh/8nvRy/717cf0a3ef.png
