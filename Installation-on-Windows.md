## Installation ##
- Download NZBGet setup for windows from [[Download Page|http://nzbget.net/download]].
- Run setup and install the program;
- Start NZBGet via start menu or desktop shortcut;
- NZBGet puts an icon into the tray area (near clock) and opens a browser window;
- In the web-interface (browser window) go to settings page:
  - Setup your login credentials in section *SECURITY*;
  - Add one or more news-servers in seciont *NEWS-SERVERS*;
  - Save settings and reload NZBGet.

Now you can add nzb-files and enjoy fast downloads with NZBGet.

## Windows Service ##
NZBGet can work as service. To install the service start batch file *nzbget-command-shell.bat* (**as administrator!**), then type the command

    nzbget -install

To start or stop the service use windows management console or a command line:

    net start NZBGet

    net stop NZBGet

To remove (uninstall) the service:

    nzbget -remove

## Post-processing scripts ##
Most scripts require *Python*. You need to download Python from http://www.python.org/ and install it. There are two versions of python: version 2.x and version 3.x. Version 2.x is the most widely used. All pp-scripts work with python 2.x. Some scripts may work with python 3.x but most will fail. 

Put scripts into ppscripts-folder (option *ScriptDir*). The scripts should then appear in NZBGet web-interface.

Check [[Catalog of post-processing scripts]] and [[Forum]].

## Updates ##
Version 15 supports automatic updates via web-interface: Settings -> SYSTEM -> Check for updates.

In a case automatic update doesn't work the update can be made manually by manually downloading and installing of a newer version over the existing installation:
- Download a newer version of NZBGet;
- Stop NZBGet if it's running;
- Install the setup over existing installation;

That's all, now you can start NZBGet. If you see messages like "Option xxx obsolete", don't worry. They just to inform you about changes in the new version. Go to settings page and click *Save all changes*. The obsolete options will be removed from config file.

## Console mode ##
NZBGet can be controlled from console. You will probably not need this on Windows since there is a nice web-interface. But still you can use batch file *nzbget-command-shell.bat* to start NZBGet console.

After starting the batch file you can use all nzbget commands (nzbget -s, nzbget -L, etc) without typing the full path to nzbget executable.

NZBGet can be used in either standalone mode which downloads a single file or as a server which is able to queue up numerous download requests.

### Standalone mode ###

    nzbget <nzb-file>

### Server mode ###
First start the nzbget-server: 

A) in console mode:

    nzbget -s 

B) or as a service (install the service first, as explained above):

    net start NZBGet 

To stop server use:

    nzbget -Q 

Depending on which frontend has been selected in the nzbget.conf file (option *OutputMode*) the server should display a message that it is ready to receive download requests (this applies only to console mode, not to daemon mode). 

When the server is running it is possible to queue up downloads. This can be done either in terminal with

    nzbget -A <nzb-file> 

or by uploading a nzb-file into server's monitor-directory (<MAINDIR>/nzb by default). 

To check the status of server start client and connect it to server:

    nzbget -C 

The client have three different (display) outputmodes, which you can select in configuration file (on client computer) or in command line. Try them:

    nzbget -o outputmode=log -C 
    nzbget -o outputmode=color -C 
    nzbget -o outputmode=curses -C 

To list files in server's queue:

    nzbget -L 

It prints something like:

    [1] nzbname\filename1.rar (50.00 MB)
    [2] nzbname\filename1.r01 (50.00 MB) 

The numbers in square braces are ID's of files in queue. They can be used in edit-command. For example to move file with ID 2 to the top of queue:

    nzbget -E T 2 

or to pause files with IDs from 10 to 20:

    nzbget -E P 10-20 

or to delete files from queue:

    nzbget -E D 3 10-15 20-21 16 

### Command line reference ###
For more information on using the program via command line see [[Command line reference]].

### Running client & server on separate machines ###
Since NZBGet communicates via TCP/IP it's possible to have a server running on one computer and control it from another computer.

## Compiling ##
If you want to compile NZBGet for Windows yourself this information is for you.

NZBGet cam ne compiled using MS Visual C++ 2005 (incl. Express) or a newer version. The project file and solution are provided. If you use MS Visual C++ 2005 Express you need to download and install Platform SDK. 

To compile the program with TLS/SSL support you need one of the libraries:
- [[OpenSSL|http://www.openssl.org]]

or
- [[GnuTLS|http://www.gnu.org/software/gnutls]].

For gzip support in web-server and web-client:
- [[zlib|http://www.zlib.net]].

For regex support:
- [[Regex for Windows|http://gnuwin32.sourceforge.net/packages/regex.htm]].
