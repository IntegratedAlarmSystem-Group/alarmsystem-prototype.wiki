# How to build and run the IAS

This twiki pages explains how to build and run the IAS after you checkout the sources from the repository.

## Prerequisites

IAS is built on CentOS, v7.2 64bit, at the time of writing. We plan to upgrade the tools and the operating system until almost ready to deliver the tool in operation.

The following tools must be installed on the linux box:
* ant
* ant-contrib
* java jdk (we prefer the oracle jdk)
* [scala](http://www.scala-lang.org/)
* python 2.7 is usually installed together with the operating system

Some environment variable must be set to let the build succeed:
- `JAVA_HOME`
- `JRE_HOME`
- `SCALA_HOME`
- `IAS_ROOT`: IAS Integration area

IAS binaries will be installed in the IAS_ROOT folder. The structure of the folder is generated at build time.

In addition to that environment variables, before building the sources or runnning the IAS, you must source the `ias-bash-profile.sh` that you can find in `Tools/config`

To build the IAS, go into the main folder of the project and launch `ant build`. It will go through all the source modules, build and install.