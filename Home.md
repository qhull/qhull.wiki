The pre-release of reentrant Qhull 2015.0.4 is available on github and www.qhull.org  
    git clone git@github.com:qhull/qhull.git
    http://www.qhull.org/news

It features a new reentrant library qhull_r which replaces the current qhull library.  The old libraries (w/ and w/o qh_QHpointer) remain available.

qhull_r does not use global variables.  Instead, a qhT pointer is the first argument to each procedure.  This approach was pioneered by Pete Klosterman in 2010.

The C++ interface is redone using qhull_r.  It should be easier to use.

Comments, errors, suggestions are welcome.

				--Brad

P.S.: [August 2015] The old site, http://gitorious.org/qhull, is closed.
