## Universal installer for Linux ##
NZBGet's [[Download Page|http://nzbget.net/download]] provides installer for Linux which includes precompiled binaries for many CPU types. These binaries require Linux kernel 2.6 or later and do not have any other dependencies. The installer works on all kind of devices including desktop PCs, NAS, media players, WLAN routers, etc.

**NOTE**: There are very many variations of each supported CPU family. If it happens that the installer doesn't work on your system please report on forum.

**NOTE**: If you prefer to compile yourself see [[Installation on POSIX]].

## Automatic installation ##
- Download the installer package, you can select a specific version (for example *nzbget-15.0-testing-r1279-bin-linux.run*) or the latest version like in this example (replace *nzbget-latest* with *nzbget-testing-latest* if you want the latest testing release):

<pre>wget http://nzbget.net/download/nzbget-latest-bin-linux.run</pre>

- Start the installer from terminal:

<pre>sh nzbget-latest-bin-linux.run</pre>

## Customized installation ##
- By default NZBGet is installed into directory **nzbget** in the current directory. You can specify another directory using parameter **--destdir**:

<pre>sh nzbget-latest-bin-linux.run --destdir /path/to/install/nzbget</pre>

- CPU architecture is detected automatically by installer. If that doesn't work or if you want to prepare the installation for usage on another computer the target CPU architecture can be specified with parameter **--arch <CPU-ARCH>**:

<pre>sh nzbget-latest-bin-linux.run --arch armhf</pre>

Use parameter **-h** to get the list of supported CPU architectures.
- If you want to extract all files included within installer use parameter **--unpack**. All files including binaries for all CPU architectures will be unpacked and no post-install configuration will be performed.

## Test ##
Test the installation by starting NZBGet in console server mode. In this mode it prints status to current terminal window and you can see any errors if they happen on start:

    <nzbget-directory>/nzbget -s

If you get an error like *"Can not open terminal"* this is because NZBGet is in curses mode and it can't determine terminal configuration. You can start NZBGet in output mode **log** or **color**:

    <nzbget-directory>/nzbget -s -o outputmode=log

or set the TERM variable:

    TERM=linux <nzbget-directory>/nzbget -s

Now start a web-browser and open URL **<nowiki>http://ip-address-of-linux-machine:6789</nowiki>**. You should see NZBGet web-interface. Default login credentials are username: **nzbget**, password: **tegbzn6789**. Go to settings and check options in the *PATHS*-section.

## Starting on boot##
NZBGet can run in background as daemon (service). When starting NZBGet use command **-D** instead of **-s**:

    <nzbget-directory>/nzbget -D

You will not see any output of this command.
Add this line to the init scripts of your system. Also add a shutdown line to the shutdown scripts:

    <nzbget-directory>/nzbget -Q

## Usage ##
Please see **Usage** in [[Installation on POSIX]].

## Updates ##
When installed via universal installer NZBGet supports automatic updates via web-interface: *Settings -> SYSTEM -> Check for updates*.

In a case automatic update doesn't work the update can be made manually by downloading installer for a newer version and running it with parameter **-- destdir \</path/to/nzbget/directory>**, your existing configuration will be preserved.
