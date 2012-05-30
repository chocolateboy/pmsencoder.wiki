Please read the previous [[release notes]] if upgrading from a version of PMSEncoder < 1.5.0.

This release removed the need to edit PMS.conf in order to install PMSEncoder. It can now be installed simply by dropping the jar file in the plugins directory and uninstalled by removing it.

**Advanced users** who wish to experiment with different web video streaming engines can still reorder engines under Transcoding Settings -> Web Video Streaming Engines, but while the jar file is in the `plugins` folder PMSEncoder can only be disabled temporarily: it will be re-enabled and moved to the top of the list when PMS is restarted. To permanently disable PMSEncoder, remove the jar from the `plugins` folder.