# Development

This wiki page guides the developers through the development of the IAS.

Before contributing to the IAS code, you must be confident with the checkout, build and run process of the IAS as explained in the [[build and run howto|Build-and-run]] wiki page.

## Programming languages

The prototype is written in java, scala and python.
- scala is more concise then java, strongly typed and offers a lot of sugar that can shorten the writing of the tool. Note that the fact that the prototype is mainly written in scala does not mean at all that the final version of the alarm system will be written in scala.
- java can be used both together with scala or alone at our best convenience
- python will be used as a scripting tool because of the great number of classes it provides out of the box and preferred to bash whenever possible

[ant](http://ant.apache.org/) is the build tool.


