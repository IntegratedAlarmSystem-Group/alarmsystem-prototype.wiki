The integration area is the folder pointed by the `IAS_ROOT` environment variable whose structure of the folder is very similar to the [[structure of a module|Development#source-code-structure]].

ant installs (copies) jars, executables and libraries produced by each module in the integration area.

Pushing source codes in the github repository triggers the running of a build in jenkins (continous integration).

At the time of writing this is supported for the ESO local repsository only.
The ESO local repository is merely a mirror of the IAS repository in github.