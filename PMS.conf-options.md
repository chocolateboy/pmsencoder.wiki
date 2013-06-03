The following options can be defined in `PMS.conf` to customize PMSEncoder.

# PMSEncoder-specific options <a name="native" />

## pmsencoder.log.config <a name="pmsencoder.log.config" />

Absolute or relative (to the PMS working directory) path to a custom log4j.xml config file. To store the PMSEncoder logfile under a different name, or in a different location, copy the [[built-in config file|https://github.com/chocolateboy/pmsencoder/blob/1.5.x-maintenance/src/main/resources/log4j_default.xml]], and adjust the appender/File parameter. To decrease or increase the verbosity of the logfile, change category/priority to e.g. "WARN" or "TRACE" respectively.

## pmsencoder.log.directory <a name="pmsencoder.log.directory" />

By default, PMSEncoder writes to a logfile - pmsencoder.log - in the same directory that PMS uses for its [debug.log](http://www.ps3mediaserver.org/forum/viewtopic.php?f=6&t=3507&p=32731#p32731). This option allows a different directory to be specified (as an absolute path).The logfile directory is determined by checking the following values (in this order): 1) the `pmsencoder.log.directory` system property 2) the `pmsencoder.log.directory` PMS.conf option 3) the [log directory used by PMS](http://www.ps3mediaserver.org/forum/viewtopic.php?f=6&t=3507&p=32731#p32731).

## pmsencoder.script.directory <a name="pmsencoder.script.directory" />

PMSEncoder can use custom scripts, similar to [GreaseMonkey](https://secure.wikimedia.org/wikipedia/en/wiki/Greasemonkey) [userscripts](https://www.userscripts.org/), to add support for new sites. These are written in [Groovy](http://groovy.codehaus.org/) (and should have a `.groovy` extension) and can be placed in a script directory. An absolute or relative (to the PMS working directory) path to a script directory can be defined with this property; otherwise, if it exists, PMSEncoder defaults to looking in the `pmsencoder` subdirectory of the PMS [working directory](http://www.ps3mediaserver.org/forum/viewtopic.php?f=6&t=3507&p=32731#p32731).

## pmsencoder.script.poll <a name="pmsencoder.script.poll" />

Scripts can be made hot-swappable with this property. If set to an integer value n greater than 1, the script directory is polled for changes every n seconds, and, if any of the scripts have been modified, they are all reloaded. This allows scripts to be developed interactively, without having to restart PMS to test every change.

# Application settings <a name="application-settings" />

Paths and settings for interpreters, downloaders and other third-party tools that are not (necessarily) specific to PMSEncoder. Note: unless otherwise indicated, paths should point to **executables** (e.g. `/python/scripts/youtube-dl`, `C:\\Scripts\\youtube-dl.exe`), **not** directories (e.g `/python/scripts`, `C:\\Scripts`).

## Windows <a name="Windows" />

Backslashes in Windows paths should be doubled e.g.

`rtmpdump.path = C:\\Apps\\rtmpdump\\rtmpdump.exe`

In addition, third-party command-line applications should be installed in paths **without spaces** on Windows e.g.

`rtmpdump.path = C:\\Apps\\rtmpdump\\rtmpdump.exe` rather than `C:\\Program Files\\rtmpdump\\rtmpdump.exe`

## Options <a name="Options" />

* get-flash-videos.path ([site](https://code.google.com/p/get-flash-videos/))
* hls-player.path ([site](http://code.google.com/p/hls-player/))
* notify-send.path (Linux/Unix binary)
* perl.path ([site](http://www.perl.org/get.html))
* pplive.path ([site](http://pplive.en.softonic.com/))
* pplive.uri (default: http://127.0.0.1:8888)
* python.path ([site](http://www.python.org/getit/))
* rtmpdump.path ([site](http://rtmpdump.mplayerhq.hu/))
* sopcast.path ([site](http://www.sopcast.org/download/))
* sopcast.uri (default: http://127.0.0.1:8902/stream)
* vlc.path ([site](http://www.videolan.org/vlc/))
* youtube-dl.max-quality (default: [22](https://secure.wikimedia.org/wikipedia/en/wiki/YouTube#Quality_and_codecs))
* youtube-dl.path ([site](http://rg3.github.com/youtube-dl/); [Windows .exe](https://github.com/rg3/youtube-dl/raw/master/youtube-dl.exe))
