**Version 6.1 (release candidate 1)** - August 2015
* Minor changes to user guides
* Add warning for computers using a decimal separator other than ".". In this case, the simulation will only run correctly if the scenario input files use the same decimal separator as the host computer. The warning message informs the user of this. GoogleCode issue #38.
* Always write the random number seed to the log. Prior to this release, provided seeds weren't written to the log. GoogleCode issue #44
* Update installer to uninstall extensions when Landis 6.1 is uninstalled. Previously the extensions weren't touched when the core-model was uninstalled. GoogleCode issue #43