Welcome to the Jamf-Interaction-Toolkit wiki! This wiki is a work in progress.

This fork of Jamf-Interaction-Toolkit started with version 4.0, and includes the following changes from that point in time:
* Restructure shell script
* Add support for updating Adobe Creative Cloud suite apps with RUM
* Combine all available updates into one notification
* Offload scoping from Jamf (smart groups) to local machine, via a new .py script and class that checks versions from a manifest in Jamf against system_profiler
* Optional deadline for installation
* Fixes for multiple bugs introduced by Apple's softwareupdate changes