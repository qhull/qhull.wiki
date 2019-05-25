## Release candidate

Release candidate Qhull 2019.0.1 is available on github
* git clone git@github.com:qhull/qhull.git
* git checkout v7.3.1
* [qhull-2019.0.1.zip](http://www.qhull.org/download/qhull-2019.0.1.zip)
     ([md5sum](http://www.qhull.org/download/qhull-2019.0.1.md5sum), 
      [contents](http://www.qhull.org/download/qhull-2019.0.1.zip.md5sum))
* [qhull-2019-src-7.3.1.tgz](http://www.qhull.org/download/qhull-2019-src-7.3.1.tgz)
     ([md5sum](http://www.qhull.org/download/qhull-2019-src-7.3.1.md5sum), 
      [contents](http://www.qhull.org/download/qhull-2019-src-7.3.1.tgz.md5sum))
* [Changes.txt](https://github.com/qhull/qhull/blob/master/src/Changes.txt)
* [How to convert code to reentrant Qhull](http://www.qhull.org/html/qh-code.htm#convert)

Qhull 2019.0.1 contains improvements to logging, error reporting, and merging.
* Unknown options report an error instead of a warning.  Override with option 'Qw'
* Short or long inputs report an error instead of a warning.  Override with option 'Qa'
* Option 'TAn' stops Qhull after adding n points
* Option 'Tf' flushes each qh_fprintf for debugging segfaults
* Options '--help', '-?', and '--' display a short help message.  
* Fixed over 50 bugs (including memory corruption bugs in qh_readpoints and qh_option)
* Add C++ methods hasNext() and hasPrevious() to QhullFacet and QhullVertex
* Encourage the use of joggled input ('QJ').  
Joggled input is less precise than facet merging, but it cannot incur merge errors for highly degenerate input
* In documentation, use 'dupridge' instead of 'duplicate ridge' for ridges with more than two neighbors.  
Reserve 'duplicate ridge' for two ridges with the same vertices.
* [eg/q_benchmark](https://github.com/qhull/qhull/blob/master/eg/q_benchmark) and [eg/qtest.sh](https://github.com/qhull/qhull/blob/master/eg/qtest.sh) make multiple runs for testing,
benchmarking, and debugging Qhull.   It helps analyze intermittent errors such as seen with pinched vertices.
See [eg/q_benchmark-ok.txt](https://github.com/qhull/qhull/blob/master/eg/q_benchmark-ok.txt).
* See [Changes.txt](https://github.com/qhull/qhull/blob/master/src/Changes.txt) for additional changes.

Please convert to reentrant Qhull (libqhull_r) if you use libqhull_p or qh_QHpointer.
A new shell script, eg/make-qhull_qh.sh, recreates libqhull code from libqhull_r code.
A directory-diff is a test that the conversion was correct.

An experimental option, '[Q14](https://github.com/qhull/qhull/blob/master/html/qh-optq.htm)', merges
pinched vertices.  *Pinched vertices* are 
nearly adjacent vertices (ca. 1.0E-13 apart on the unit cube).  They are far enough
apart to avoid geometric errors, but not far enough apart to avoid topological errors.  An example
of a topological error is four facets that share the same ridge; a ridge should only have two neighboring facets. 
Qhull 2015.2 merges facets to repair these errors, but it may fail, especially for multiple pinched vertices.

The N_PINCHED section of [q_benchmark](https://github.com/qhull/qhull/blob/master/eg/q_benchmark) 
tests pinched vertices with option '[Q14](https://github.com/qhull/qhull/blob/master/html/qh-optq.htm)'.
Qhull continues to report errors for difficult cases.  Some of these inputs always fail with Qhull 2015.2.  
However, other inputs almost always succeed with Qhull 2015.2.  It addition, normal inputs for 
Qhull 2019.0.1 with 'Q14' are somewhat slower than for Qhull 2015.2.  

The q_benchmark tests of N_PINCHED indicate topological bugs in Qhull merging.  These bugs are 
unlikely to occur in practise.  Most of the troublesome inputs consist of many points 
approximately 1.0e-13 (scaled to the unit cube) from either nearby points or hyperplanes.  Such inputs lead 
to many merges that eventually fail.  Points substantially closer or further apart are OK.

A merge introduces topological constraints on subsequent merges.  These constraints 
are not understood.  Qhull needs a theory of facet and vertex merging that preserves topological 
consistency.  This is a goal for a future version of Qhull.   For a further discussion of known 
issues see [Limitations of merged facets](https://github.com/qhull/qhull/blob/master/html/qh-impre.htm).

Qhull compiles as 32-bit or 64-bit code.  As 64-bit code, Qhull's data structures nearly double
in size and reduce the effectiveness of cache memory.  This will slow down Qhull for large data sets.

## Qhull releases

Qhull 2015.2 is available on github and www.qhull.org  
* git clone git@github.com:qhull/qhull.git
* git checkout 2015.2
* http://www.qhull.org/download
* [How to convert code to reentrant Qhull](http://www.qhull.org/html/qh-code.htm#convert)

Qhull 2015.2 fixes memory leaks reported by Marcos Sandim, the Cmake build reported by Niclas Rosenvik, and the DevStudio 2012 build.  It fixes the return type of QhullLinkedList::last() and back(), and includes <iterator> as requested by Ben Boeckel.  

Qhull 2015.1 is the first release of Qhull's reentrant library, libqhull_r.   If you call Qhull from a
program, you should use libqhull_r instead of libqhull or libqhullp.  The C++ interface uses libqhull_r. 

libqhull_r does not use global variables.  Instead, a qhT pointer is the first argument to each procedure.  This approach was pioneered by Pete Klosterman in 2010.

Qhull 2015.1 fixes error QH6228 "all neighbors ... are flipped or upper Delaunay".  This error occurred rarely with nine reports.  J. Metz provided input that triggered this error.

Qhull 2015.1 includes rbox option 'Cn,r,m' to generate nearly coincident points.  This is a newly understood, bad case for Qhull.  It will be fixed in a later version of Qhull by merging facets before adding a new point.  A bounding box for Delaunay triangulations and Voronoi diagrams may alleviate the problem.  For more information, see "Nearly coincident points on an edge" in [Nearly coincident points on an edge](http://www.qhull.org/html/qh-impre.htm#limit).
  
Version 2015.0.7 cleans up Qhull's collection classes and iterators, with thanks to Filip Jares for reporting these problems.
 
Version 2015.0.6 makes it easier to remove references to exit(), stderr, and stdout from libqhull, libqhull_r, and libqhullcpp.   By redefining usermem_r.c, all references are removed except for two
instances of stderr (to initialize a null FILE* parameter) [D. Sterratt].

Version 2015.0.1 increased the maximum vertex ID and ridge ID from 16M to 4G [H. Strandenes, C. Cantwell]

Comments, errors, suggestions are welcome.

                                --Brad
