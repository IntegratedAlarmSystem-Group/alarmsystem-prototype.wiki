The integration area is the folder pointed by the `IAS_ROOT` environment variable whose structure of the folder is very similar to the [[structure of a module|Development#source-code-structure]].

ant installs (copies) jars, executables and libraries produced by each module in the integration area.

Pushing source codes in the github repository triggers the running of a build in jenkins (continous integration).

At the time of writing this is supported for the ESO local repsository only.
The ESO local repository is merely a mirror of the IAS repository in github.

# Test from a module

We do not accept source code changes if it is not accompanied by a proper unit testing.
Before submitting a change in the code, the user is expected to check and fixes the tests of all the modules involved (i.e not only that of the module itself). Changes in the source code and fixes in the tests must possibly be all committed together with a clear explanation in the comment.

Tests must be written in the `test` folder of the module. For scala we use [ScalaTest](http://www.scalatest.org/) with FlatSpec style.

To run test type `ant test` that ultimately run `runTests.sh`.

In the current implementation, tests must be self contained i.e. they run the code and clearly detect and reports successes and failures. ScalaTest is pretty useful in that sense as it color the output produced by the tests in green for success and red for failure leaving the user defined color for the output of the process.