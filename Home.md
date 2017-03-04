# Welcome to the CoolCommandLine wiki!

*See [[ Examples | Examples ]] or the [[ Reference | Reference ]] page for a quick start and come back later!*

The idea for this began when I could not find suitable, turnkey out of the box command line processors which could be **easily added** and **quickly used** by any project by just installing via Nuget. A majority of my command line needs were small executables which did not lend themselves to a big learning curve or implementation. Also I wanted the tool to support validation and execution of operations to be allowed by implanting a Inversion of Control fashion paradigm already baked in.

Most of the command line processors required one to create a separate class instance to be married with the processor. The problems arose when trying to figure out if something could be done using the library. Sadly the learning ramp up phase was hampered and made almost impossible when the project's information pages/wiki had little to no information to be found!

## Goals

- To create a package where the coder had to instantiate only one object and **it handled all the operations** in a seamless manner. 

- To be able to execute specific *silo* type individual operations based on the options the project specified.  

- Using Inversion of Control and Dependency Injection to allow for specific tailor made operations of the application being developed. 

- To make the system more decoupled, maintainable, consistent, end code readable, and most important quickly learnable to any developer.

- Turnkey; out of the box runnable to minimize ramp up time for small projects.

- To have a *catchy* name which could be remembered or divined months or years later to be used again. 