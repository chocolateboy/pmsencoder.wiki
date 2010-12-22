This release fixes the recent YouTube breakage, and adds a large number of new fixes and features. See the [[changelog|https://github.com/chocolateboy/pmsencoder/blob/master/Changes]] for an overview.

If you were previously using a `pmsencoder.conf` or `pmsencoder.groovy` script with PMSEncoder, it will need to be updated (and moved - see below). Updated versions of all the scripts posted on the [[forum|http://ps3mediaserver.org/forum/]] can be found [[here|https://github.com/chocolateboy/pmsencoder/tree/master/misc/scripts]]. If you've developed your own scripts, then post in the [[main thread|http://ps3mediaserver.org/forum/viewtopic.php?f=6&t=8776&start=0#p22479]] for updates.

This version adds 3 new `PMS.conf` options:

## pmsencoder.log.config

Absolute or relative (to the PMS working directory) path to a custom log4j.xml config file. To store the PMSEncoder logfile under a different name, or in a different location, copy the [[built-in config file|https://github.com/chocolateboy/pmsencoder/blob/master/src/main/resources/log4j.xml]], and adjust the appender/File parameter.

## pmsencoder.script.directory

Scripts must now be placed in a directory i.e. `pmsencoder.conf` and `pmsencoder.groovy` should be removed. Scripts must now end in `.groovy`. An absolute or relative path to a script directory can be defined with this property, otherwise, if it exists, PMSEncoder defaults to looking in the `pmsencoder` subdirectory of the PMS directory.

## pmsencoder.script.poll

Scripts can be made hot-swappable with this property. If set to an integer value n greater than 0, the script directory is polled for changes every n seconds, and, if any of the scripts are modified, they are all reloaded. This allows scripts to be developed interactively, without having to restart PMS to test every change.