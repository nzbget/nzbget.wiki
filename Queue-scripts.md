## About queue scripts ##
Queue scripts are called after the download queue was changed. In the current version the queue scripts are called on defined events, described later. In the future they can be called on other events too.

To activate a queue script or multiple scripts put them into **ScriptDir**, then choose them in the option **QueueScript**.

## Writing queue scripts ##
Queue scripts are a kind of *Extension scripts*.

**Please read [[Extension scripts]] for general information about extension scripts first!**

This document describes the unique features of queue scripts.

## Configuration options ##
Like other extension scripts the scan scripts become [NZBGet configuration options](https://github.com/nzbget/nzbget/wiki/Extension-scripts#nzbget-configuration-options) (env. vars with prefix **NZBOP_**) and [Script configuration options](https://github.com/nzbget/nzbget/wiki/Extension-scripts#script-configuration-options) (env. vars with prefix **NZBPO_**) passed. In addition the information about the file currently processed is passed as well:

## Queue event information ##
- **NZBNA_DIRECTORY** - Destination directory for downloaded files.
- **NZBNA_FILENAME** - Filename of the nzb-file. If the file was added from nzb-directory this is the fullname with path. If the file was added via web-interface it contains only filename without path.
- **NZBNA_NZBNAME** - Nzb-name as displayed in web-interface.
- **NZBNA_URL** - URL if the nzb-file was fetched from an URL.
- **NZBNP_CATEGORY** - Category of nzb-file.
- **NZBNP_PRIORITY** - Priority of nzb-file.
- **NZBNA_NZBID** - IF of queue entry, can be used in RPC-calls.
- **NZBNA_EVENT** - Describes why the script was called. See below.

## Queue event type ##
In v14 there are three reason why the queue scripts are called. The event type is passed with env. var **NZBNA_EVENT** and can have following values:
- **NZB_ADDED** - after adding of nzb-file to queue;
- **FILE_DOWNLOADED** - after a file included in nzb is downloaded;
- **NZB_DOWNLOADED** - after all files in nzb are downloaded (before post-processing).

In the future the list of supported events may be extended. To avoid conflicts with future NZBGet versions the script must exit if the parameter has a value unknown to the script:

```python
if os.environ.get('NZBNA_EVENT') not in ['NZB_ADDED', 'NZB_DOWNLOADED']:
	sys.exit(0)
```

In addition to checking the parameter **NZBNA_EVENT** the script can tell NZBGet what events it is interested in, using a special event signature following the script signature:

```shell
### NZBGET QUEUE SCRIPT
### QUEUE EVENTS: NZB_ADDED, NZB_DOWNLOADED
```

That has an advantage that the script isn't called on events it can't process anyway.

## Control commands ##
*TODO*
