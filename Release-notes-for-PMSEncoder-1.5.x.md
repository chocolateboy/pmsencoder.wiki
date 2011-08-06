The 1.5.x series of releases are maintenance builds released to make ongoing fixes available. Please read the notes below carefully before reporting issues.

# Prerequisites <a name="Prerequisites"></a>

As of PMSEncoder 1.5.7, versions of PS3 Media Server (PMS) older than 1.30.0 are no longer supported.

# Upgrade notes (upgrading from PMSEncoder < 1.5.0) <a name="Upgrade"></a>

* Scripts are now bundled as a standard library. If you have downloaded any scripts, **they should all be removed** (the scripts directory can be removed). Unless explicitly advised to do so, scripts should **not** be downloaded from the forum or GitHub and placed in the scripts directory (this was **never** recommended, and is now **guaranteed to break PMSEncoder**). If you have _developed_ any scripts, please post on [the forum](http://ps3mediaserver.org/forum/viewtopic.php?f=6&t=8776#p22479) for updates.
* Profiles that depend on external tools such as rtmpdump, get-flash-videos/perl &c. don't match (i.e. **won't work**) unless **paths for those tools have been defined in PMS.conf** (see [[PMS.conf options|PMS.conf options#external]]).
* PMSEncoder now uses ffmpeg as the default transcoding engine. This is significantly more reliable than mencoder in most cases.
* Scripts are now executed in stages (represented by the keyword used to define the script): `begin`, `init`, `script`, `check` and `end`. The standard library has been rewritten to use stages to correctly handle dependencies.

See the [[changelog|https://github.com/chocolateboy/pmsencoder/blob/1.5.x-maintenance/Changes]] for more details.