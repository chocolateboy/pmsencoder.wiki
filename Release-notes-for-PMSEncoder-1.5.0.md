This is an interim revision released to make ongoing enhancements available at a preliminary stage. Everything is likely to break/change in future releases, so investing time in either adding fixes/features to PMSEncoder itself, or developing non-trivial user scripts is not advised at the current time.

# Known Issues <a name="Issues"></a>

## Windows
* Due to a [bug](https://sourceforge.net/tracker/?func=detail&aid=3193688&group_id=205275&atid=992986) in the bundled ffmpeg.exe in recent revisions of PMS, PMSEncoder requires a build of PMS that's < [r477](https://code.google.com/p/ps3mediaserver/source/detail?r=477) or >= [r508](https://code.google.com/p/ps3mediaserver/source/detail?r=508) i.e. use the [official beta or a post-r507 build](http://ps3mediaserver.org/forum/viewtopic.php?f=6&t=3507&start=80#p36904).
* Profiles using MPlayer as a downloader don't currently work on Windows.

# Upgrade notes <a name="Upgrade"></a>

* Scripts are now bundled as a standard library. If you have downloaded any scripts, **they should all be removed** (or the scripts directory can be removed). Unless explicitly advised to download a script from the forum or the example script directory, scripts should **not** be downloaded from GitHub and placed in the scripts directory (this was never recommended, and is now **guaranteed to break PMSEncoder**). If you have **developed** any scripts, please post on [the forum](http://ps3mediaserver.org/forum/viewtopic.php?f=6&t=8776#p22479) for updates.
* Profiles that depend on external tools such as get-flash-videos/perl do not match unless **paths for those tools have been defined in PMS.conf** (see [[PMS.conf options|PMS.conf options#external]]).
* PMSEncoder now uses ffmpeg as the default transcoding engine. This is significantly more reliable than mencoder in most cases.
* Scripts are now executed in stages (represented by the keyword used to define the script): `begin`, `init`, `script`, `check` and `end`. The standard library has been rewritten to use stages to correctly handle dependencies.

See the [[changelog|https://github.com/chocolateboy/pmsencoder/raw/master/Changes]] for more details.