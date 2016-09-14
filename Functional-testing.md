During functional testing the program is tested as a whole. This is much like if the testing were made by a human. Although the user interface parts are not tested the core of the program is tested and how the different program components work together. When functional tests succeed that means that the tested scenarios will most likely work properly when the program is run by real users. The quality of total testing obviously depends on the amount and quality of individual tests.

**Note:** In addition to functional tests there are **unit tests**, which are not covered by this document.

# Infrastructure
The functional testing in NZBGet is controlled by scripts, which do things like:
 - automatically start nzbget binary with a specific configuration;
 - communicate with nzbget using nzbget API to control the program;
 - create test data files and nzb-files referring to them;
 - automatically start a special NNTP server, which serves test data files;
 - tell nzbget to download test nzb-files from the test NNTP server;
 - control the status of nzbget during download;
 - check if the test downloads go as expected (success, failure);
 - collect the results of all tests and represent the result summary.
 
# NServ - built-in NNTP server
NZBGet downloads from Usenet servers. However it would be unreliable and slow to use global Usenet servers for functional testing. Instead we need to do all the testing locally using our set of test files. For this purpose a simple NNTP server called **NServ** was developed.

Technically NServ is integrated into NZBGet as a sub-module. NServ is automatically controlled (started, stopped) by functional testing scripts but it can also be used standalone for other purposes such as debugging NZBGet or for speed tests of NZBGet or even other download clients. For more info see [[NServ NNTP Server]].

# Testing framework
*todo*

# Test scripts
*todo*

# Executing tests
*todo*
