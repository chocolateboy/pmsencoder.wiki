The following options can be defined in `PMS.conf` to customize PMSEncoder.

## pmsencoder.log.config <a name="pmsencoder.log.config" />

Absolute or relative (to the PMS working directory) path to a custom log4j.xml config file. To store the PMSEncoder logfile under a different name, or in a different location, copy the [[built-in config file|https://github.com/chocolateboy/pmsencoder/blob/master/src/main/resources/default_log4j.xml]], and adjust the appender/File parameter. To decrease or increase the verbosity of the logfile, change category/priority to e.g. "WARN" or "TRACE" respectively.

## pmsencoder.script.directory <a name="pmsencoder.script.directory" />

Scripts must now be placed in a directory i.e. `pmsencoder.conf` and/or `pmsencoder.groovy` should be removed. Scripts must now end in `.groovy`. An absolute or relative path to a script directory can be defined with this property; otherwise, if it exists, PMSEncoder defaults to looking in the `pmsencoder` subdirectory of the PMS working directory.

## pmsencoder.script.poll <a name="pmsencoder.script.poll" />

Scripts can be made hot-swappable with this property. If set to an integer value n greater than 1, the script directory is polled for changes every n seconds, and, if any of the scripts have been modified, they are all reloaded. This allows scripts to be developed interactively, without having to restart PMS to test every change.