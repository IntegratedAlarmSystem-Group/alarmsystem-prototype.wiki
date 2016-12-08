The integration area is the folder pointed by the `IAS_ROOT` environment variable whose structure of the folder is very similar to the [[structure of a module|Development#source-code-structure]].

ant installs (copies) jars, executables and libraries produced by each module in the integration area.

Pushing source codes in the github repository triggers the running of a build in jenkins (continous integration).

At the time of writing this is supported for the ESO local repsository only.
The ESO local repository is merely a mirror of the IAS repository in github.

# Test from a module

Tests must be written in the `test` folder of the module. For scala we use [ScalaTest](http://www.scalatest.org/) with FlatSpec style.

To run test type `ant test` that ultimately run `runTests.sh`.

In the current implementation, tests must be self contained i.e. they run the code and clearly shows if the tests passed or failed. ScalaTest is pretty useful in that sense as it color the text produced by the test in green for success and red for failure leaning the user defined color for the output of the process