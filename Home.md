# Use Qhull 2015.2 instead of v7.3.0

[feb'2019] -- Developer release 2018.0.1 (7.3.0) was premature.  It should 
have been placed on a branch instead of 'master'.  Besides the gcc warnings 
reported as issue #36, the code does not perform as well as the old code.   
In addition, when built under Gitbash on Windows, './qhull' and 
'./qconvex' do not print the help message.  They wait for stdin instead.

Please use tag v7.2.1 instead of #head or v7.3.0.  v7.2.1 is Qhull 2015.2 plus commits by users.
* git clone git@github.com:qhull/qhull.git
* git checkout v7.2.1

If someone knows how to move 2018.0.1 to a branch, please let me know.

Qhull 2019.1 is delayed for at least a month.

## Developer build

Qhull 2018.0.1 is available on github for libqhull_r (relocatable qhull)
* git clone git@github.com:qhull/qhull.git
* git checkout v7.3.0
* [Changes.txt](https://github.com/qhull/qhull/blob/master/src/Changes.txt)
* "Nearly coincident points" in [Limitations of merged facets](http://www.qhull.org/html/qh-impre.htm#limit)

Qhull 2018.0.1 is a developer build for pinched vertices.
*Pinched vertices* are nearly coincident vertices (ca. 1.0E-13 apart on the unit cube).  They are far enough
apart for geometric computation, but not far enough apart to prevent topological errors.  An example
of a topological error is four facets that share the same ridge; a ridge should only have two neighboring facets. 
Qhull 2015.2 merges facets to repair these errors, but it may fail, especially for multiple pinched vertices.

Qhull 2018.0.1 repairs topological errors by merging vertices as well as merging
facets.  Qhull reports an error if the vertices are too far apart to be merged, or 
if a twisted facet leads to a wide merge.  A future version of Qhull may 
avoid these topological errors by selecting other merges.

Please give Qhull 2018.0.1 a try.  It updates libqhull_r, libqhullcpp, and qhull.  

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
