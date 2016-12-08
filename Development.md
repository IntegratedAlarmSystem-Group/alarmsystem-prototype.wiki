# Development

This wiki page guides the developers through the development of the IAS.

Before contributing to the IAS code, you must be confident with the checkout, build and run process of the IAS as explained in the [[build and run howto|Build-and-run]] wiki page.

## Programming languages

The prototype is written in java, scala and python.
- scala is more concise then java, strongly typed and offers a lot of sugar that can shorten the writing of the tool. Note that the fact that the prototype is mainly written in scala does not mean at all that the final version of the alarm system will be written in scala.
- java can be used both together with scala or alone at our best convenience
- python will be used as a scripting tool because of the great number of classes it provides out of the box and preferred to bash whenever possible

There are a lot of discussions about java vs scala. Each language has its own pro and cons; the reason we started with scala is mainly because:
- scala code is shorter then java that means less lines of code to write and test
- better support for abstract types (type members, values and variables)
- case classes
- concurrency support through reactors
- native support for the DSL

Java pros'
- most widely used
- a lot of available tools
- lack of experience in ALMA

The discussion about which to prefer could last forever...

[ant](http://ant.apache.org/) is the build tool.

### Python

Python is used instead of bash scripts whenever possible.

We use object oriented python capabilities. In general when a new functionality is required we write python object oriented code that the bash scripts invoke when needed. In this way python object can be re-used avoiding code duplication.

As CentOS currently ships v2.7 we stick with such version for the time being but we must consider v3.x for delivering the final version of the alarm system.