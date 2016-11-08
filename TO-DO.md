This is a general list of possible directions for improvement of VAMP.

The most obvious enhancement would be adding C++ support. As I am mostly a C programmer, and C++ has greatly evolved over the years, I can only mention some changes that will be required. The most obvious is the handling of the various possible function definitions (overloading and templates).

Possible code cleanup:
VAMP began development around 2012, prior to the introduction of several features of Clang. In particular, the Tooling additions have made it easier to develop Clang tools. I haven't investigated these capabilities, but I suspect that the initial startup of VAMP could be greatly simplified (i.e. the CompilerInvocation code might be simplified). I had to add my own extension to the VAMP Rewriter class, as it was not suitable for handling nested changes (such as complex nested parenthetical expressions). The LibTooling code may contain similar support.

Alternate GUI support:
I chose Qt early on for adding GUI support. Originally, VAMP was a command-line tool consisting of two parts: vamp.cpp (providing the code instrumentation and database generation), and vamp_process.cpp (providing the post-execution analysis). The remainder of the code is mostly Qt GUI support. It should be relatively easy to port the VAMP code into a different GUI (Eclipse being a likely choice).

Expanded features:
I can envision a develop environment that would allow for project editing and building, either with the existing code base or with something like Eclipse.
