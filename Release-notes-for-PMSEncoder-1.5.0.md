This is an interim revision released to make ongoing enhancements available at a preliminary stage. Everything is likely to break/change in future releases, so investing time in either adding fixes/features to PMSEncoder itself, or developing non-trivial user scripts is not advised at the current time.

* Scripts are now bundled as a standard library. If you have downloaded any scripts, **they should all be removed**. If you have **developed** any scripts, please post on [the forum](http://ps3mediaserver.org/forum/viewtopic.php?f=6&t=8776#p22479) for updates.
* PMSEncoder now uses ffmpeg as the default transcoding engine. This is significantly more reliable than mencoder in most cases.
* Scripts are now executed in stages (represented by the keyword used to define the script): `begin`, `init`, `script`, `check` and `end`. The standard library has been rewritten to use stages to correctly handle dependencies.
* Global variables are now correctly handled. Application paths for downloaders and other tools can be placed in a customized version of this script and added (in **almost all cases** as the **only** script) to the script directory.

If you have written a script that has not been bundled in the standard library (located here), please post on the forum for update notes.