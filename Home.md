The pre-release of reentrant Qhull 2015.0.7 is available on github and www.qhull.org  
* git clone git@github.com:qhull/qhull.git
* http://www.qhull.org/news

Version 2015.0.7 cleans up Qhull's collection classes and iterators, with thanks to Filip Jares for reporting these problems.
 
Version 2015.0.6 makes it easier to remove references to exit(), stderr, and stdout from libqhull, libqhull_r, and libqhullcpp.   By redefining usermem_r.c, all references are removed except for two
instances of stderr (to initialize a null FILE* parameter).

Qhull 2015 features a new reentrant library, qhull_r, which replaces the current qhull library.  The old libraries (w/ and w/o qh_QHpointer) remain available.

qhull_r does not use global variables.  Instead, a qhT pointer is the first argument to each procedure.  This approach was pioneered by Pete Klosterman in 2010.

The C++ interface was redone using qhull_r.  It should be easier to use.

Comments, errors, suggestions are welcome.

				--Brad

P.S.: The old site, http://gitorious.org/qhull, is closed.
