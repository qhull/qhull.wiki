Qhull provides eight builds: `Cmake`, `make`, `make qhullx`, `libqhull/ make`, `libqhull_r/ make`, 
`DevStudio` 32-bit and 64-bit, and `Qt Creator`.  See README.txt for usage notes.
These builds are inconsistent in what they produce.

- The *Qhull programs* are `qconvex`, `qdelaunay`, `qhalf`, `qhull`, `qvoronoi`, and `rbox`.
- The *Qhull test programs* are `testqset`, `testqset_r`, `user_eg`, `user_eg2`, and `user_eg3`. 
- The *C++ test program* is `qhulltest`.  It requires Qt to build. 
- The *Qhull shared library* is `libqhull_r.so`.
- The *Qhull static libraries* are `libqhullcpp.a`, `libqhullstatic.a`,
and `libqhullstatic_r.a`.   
- The *debug versions* of these libraries are `libqhull_rd.so`, `libqhullcpp_rd.a`, `libqhullstatic_d.a`,
and `libqhullstatic_rd.a`.  

The Qhull programs and test programs link to different versions of Qhull.

- *Non-relocatable Qhull*
is the fastest version of Qhull.  It should only be used for stand-alone programs that use Qhull
without additional user code.  The global data structure, `qhT`, is statically allocated.
  
- *Relocatable Qhull* is the most flexible version of Qhull. Relocatable Qhull is used for user
code and the C++ interface. The global data structure, `qhT`, is dynamically
allocated.  Relocatable Qhull contains the same functions as non-relocatable Qhull. The first parameter of each function is a pointer to `qhT`.  

The Qhull builds produce shared libraries, static libraries, and programs.
- `libqhull_r.so` is the shared library for relocatable Qhull.  
- `libqhullstatic.a` is the static library for non-relocatable Qhull
- `libqhullstatic_r.a` is the static library for relocatable Qhull
- `libqhullcpp.a` is the static library for the C++ interface.  It links to `libqhullstatic_r.a`.
- The Qhull programs `qconvex`, `qdelaunay`, `qhalf`, `qvoronoi`, `rbox`, and `testqset` statically link to non-relocatable Qhull.
- The Qhull programs `qhull`, `testqset_r`, and `user_eg2` statically link to relocatable Qhull.
- The test program `user_eg` dynamically links to the shared library `libqhull_r.so`.
- The C++ programs `user_eg3` and `qhulltest` statically link to `libqhullcpp` and relocatable Qhull.
- `qconvex`, `qdelaunay`, `qhalf`, `qvoronoi`, `rbox`, `user_eg`, and `user_eg2` may be linked to either relocatable or non-relocatable Qhull.

Qhull 2012.1 and earlier included a pointer version of Qhull.  They did not include 
relocatable Qhull.  The global data structure, `qhT`, was referenced through a global
pointer, `qh_qh`, thus allowing dynamic allocation.   The pointer version of Qhull, 
`libqhull_p.so`, and `libqhullstatic_p` are not supported.

Due to the pointer version of Qhull, the code for non-relocatable Qhull uses a macro `qh`
for every reference to `qhT`.   The setting `qh_QHpointer` [`user.h`] determines whether `qh`
is the global pointer `qhT *qh_qh` or the global data structure `qhT qh_qh`.  For example
```
    qh QHULLfinished= True;
```

All new code for Qhull should be written for relocatable Qhull.  

The non-relocatable version of Qhull is supported via the static library `libqhullstatic.a`.

Some of the build systems may produce non-relocatable, shared libraries: `libqhull.so`
and `libqhull_p.so`.

## Contents of each Qhull build

### Qhull's CMake build

`cmake` (CMakeLists.txt, make, make install) produces the Qhull executables, shared libraries, 
pkg-config files, and 'man' files.   The shared libraries are libqhull.so, libqhull_p.so, and libqhull_r.so.
The 'install' target copies the Qhull programs, shared and static libraries, include files, 
pkg-config files, and function documentation to 
PREFIXDIR (/usr/local/bin, /usr/local/lib, /usr/local/include/libqhull, /usr/local/include/libqhull_r, 
/usr/local/include/libqhullcpp, and /usr/local/include/libqhull/pkgconfig).  It does not copy
the qhull documentation.

````
cmake .. -DCMAKE_INSTALL_PREFIX=/usr/local && make && make install
    rm -r /usr/local/share/doc/qhull /usr/local/lib/pkgconfig/qhull* /usr/local/lib/libqhull* /usr/local/include/libqhull* /usr/local/bin/q* /usr/local/bin/rbox*
    ls -l /usr/local/bin/q* /usr/local/bin/rbox* /usr/local/include/libqhull*/* /usr/local/lib/libqhu* /usr/local/lib/pkgconfig/qhu* /usr/local/share/doc/qhull/*  /usr/local/share/man/man1/qhull.1  /usr/local/share/man/man1/rbox.1
    -rwxr-xr-x 1 bbarber 197121  497828 Aug 13 17:46  /usr/local/bin/qconvex.exe*
    -rwxr-xr-x 1 bbarber 197121  497316 Aug 13 17:46  /usr/local/bin/qdelaunay.exe*
    -rwxr-xr-x 1 bbarber 197121  497316 Aug 13 17:46  /usr/local/bin/qhalf.exe*
    -rwxr-xr-x 1 bbarber 197121  554505 Aug 13 17:46  /usr/local/bin/qhull.exe*
    -rwxr-xr-x 1 bbarber 197121  496804 Aug 13 17:46  /usr/local/bin/qvoronoi.exe*
    -rwxr-xr-x 1 bbarber 197121  507249 Aug 13 17:45  /usr/local/bin/rbox.exe*
    -rw-r--r-- 1 bbarber 197121    1457 May 24 15:59  /usr/local/include/libqhull/DEPRECATED.txt
    -rw-r--r-- 1 bbarber 197121    7740 May 21 22:00  /usr/local/include/libqhull/geom.h
    -rw-r--r-- 1 bbarber 197121   11578 May 21 22:29  /usr/local/include/libqhull/index.htm
    -rw-r--r-- 1 bbarber 197121    8011 May 21 22:00  /usr/local/include/libqhull/io.h
    -rw-r--r-- 1 bbarber 197121   61151 May 23 22:23  /usr/local/include/libqhull/libqhull.h
    -rw-r--r-- 1 bbarber 197121    8996 May 21 22:00  /usr/local/include/libqhull/mem.h
    -rw-r--r-- 1 bbarber 197121   11592 May 21 22:00  /usr/local/include/libqhull/merge.h
    -rw-r--r-- 1 bbarber 197121   11904 Jun  2 13:21  /usr/local/include/libqhull/poly.h
    -rw-r--r-- 1 bbarber 197121   14046 May 21 22:29  /usr/local/include/libqhull/qh-geom.htm
    -rw-r--r-- 1 bbarber 197121    8242 May 21 22:29  /usr/local/include/libqhull/qh-globa.htm
    -rw-r--r-- 1 bbarber 197121   14583 May 23 22:09  /usr/local/include/libqhull/qh-io.htm
    -rw-r--r-- 1 bbarber 197121    6451 May 21 22:29  /usr/local/include/libqhull/qh-mem.htm
    -rw-r--r-- 1 bbarber 197121   20402 May 21 22:29  /usr/local/include/libqhull/qh-merge.htm
    -rw-r--r-- 1 bbarber 197121   22752 May 23 22:21  /usr/local/include/libqhull/qh-poly.htm
    -rw-r--r-- 1 bbarber 197121   13157 May 21 22:29  /usr/local/include/libqhull/qh-qhull.htm
    -rw-r--r-- 1 bbarber 197121   13573 May 21 22:29  /usr/local/include/libqhull/qh-set.htm
    -rw-r--r-- 1 bbarber 197121    7304 May 21 22:29  /usr/local/include/libqhull/qh-stat.htm
    -rw-r--r-- 1 bbarber 197121    5216 May 21 22:00  /usr/local/include/libqhull/qhull_a.h
    -rw-r--r-- 1 bbarber 197121   15472 May 21 22:29  /usr/local/include/libqhull/qh-user.htm
    -rw-r--r-- 1 bbarber 197121   15614 May 21 22:00  /usr/local/include/libqhull/qset.h
    -rw-r--r-- 1 bbarber 197121     977 May 21 22:00  /usr/local/include/libqhull/random.h
    -rw-r--r-- 1 bbarber 197121   14256 May 21 22:00  /usr/local/include/libqhull/stat.h
    -rw-r--r-- 1 bbarber 197121   39430 May 23 22:32  /usr/local/include/libqhull/user.h
    -rw-r--r-- 1 bbarber 197121    8300 May 21 22:00  /usr/local/include/libqhull_r/geom_r.h
    -rw-r--r-- 1 bbarber 197121   12081 May 21 22:29  /usr/local/include/libqhull_r/index.htm
    -rw-r--r-- 1 bbarber 197121    8745 May 21 22:00  /usr/local/include/libqhull_r/io_r.h
    -rw-r--r-- 1 bbarber 197121   61960 May 21 22:00  /usr/local/include/libqhull_r/libqhull_r.h
    -rw-r--r-- 1 bbarber 197121    9377 May 21 22:00  /usr/local/include/libqhull_r/mem_r.h
    -rw-r--r-- 1 bbarber 197121   12393 May 21 22:00  /usr/local/include/libqhull_r/merge_r.h
    -rw-r--r-- 1 bbarber 197121   12625 Jun  2 13:21  /usr/local/include/libqhull_r/poly_r.h
    -rw-r--r-- 1 bbarber 197121   14306 May 21 22:29  /usr/local/include/libqhull_r/qh-geom_r.htm
    -rw-r--r-- 1 bbarber 197121    8309 May 21 22:29  /usr/local/include/libqhull_r/qh-globa_r.htm
    -rw-r--r-- 1 bbarber 197121   14835 May 21 22:29  /usr/local/include/libqhull_r/qh-io_r.htm
    -rw-r--r-- 1 bbarber 197121    6581 May 21 22:29  /usr/local/include/libqhull_r/qh-mem_r.htm
    -rw-r--r-- 1 bbarber 197121   20696 May 21 22:29  /usr/local/include/libqhull_r/qh-merge_r.htm
    -rw-r--r-- 1 bbarber 197121   23106 May 21 22:29  /usr/local/include/libqhull_r/qh-poly_r.htm
    -rw-r--r-- 1 bbarber 197121   13401 May 21 22:29  /usr/local/include/libqhull_r/qh-qhull_r.htm
    -rw-r--r-- 1 bbarber 197121   13805 May 21 22:29  /usr/local/include/libqhull_r/qh-set_r.htm
    -rw-r--r-- 1 bbarber 197121    7354 May 21 22:29  /usr/local/include/libqhull_r/qh-stat_r.htm
    -rw-r--r-- 1 bbarber 197121    5632 May 21 22:00  /usr/local/include/libqhull_r/qhull_ra.h
    -rw-r--r-- 1 bbarber 197121   15762 May 21 22:29  /usr/local/include/libqhull_r/qh-user_r.htm
    -rw-r--r-- 1 bbarber 197121   16181 May 21 22:00  /usr/local/include/libqhull_r/qset_r.h
    -rw-r--r-- 1 bbarber 197121    1115 May 21 22:00  /usr/local/include/libqhull_r/random_r.h
    -rw-r--r-- 1 bbarber 197121   13800 May 21 22:00  /usr/local/include/libqhull_r/stat_r.h
    -rw-r--r-- 1 bbarber 197121   37702 May 19 21:14  /usr/local/include/libqhull_r/user_r.h
    -rw-r--r-- 1 bbarber 197121   13103 Jul 24 18:43  /usr/local/include/libqhullcpp/Coordinates.h
    -rw-r--r-- 1 bbarber 197121    1606 May 21 22:00  /usr/local/include/libqhullcpp/functionObjects.h
    -rw-r--r-- 1 bbarber 197121    7127 Jul 24 18:31  /usr/local/include/libqhullcpp/PointCoordinates.h
    -rw-r--r-- 1 bbarber 197121    6824 May 23 10:25  /usr/local/include/libqhullcpp/Qhull.h
    -rw-r--r-- 1 bbarber 197121    2435 May 21 22:00  /usr/local/include/libqhullcpp/QhullError.h
    -rw-r--r-- 1 bbarber 197121    7779 Jun  2 12:48  /usr/local/include/libqhullcpp/QhullFacet.h
    -rw-r--r-- 1 bbarber 197121    4483 Jul 23 21:39  /usr/local/include/libqhullcpp/QhullFacetList.h
    -rw-r--r-- 1 bbarber 197121    4389 Jul 23 22:47  /usr/local/include/libqhullcpp/QhullFacetSet.h
    -rw-r--r-- 1 bbarber 197121    7105 Jul 30 13:44  /usr/local/include/libqhullcpp/QhullHyperplane.h
    -rw-r--r-- 1 bbarber 197121    8252 Jul 23 19:05  /usr/local/include/libqhullcpp/QhullIterator.h
    -rw-r--r-- 1 bbarber 197121   13010 Jul 30 18:25  /usr/local/include/libqhullcpp/QhullLinkedList.h
    -rw-r--r-- 1 bbarber 197121    8044 Jul 30 13:43  /usr/local/include/libqhullcpp/QhullPoint.h
    -rw-r--r-- 1 bbarber 197121   19274 Jul 23 21:39  /usr/local/include/libqhullcpp/QhullPoints.h
    -rw-r--r-- 1 bbarber 197121    3142 Jul 23 22:50  /usr/local/include/libqhullcpp/QhullPointSet.h
    -rw-r--r-- 1 bbarber 197121    4414 Jun  3 18:08  /usr/local/include/libqhullcpp/QhullQh.h
    -rw-r--r-- 1 bbarber 197121    5267 Jul 23 22:54  /usr/local/include/libqhullcpp/QhullRidge.h
    -rw-r--r-- 1 bbarber 197121   19837 Jul 23 22:04  /usr/local/include/libqhullcpp/QhullSet.h
    -rw-r--r-- 1 bbarber 197121     822 May 21 22:00  /usr/local/include/libqhullcpp/QhullSets.h
    -rw-r--r-- 1 bbarber 197121    1341 May 21 22:00  /usr/local/include/libqhullcpp/QhullStat.h
    -rw-r--r-- 1 bbarber 197121    5373 Jul 30 20:00  /usr/local/include/libqhullcpp/QhullUser.h
    -rw-r--r-- 1 bbarber 197121    4809 Jul 22 20:59  /usr/local/include/libqhullcpp/QhullVertex.h
    -rw-r--r-- 1 bbarber 197121    3821 Jul 23 22:54  /usr/local/include/libqhullcpp/QhullVertexSet.h
    -rw-r--r-- 1 bbarber 197121    2495 May 30 14:55  /usr/local/include/libqhullcpp/RboxPoints.h
    -rw-r--r-- 1 bbarber 197121    3456 May 28 21:54  /usr/local/include/libqhullcpp/RoadError.h
    -rw-r--r-- 1 bbarber 197121    3654 Jul 21 17:13  /usr/local/include/libqhullcpp/RoadLogEvent.h
    -rw-r--r-- 1 bbarber 197121    2303 Jul 30 19:12  /usr/local/include/libqhullcpp/RoadTest.h
    -rw-r--r-- 1 bbarber 197121  258058 Aug 13 17:46  /usr/local/lib/libqhull.dll.a
    -rw-r--r-- 1 bbarber 197121  260776 Aug 13 17:46  /usr/local/lib/libqhull_p.dll.a
    -rw-r--r-- 1 bbarber 197121  255386 Aug 13 17:45  /usr/local/lib/libqhull_r.dll.a
    -rw-r--r-- 1 bbarber 197121 1295686 Aug 13 17:46  /usr/local/lib/libqhullcpp.a
    -rw-r--r-- 1 bbarber 197121  596656 Aug 13 17:45  /usr/local/lib/libqhullstatic.a
    -rw-r--r-- 1 bbarber 197121  571684 Aug 13 17:45  /usr/local/lib/libqhullstatic_r.a
    -rw-r--r-- 1 bbarber 197121     197 Aug 13 17:54  /usr/local/lib/pkgconfig/qhull.pc
    -rw-r--r-- 1 bbarber 197121     211 Aug 13 17:54  /usr/local/lib/pkgconfig/qhull_r.pc
    -rw-r--r-- 1 bbarber 197121     200 Aug 13 17:54  /usr/local/lib/pkgconfig/qhullcpp.pc
    -rw-r--r-- 1 bbarber 197121     209 Aug 13 17:54  /usr/local/lib/pkgconfig/qhullstatic.pc
    -rw-r--r-- 1 bbarber 197121     223 Aug 13 17:54  /usr/local/lib/pkgconfig/qhullstatic_r.pc
    -rw-r--r-- 1 bbarber 197121   39219 Aug 10 19:51  /usr/local/share/man/man1/qhull.1
    -rw-r--r-- 1 bbarber 197121    4389 Aug 10 19:51  /usr/local/share/man/man1/rbox.1
````

### Qhull's Makefile build

`make` (Makefile) produces programs in the 'bin' directory, with shared and static 
libraries in the 'lib' directory.  The only shared library is libqhull_r.so 
(libqhull_r.dll if Windows).

````
Makefile  (make SO=dll)   
    ls -l ../qhull/bin/* ../qhull/lib/*
    -rwxr-xr-x 1 bbarber 197121 520831 Aug  4 23:31 ../qhull/bin/qconvex.exe*
    -rwxr-xr-x 1 bbarber 197121 520319 Aug  4 23:31 ../qhull/bin/qdelaunay.exe*
    -rwxr-xr-x 1 bbarber 197121 520831 Aug  4 23:31 ../qhull/bin/qhalf.exe*
    -rwxr-xr-x 1 bbarber 197121 558605 Aug  4 23:32 ../qhull/bin/qhull.exe*
    -rwxr-xr-x 1 bbarber 197121 519807 Aug  4 23:31 ../qhull/bin/qvoronoi.exe*
    -rwxr-xr-x 1 bbarber 197121 536647 Aug  4 23:31 ../qhull/bin/rbox.exe*
    -rwxr-xr-x 1 bbarber 197121  92292 Aug  4 23:32 ../qhull/bin/testqset.exe*
    -rwxr-xr-x 1 bbarber 197121  95858 Aug  4 23:32 ../qhull/bin/testqset_r.exe*
    -rwxr-xr-x 1 bbarber 197121  56930 Aug  4 23:32 ../qhull/bin/user_eg.exe*
    -rwxr-xr-x 1 bbarber 197121 549789 Aug  4 23:32 ../qhull/bin/user_eg2.exe*
    -rwxr-xr-x 1 bbarber 197121 763931 Aug  4 23:32 ../qhull/bin/user_eg3.exe*
    -rwxr-xr-x 1 bbarber 197121 584027 Aug  4 23:32 ../qhull/lib/libqhull_r.dll*
    -rwxr-xr-x 1 bbarber 197121 584027 Aug  4 23:32 ../qhull/lib/libqhull_r.so*
    -rwxr-xr-x 1 bbarber 197121 584027 Aug  4 23:32 ../qhull/lib/libqhull_r.so.8.0*
    -rw-r--r-- 1 bbarber 197121 271318 Aug  4 23:32 ../qhull/lib/libqhullcpp.a
    -rw-r--r-- 1 bbarber 197121 623654 Aug  4 23:31 ../qhull/lib/libqhullstatic.a
    -rw-r--r-- 1 bbarber 197121 588526 Aug  4 23:32 ../qhull/lib/libqhullstatic_r.a
````

The Makefile includes an 'install' target (see 'make help' for all targets).  It installs Qhull in
PREFIXDIR (/usr/local).  The Qhull programs are in the 'bin' directory, Qhull
libraries are in the 'lib' directory.  The pkg-config files are 'lib/pkgconfig/qhull*.pc'.
Qhull header files are in the 'include/libqhull', 'include/libqhull_r', and  'include/libqhullcpp'
directories.  Qhull documentation is in the 'share/doc/qhull' and 'share/man/man1' directories.
The 'include/libqhull' directory contains DEPRECATED.txt.

````
Makefile (make install)
    rm -r /usr/local/share/doc/qhull /usr/local/lib/pkgconfig/qhull* /usr/local/lib/libqhull* /usr/local/include/libqhull* /usr/local/bin/q* /usr/local/bin/rbox*
    ls -l /usr/local/bin/q* /usr/local/bin/rbox* /usr/local/include/libqhull*/* /usr/local/lib/libqhu* /usr/local/lib/pkgconfig/qhu* /usr/local/share/doc/qhull/*  /usr/local/share/man/man1/qhull.1  /usr/local/share/man/man1/rbox.1
    -rwxr-xr-x 1 bbarber 197121 520831 Aug  5 22:43 /usr/local/bin/qconvex.exe*
    -rwxr-xr-x 1 bbarber 197121 520319 Aug  5 22:43 /usr/local/bin/qdelaunay.exe*
    -rwxr-xr-x 1 bbarber 197121 520831 Aug  5 22:43 /usr/local/bin/qhalf.exe*
    -rwxr-xr-x 1 bbarber 197121 558605 Aug  5 22:43 /usr/local/bin/qhull.exe*
    -rwxr-xr-x 1 bbarber 197121 519807 Aug  5 22:43 /usr/local/bin/qvoronoi.exe*
    -rwxr-xr-x 1 bbarber 197121 536647 Aug  5 22:43 /usr/local/bin/rbox.exe*
    -rw-r--r-- 1 bbarber 197121   1457 Aug  5 22:43 /usr/local/include/libqhull/DEPRECATED.txt
    -rw-r--r-- 1 bbarber 197121   7740 Aug  5 22:43 /usr/local/include/libqhull/geom.h
    -rw-r--r-- 1 bbarber 197121  11578 Aug  5 22:43 /usr/local/include/libqhull/index.htm
    -rw-r--r-- 1 bbarber 197121   8011 Aug  5 22:43 /usr/local/include/libqhull/io.h
    -rw-r--r-- 1 bbarber 197121  61151 Aug  5 22:43 /usr/local/include/libqhull/libqhull.h
    -rw-r--r-- 1 bbarber 197121   8996 Aug  5 22:43 /usr/local/include/libqhull/mem.h
    -rw-r--r-- 1 bbarber 197121  11592 Aug  5 22:43 /usr/local/include/libqhull/merge.h
    -rw-r--r-- 1 bbarber 197121  11904 Aug  5 22:43 /usr/local/include/libqhull/poly.h
    -rw-r--r-- 1 bbarber 197121  14046 Aug  5 22:43 /usr/local/include/libqhull/qh-geom.htm
    -rw-r--r-- 1 bbarber 197121   8242 Aug  5 22:43 /usr/local/include/libqhull/qh-globa.htm
    -rw-r--r-- 1 bbarber 197121  14583 Aug  5 22:43 /usr/local/include/libqhull/qh-io.htm
    -rw-r--r-- 1 bbarber 197121   6451 Aug  5 22:43 /usr/local/include/libqhull/qh-mem.htm
    -rw-r--r-- 1 bbarber 197121  20402 Aug  5 22:43 /usr/local/include/libqhull/qh-merge.htm
    -rw-r--r-- 1 bbarber 197121  22752 Aug  5 22:43 /usr/local/include/libqhull/qh-poly.htm
    -rw-r--r-- 1 bbarber 197121  13157 Aug  5 22:43 /usr/local/include/libqhull/qh-qhull.htm
    -rw-r--r-- 1 bbarber 197121  13573 Aug  5 22:43 /usr/local/include/libqhull/qh-set.htm
    -rw-r--r-- 1 bbarber 197121   7304 Aug  5 22:43 /usr/local/include/libqhull/qh-stat.htm
    -rw-r--r-- 1 bbarber 197121   5216 Aug  5 22:43 /usr/local/include/libqhull/qhull_a.h
    -rw-r--r-- 1 bbarber 197121  15472 Aug  5 22:43 /usr/local/include/libqhull/qh-user.htm
    -rw-r--r-- 1 bbarber 197121  15614 Aug  5 22:43 /usr/local/include/libqhull/qset.h
    -rw-r--r-- 1 bbarber 197121    977 Aug  5 22:43 /usr/local/include/libqhull/random.h
    -rw-r--r-- 1 bbarber 197121  14256 Aug  5 22:43 /usr/local/include/libqhull/stat.h
    -rw-r--r-- 1 bbarber 197121  39430 Aug  5 22:43 /usr/local/include/libqhull/user.h
    -rw-r--r-- 1 bbarber 197121   8300 Aug  5 22:48 /usr/local/include/libqhull_r/geom_r.h
    -rw-r--r-- 1 bbarber 197121  12081 Aug  5 22:48 /usr/local/include/libqhull_r/index.htm
    -rw-r--r-- 1 bbarber 197121   8745 Aug  5 22:48 /usr/local/include/libqhull_r/io_r.h
    -rw-r--r-- 1 bbarber 197121  61960 Aug  5 22:48 /usr/local/include/libqhull_r/libqhull_r.h
    -rw-r--r-- 1 bbarber 197121   9377 Aug  5 22:48 /usr/local/include/libqhull_r/mem_r.h
    -rw-r--r-- 1 bbarber 197121  12393 Aug  5 22:48 /usr/local/include/libqhull_r/merge_r.h
    -rw-r--r-- 1 bbarber 197121  12625 Aug  5 22:48 /usr/local/include/libqhull_r/poly_r.h
    -rw-r--r-- 1 bbarber 197121  14306 Aug  5 22:48 /usr/local/include/libqhull_r/qh-geom_r.htm
    -rw-r--r-- 1 bbarber 197121   8309 Aug  5 22:48 /usr/local/include/libqhull_r/qh-globa_r.htm
    -rw-r--r-- 1 bbarber 197121  14835 Aug  5 22:48 /usr/local/include/libqhull_r/qh-io_r.htm
    -rw-r--r-- 1 bbarber 197121   6581 Aug  5 22:48 /usr/local/include/libqhull_r/qh-mem_r.htm
    -rw-r--r-- 1 bbarber 197121  20696 Aug  5 22:48 /usr/local/include/libqhull_r/qh-merge_r.htm
    -rw-r--r-- 1 bbarber 197121  23106 Aug  5 22:48 /usr/local/include/libqhull_r/qh-poly_r.htm
    -rw-r--r-- 1 bbarber 197121  13401 Aug  5 22:48 /usr/local/include/libqhull_r/qh-qhull_r.htm
    -rw-r--r-- 1 bbarber 197121  13805 Aug  5 22:48 /usr/local/include/libqhull_r/qh-set_r.htm
    -rw-r--r-- 1 bbarber 197121   7354 Aug  5 22:48 /usr/local/include/libqhull_r/qh-stat_r.htm
    -rw-r--r-- 1 bbarber 197121   5632 Aug  5 22:48 /usr/local/include/libqhull_r/qhull_ra.h
    -rw-r--r-- 1 bbarber 197121  15762 Aug  5 22:48 /usr/local/include/libqhull_r/qh-user_r.htm
    -rw-r--r-- 1 bbarber 197121  16181 Aug  5 22:48 /usr/local/include/libqhull_r/qset_r.h
    -rw-r--r-- 1 bbarber 197121   1115 Aug  5 22:48 /usr/local/include/libqhull_r/random_r.h
    -rw-r--r-- 1 bbarber 197121  13800 Aug  5 22:48 /usr/local/include/libqhull_r/stat_r.h
    -rw-r--r-- 1 bbarber 197121  37702 Aug  5 22:48 /usr/local/include/libqhull_r/user_r.h
    -rw-r--r-- 1 bbarber 197121  13103 Aug  5 22:43 /usr/local/include/libqhullcpp/Coordinates.h
    -rw-r--r-- 1 bbarber 197121   1606 Aug  5 22:43 /usr/local/include/libqhullcpp/functionObjects.h
    -rw-r--r-- 1 bbarber 197121   7127 Aug  5 22:43 /usr/local/include/libqhullcpp/PointCoordinates.h
    -rw-r--r-- 1 bbarber 197121   6824 Aug  5 22:43 /usr/local/include/libqhullcpp/Qhull.h
    -rw-r--r-- 1 bbarber 197121   2435 Aug  5 22:43 /usr/local/include/libqhullcpp/QhullError.h
    -rw-r--r-- 1 bbarber 197121   7779 Aug  5 22:43 /usr/local/include/libqhullcpp/QhullFacet.h
    -rw-r--r-- 1 bbarber 197121   4483 Aug  5 22:43 /usr/local/include/libqhullcpp/QhullFacetList.h
    -rw-r--r-- 1 bbarber 197121   4389 Aug  5 22:43 /usr/local/include/libqhullcpp/QhullFacetSet.h
    -rw-r--r-- 1 bbarber 197121   7105 Aug  5 22:43 /usr/local/include/libqhullcpp/QhullHyperplane.h
    -rw-r--r-- 1 bbarber 197121   8252 Aug  5 22:43 /usr/local/include/libqhullcpp/QhullIterator.h
    -rw-r--r-- 1 bbarber 197121  13010 Aug  5 22:43 /usr/local/include/libqhullcpp/QhullLinkedList.h
    -rw-r--r-- 1 bbarber 197121   8044 Aug  5 22:43 /usr/local/include/libqhullcpp/QhullPoint.h
    -rw-r--r-- 1 bbarber 197121  19274 Aug  5 22:43 /usr/local/include/libqhullcpp/QhullPoints.h
    -rw-r--r-- 1 bbarber 197121   3142 Aug  5 22:43 /usr/local/include/libqhullcpp/QhullPointSet.h
    -rw-r--r-- 1 bbarber 197121   4414 Aug  5 22:43 /usr/local/include/libqhullcpp/QhullQh.h
    -rw-r--r-- 1 bbarber 197121   5267 Aug  5 22:43 /usr/local/include/libqhullcpp/QhullRidge.h
    -rw-r--r-- 1 bbarber 197121  19837 Aug  5 22:43 /usr/local/include/libqhullcpp/QhullSet.h
    -rw-r--r-- 1 bbarber 197121    822 Aug  5 22:43 /usr/local/include/libqhullcpp/QhullSets.h
    -rw-r--r-- 1 bbarber 197121   1341 Aug  5 22:43 /usr/local/include/libqhullcpp/QhullStat.h
    -rw-r--r-- 1 bbarber 197121   5373 Aug  5 22:43 /usr/local/include/libqhullcpp/QhullUser.h
    -rw-r--r-- 1 bbarber 197121   4809 Aug  5 22:43 /usr/local/include/libqhullcpp/QhullVertex.h
    -rw-r--r-- 1 bbarber 197121   3821 Aug  5 22:43 /usr/local/include/libqhullcpp/QhullVertexSet.h
    -rw-r--r-- 1 bbarber 197121   2495 Aug  5 22:43 /usr/local/include/libqhullcpp/RboxPoints.h
    -rw-r--r-- 1 bbarber 197121   3456 Aug  5 22:43 /usr/local/include/libqhullcpp/RoadError.h
    -rw-r--r-- 1 bbarber 197121   3654 Aug  5 22:43 /usr/local/include/libqhullcpp/RoadLogEvent.h
    -rw-r--r-- 1 bbarber 197121   2303 Aug  5 22:43 /usr/local/include/libqhullcpp/RoadTest.h
    -rwxr-xr-x 1 bbarber 197121 584027 Aug  5 22:43 /usr/local/lib/libqhull_r.dll*
    -rwxr-xr-x 1 bbarber 197121 584027 Aug  5 22:43 /usr/local/lib/libqhull_r.so*
    -rwxr-xr-x 1 bbarber 197121 584027 Aug  5 22:43 /usr/local/lib/libqhull_r.so.8.0*
    -rw-r--r-- 1 bbarber 197121 271318 Aug  5 22:43 /usr/local/lib/libqhullcpp.a
    -rw-r--r-- 1 bbarber 197121 623654 Aug  5 22:43 /usr/local/lib/libqhullstatic.a
    -rw-r--r-- 1 bbarber 197121 588526 Aug  5 22:43 /usr/local/lib/libqhullstatic_r.a
    -rw-r--r-- 1 bbarber 197121    172 Aug  5 22:43 /usr/local/lib/pkgconfig/qhull_r.pc
    -rw-r--r-- 1 bbarber 197121    175 Aug  5 22:43 /usr/local/lib/pkgconfig/qhullcpp.pc
    -rw-r--r-- 1 bbarber 197121    184 Aug  5 22:43 /usr/local/lib/pkgconfig/qhullstatic.pc
    -rw-r--r-- 1 bbarber 197121    190 Aug  5 22:43 /usr/local/lib/pkgconfig/qhullstatic_r.pc
    -rw-r--r-- 1 bbarber 197121  46538 Aug  5 22:43 /usr/local/share/doc/qhull/index.htm
    -rw-r--r-- 1 bbarber 197121  23924 Aug  5 22:43 /usr/local/share/doc/qhull/normal_voronoi_knauss_oesterle.jpg
    -rw-r--r-- 1 bbarber 197121  28328 Aug  5 22:43 /usr/local/share/doc/qhull/qconvex.htm
    -rw-r--r-- 1 bbarber 197121  18945 Aug  5 22:43 /usr/local/share/doc/qhull/qdelau_f.htm
    -rw-r--r-- 1 bbarber 197121  29029 Aug  5 22:43 /usr/local/share/doc/qhull/qdelaun.htm
    -rw-r--r-- 1 bbarber 197121  50192 Aug  5 22:43 /usr/local/share/doc/qhull/qh_findbestfacet-drielsma.pdf
    -rw-r--r-- 1 bbarber 197121   4372 Aug  5 22:43 /usr/local/share/doc/qhull/qh--4d.gif
    -rw-r--r-- 1 bbarber 197121  30216 Aug  5 22:43 /usr/local/share/doc/qhull/qhalf.htm
    -rw-r--r-- 1 bbarber 197121  79373 Aug  5 22:43 /usr/local/share/doc/qhull/qh-code.htm
    -rw-r--r-- 1 bbarber 197121   2946 Aug  5 22:43 /usr/local/share/doc/qhull/qh--cone.gif
    -rw-r--r-- 1 bbarber 197121   3772 Aug  5 22:43 /usr/local/share/doc/qhull/qh--dt.gif
    -rw-r--r-- 1 bbarber 197121  31924 Aug  5 22:43 /usr/local/share/doc/qhull/qh-eg.htm
    -rw-r--r-- 1 bbarber 197121  58367 Aug  5 22:43 /usr/local/share/doc/qhull/qh-faq.htm
    -rw-r--r-- 1 bbarber 197121    318 Aug  5 22:43 /usr/local/share/doc/qhull/qh--geom.gif
    -rw-r--r-- 1 bbarber 197121   6098 Aug  5 22:43 /usr/local/share/doc/qhull/qh-get.htm
    -rw-r--r-- 1 bbarber 197121   2537 Aug  5 22:43 /usr/local/share/doc/qhull/qh--half.gif
    -rw-r--r-- 1 bbarber 197121  40697 Aug  5 22:43 /usr/local/share/doc/qhull/qh-impre.htm
    -rw-r--r-- 1 bbarber 197121  12481 Aug  5 22:43 /usr/local/share/doc/qhull/qh-optc.htm
    -rw-r--r-- 1 bbarber 197121  34129 Aug  5 22:43 /usr/local/share/doc/qhull/qh-optf.htm
    -rw-r--r-- 1 bbarber 197121  11554 Aug  5 22:43 /usr/local/share/doc/qhull/qh-optg.htm
    -rw-r--r-- 1 bbarber 197121  16197 Aug  5 22:43 /usr/local/share/doc/qhull/qh-opto.htm
    -rw-r--r-- 1 bbarber 197121  10439 Aug  5 22:43 /usr/local/share/doc/qhull/qh-optp.htm
    -rw-r--r-- 1 bbarber 197121  38516 Aug  5 22:43 /usr/local/share/doc/qhull/qh-optq.htm
    -rw-r--r-- 1 bbarber 197121  13409 Aug  5 22:43 /usr/local/share/doc/qhull/qh-optt.htm
    -rw-r--r-- 1 bbarber 197121  19454 Aug  5 22:43 /usr/local/share/doc/qhull/qh-quick.htm
    -rw-r--r-- 1 bbarber 197121   3875 Aug  5 22:43 /usr/local/share/doc/qhull/qh--rand.gif
    -rw-r--r-- 1 bbarber 197121  19758 Aug  5 22:43 /usr/local/share/doc/qhull/qhull.htm
    -rw-r--r-- 1 bbarber 197121  40259 Aug  5 22:43 /usr/local/share/doc/qhull/qhull.man
    -rw-r--r-- 1 bbarber 197121  52202 Aug  5 22:43 /usr/local/share/doc/qhull/qhull.txt
    -rw-r--r-- 1 bbarber 197121  12168 Aug  5 22:43 /usr/local/share/doc/qhull/qhull-cpp.xml
    -rw-r--r-- 1 bbarber 197121  18075 Aug  5 22:43 /usr/local/share/doc/qhull/qvoron_f.htm
    -rw-r--r-- 1 bbarber 197121  29418 Aug  5 22:43 /usr/local/share/doc/qhull/qvoronoi.htm
    -rw-r--r-- 1 bbarber 197121  10018 Aug  5 22:43 /usr/local/share/doc/qhull/rbox.htm
    -rw-r--r-- 1 bbarber 197121   4565 Aug  5 22:43 /usr/local/share/doc/qhull/rbox.man
    -rw-r--r-- 1 bbarber 197121   5413 Aug  5 22:43 /usr/local/share/doc/qhull/rbox.txt
    -rw-r--r-- 1 bbarber 197121  40259 Aug  5 22:43 /usr/local/share/man/man1/qhull.1
    -rw-r--r-- 1 bbarber 197121   4565 Aug  5 22:43 /usr/local/share/man/man1/rbox.1
````

### Qhull's simplified builds

Three simplified builds are provided for Qhull.  

`make qhullx` produces the Qhull programs as well as testqset and testqset_r in the 'bin' directory.  
These files are the same as in the 'make' build (i.e., they are built from the same .o files).

````
Makefile (make qhullx)
    ls -l ../qhull/bin/*
    -rwxr-xr-x 1 bbarber 197121  632656 Jul 12  2009  ../qhull/bin/msvcr80.dll*
    -rwxr-xr-x 1 bbarber 197121  520831 Aug 11 18:57  ../qhull/bin/qconvex.exe*
    -rwxr-xr-x 1 bbarber 197121  520319 Aug 11 18:57  ../qhull/bin/qdelaunay.exe*
    -rwxr-xr-x 1 bbarber 197121  520831 Aug 11 18:57  ../qhull/bin/qhalf.exe*
    -rwxr-xr-x 1 bbarber 197121  558605 Aug 11 18:57  ../qhull/bin/qhull.exe*
    -rwxr-xr-x 1 bbarber 197121  519807 Aug 11 18:57  ../qhull/bin/qvoronoi.exe*
    -rwxr-xr-x 1 bbarber 197121  536647 Aug 11 18:57  ../qhull/bin/rbox.exe*
    -rwxr-xr-x 1 bbarber 197121   92292 Aug 11 18:57  ../qhull/bin/testqset.exe*
    -rwxr-xr-x 1 bbarber 197121   95858 Aug 11 18:57  ../qhull/bin/testqset_r.exe*
````

`src/libqhull/Makefile` produces the Qhull
programs as well as testqset and libqhullstatic.a.  The programs and library use non-relocatable Qhull.
The 'install' target copies the Qhull programs,
static library, include files, pkg-config file, and Qhull documentation to
PREFIXDIR (/usr/local/bin, /usr/local/lib, /usr/local/include/libqhull, /usr/local/include/libqhull/pkgconfig, 
and '/usr/local/share/doc/qhull)'.  The 'include/libqhull' directory contains DEPRECATED.txt.

````
src/libqhull/Makefile (make SO=dll, make install)
    rm -r /usr/local/share/doc/qhull /usr/local/lib/pkgconfig/qhull* /usr/local/lib/libqhull* /usr/local/include/libqhull* /usr/local/bin/q* /usr/local/bin/rbox*
    ls -l /usr/local/bin/q* /usr/local/bin/rbox* /usr/local/include/libqhull*/* /usr/local/lib/libqhu* /usr/local/lib/pkgconfig/qhu* /usr/local/share/doc/qhull/*  /usr/local/share/man/man1/qhull.1  /usr/local/share/man/man1/rbox.1
    -rwxr-xr-x 1 bbarber 197121 520831 Aug  6 21:56 /usr/local/bin/qconvex.exe*
    -rwxr-xr-x 1 bbarber 197121 520319 Aug  6 21:56 /usr/local/bin/qdelaunay.exe*
    -rwxr-xr-x 1 bbarber 197121 520831 Aug  6 21:56 /usr/local/bin/qhalf.exe*
    -rwxr-xr-x 1 bbarber 197121 524445 Aug  6 21:56 /usr/local/bin/qhull.exe*
    -rwxr-xr-x 1 bbarber 197121 519807 Aug  6 21:56 /usr/local/bin/qvoronoi.exe*
    -rwxr-xr-x 1 bbarber 197121 536647 Aug  6 21:56 /usr/local/bin/rbox.exe*
    -rw-r--r-- 1 bbarber 197121   1457 May 24 15:59 /usr/local/include/libqhull/DEPRECATED.txt
    -rw-r--r-- 1 bbarber 197121   7740 Aug  6 21:56 /usr/local/include/libqhull/geom.h
    -rw-r--r-- 1 bbarber 197121   8011 Aug  6 21:56 /usr/local/include/libqhull/io.h
    -rw-r--r-- 1 bbarber 197121  61151 Aug  6 21:56 /usr/local/include/libqhull/libqhull.h
    -rw-r--r-- 1 bbarber 197121   8996 Aug  6 21:56 /usr/local/include/libqhull/mem.h
    -rw-r--r-- 1 bbarber 197121  11592 Aug  6 21:56 /usr/local/include/libqhull/merge.h
    -rw-r--r-- 1 bbarber 197121  11904 Aug  6 21:56 /usr/local/include/libqhull/poly.h
    -rw-r--r-- 1 bbarber 197121   5216 Aug  6 21:56 /usr/local/include/libqhull/qhull_a.h
    -rw-r--r-- 1 bbarber 197121  15614 Aug  6 21:56 /usr/local/include/libqhull/qset.h
    -rw-r--r-- 1 bbarber 197121    977 Aug  6 21:56 /usr/local/include/libqhull/random.h
    -rw-r--r-- 1 bbarber 197121  14256 Aug  6 21:56 /usr/local/include/libqhull/stat.h
    -rw-r--r-- 1 bbarber 197121  39430 Aug  6 21:56 /usr/local/include/libqhull/user.h
    -rw-r--r-- 1 bbarber 197121 623654 Aug  6 21:56 /usr/local/lib/libqhullstatic.a
    -rw-r--r-- 1 bbarber 197121    193 Aug  6 21:56 /usr/local/lib/pkgconfig/qhullstatic.pc
    -rw-r--r-- 1 bbarber 197121  46538 May 21 22:29 /usr/local/share/doc/qhull/index.htm
    -rw-r--r-- 1 bbarber 197121  23924 Nov 21  2006 /usr/local/share/doc/qhull/normal_voronoi_knauss_oesterle.jpg
    -rw-r--r-- 1 bbarber 197121  28328 Jun  2 14:04 /usr/local/share/doc/qhull/qconvex.htm
    -rw-r--r-- 1 bbarber 197121  18945 May 21 22:29 /usr/local/share/doc/qhull/qdelau_f.htm
    -rw-r--r-- 1 bbarber 197121  29029 May 23 18:47 /usr/local/share/doc/qhull/qdelaun.htm
    -rw-r--r-- 1 bbarber 197121  50192 Jun 20  2019 /usr/local/share/doc/qhull/qh_findbestfacet-drielsma.pdf
    -rw-r--r-- 1 bbarber 197121   4372 May 12  2002 /usr/local/share/doc/qhull/qh--4d.gif
    -rw-r--r-- 1 bbarber 197121  30216 May 21 22:29 /usr/local/share/doc/qhull/qhalf.htm
    -rw-r--r-- 1 bbarber 197121  79373 Jul 28 18:14 /usr/local/share/doc/qhull/qh-code.htm
    -rw-r--r-- 1 bbarber 197121   2946 May 12  2002 /usr/local/share/doc/qhull/qh--cone.gif
    -rw-r--r-- 1 bbarber 197121   3772 May 12  2002 /usr/local/share/doc/qhull/qh--dt.gif
    -rw-r--r-- 1 bbarber 197121  31924 Jun  4 15:05 /usr/local/share/doc/qhull/qh-eg.htm
    -rw-r--r-- 1 bbarber 197121  58367 Jun  4 15:05 /usr/local/share/doc/qhull/qh-faq.htm
    -rw-r--r-- 1 bbarber 197121    318 May 12  2002 /usr/local/share/doc/qhull/qh--geom.gif
    -rw-r--r-- 1 bbarber 197121   6098 Jul 29 17:36 /usr/local/share/doc/qhull/qh-get.htm
    -rw-r--r-- 1 bbarber 197121   2537 May 12  2002 /usr/local/share/doc/qhull/qh--half.gif
    -rw-r--r-- 1 bbarber 197121  40697 May 21 22:29 /usr/local/share/doc/qhull/qh-impre.htm
    -rw-r--r-- 1 bbarber 197121  12481 May 21 22:29 /usr/local/share/doc/qhull/qh-optc.htm
    -rw-r--r-- 1 bbarber 197121  34129 Jun  4 15:04 /usr/local/share/doc/qhull/qh-optf.htm
    -rw-r--r-- 1 bbarber 197121  11554 May 21 22:29 /usr/local/share/doc/qhull/qh-optg.htm
    -rw-r--r-- 1 bbarber 197121  16197 May 21 22:29 /usr/local/share/doc/qhull/qh-opto.htm
    -rw-r--r-- 1 bbarber 197121  10439 May 21 22:29 /usr/local/share/doc/qhull/qh-optp.htm
    -rw-r--r-- 1 bbarber 197121  38516 May 21 22:29 /usr/local/share/doc/qhull/qh-optq.htm
    -rw-r--r-- 1 bbarber 197121  13409 Jun  4 15:05 /usr/local/share/doc/qhull/qh-optt.htm
    -rw-r--r-- 1 bbarber 197121  19454 May 21 22:29 /usr/local/share/doc/qhull/qh-quick.htm
    -rw-r--r-- 1 bbarber 197121   3875 May 12  2002 /usr/local/share/doc/qhull/qh--rand.gif
    -rw-r--r-- 1 bbarber 197121  19758 May 21 22:29 /usr/local/share/doc/qhull/qhull.htm
    -rw-r--r-- 1 bbarber 197121  40259 Jun 13  2019 /usr/local/share/doc/qhull/qhull.man
    -rw-r--r-- 1 bbarber 197121  52202 Jun 13  2019 /usr/local/share/doc/qhull/qhull.txt
    -rw-r--r-- 1 bbarber 197121  12168 May 21 22:29 /usr/local/share/doc/qhull/qhull-cpp.xml
    -rw-r--r-- 1 bbarber 197121  18075 May 21 22:29 /usr/local/share/doc/qhull/qvoron_f.htm
    -rw-r--r-- 1 bbarber 197121  29418 Jun  4 14:16 /usr/local/share/doc/qhull/qvoronoi.htm
    -rw-r--r-- 1 bbarber 197121  10018 Apr 26  2019 /usr/local/share/doc/qhull/rbox.htm
    -rw-r--r-- 1 bbarber 197121   4565 Jan  2  2016 /usr/local/share/doc/qhull/rbox.man
    -rw-r--r-- 1 bbarber 197121   5413 Jan  1  2016 /usr/local/share/doc/qhull/rbox.txt
    -rw-r--r-- 1 bbarber 197121  40259 Jun 13  2019 /usr/local/share/man/man1/qhull.1
    -rw-r--r-- 1 bbarber 197121   4565 Jan  2  2016 /usr/local/share/man/man1/rbox.1
````

`src/libqhull_r/Makefile` produces the Qhull
programs as well as testqset_r and libqhullstatic_r.a.  The programs and library use relocatable Qhull.
The 'install' target copies the Qhull programs,
static library, include files, pkg-config files, and Qhull documentation to
PREFIXDIR (/usr/local/bin, /usr/local/lib, /usr/local/include/libqhull, /usr/local/include/libqhull/pkgconfig, 
and '/usr/local/share/doc/qhull)'.  

````
src/libqhull_r/Makefile (make SO=dll, make install)
    rm -r /usr/local/share/doc/qhull /usr/local/lib/pkgconfig/qhull* /usr/local/lib/libqhull* /usr/local/include/libqhull* /usr/local/bin/q* /usr/local/bin/rbox*
    ls -l /usr/local/bin/q* /usr/local/bin/rbox* /usr/local/include/libqhull*/* /usr/local/lib/libqhu* /usr/local/lib/pkgconfig/qhu* /usr/local/share/doc/qhull/*  /usr/local/share/man/man1/qhull.1  /usr/local/share/man/man1/rbox.1
    -rwxr-xr-x 1 bbarber 197121 554991 Aug  5 22:59 /usr/local/bin/qconvex.exe*
    -rwxr-xr-x 1 bbarber 197121 554479 Aug  5 22:59 /usr/local/bin/qdelaunay.exe*
    -rwxr-xr-x 1 bbarber 197121 554479 Aug  5 22:59 /usr/local/bin/qhalf.exe*
    -rwxr-xr-x 1 bbarber 197121 558605 Aug  5 22:59 /usr/local/bin/qhull.exe*
    -rwxr-xr-x 1 bbarber 197121 553967 Aug  5 22:59 /usr/local/bin/qvoronoi.exe*
    -rwxr-xr-x 1 bbarber 197121 570779 Aug  5 22:59 /usr/local/bin/rbox.exe*
    -rw-r--r-- 1 bbarber 197121   8300 Aug  5 22:59 /usr/local/include/libqhull_r/geom_r.h
    -rw-r--r-- 1 bbarber 197121  12081 Aug  5 22:48 /usr/local/include/libqhull_r/index.htm
    -rw-r--r-- 1 bbarber 197121   8745 Aug  5 22:59 /usr/local/include/libqhull_r/io_r.h
    -rw-r--r-- 1 bbarber 197121  61960 Aug  5 22:59 /usr/local/include/libqhull_r/libqhull_r.h
    -rw-r--r-- 1 bbarber 197121   9377 Aug  5 22:59 /usr/local/include/libqhull_r/mem_r.h
    -rw-r--r-- 1 bbarber 197121  12393 Aug  5 22:59 /usr/local/include/libqhull_r/merge_r.h
    -rw-r--r-- 1 bbarber 197121  12625 Aug  5 22:59 /usr/local/include/libqhull_r/poly_r.h
    -rw-r--r-- 1 bbarber 197121  14306 Aug  5 22:48 /usr/local/include/libqhull_r/qh-geom_r.htm
    -rw-r--r-- 1 bbarber 197121   8309 Aug  5 22:48 /usr/local/include/libqhull_r/qh-globa_r.htm
    -rw-r--r-- 1 bbarber 197121  14835 Aug  5 22:48 /usr/local/include/libqhull_r/qh-io_r.htm
    -rw-r--r-- 1 bbarber 197121   6581 Aug  5 22:48 /usr/local/include/libqhull_r/qh-mem_r.htm
    -rw-r--r-- 1 bbarber 197121  20696 Aug  5 22:48 /usr/local/include/libqhull_r/qh-merge_r.htm
    -rw-r--r-- 1 bbarber 197121  23106 Aug  5 22:48 /usr/local/include/libqhull_r/qh-poly_r.htm
    -rw-r--r-- 1 bbarber 197121  13401 Aug  5 22:48 /usr/local/include/libqhull_r/qh-qhull_r.htm
    -rw-r--r-- 1 bbarber 197121  13805 Aug  5 22:48 /usr/local/include/libqhull_r/qh-set_r.htm
    -rw-r--r-- 1 bbarber 197121   7354 Aug  5 22:48 /usr/local/include/libqhull_r/qh-stat_r.htm
    -rw-r--r-- 1 bbarber 197121   5632 Aug  5 22:59 /usr/local/include/libqhull_r/qhull_ra.h
    -rw-r--r-- 1 bbarber 197121  15762 Aug  5 22:48 /usr/local/include/libqhull_r/qh-user_r.htm
    -rw-r--r-- 1 bbarber 197121  16181 Aug  5 22:59 /usr/local/include/libqhull_r/qset_r.h
    -rw-r--r-- 1 bbarber 197121   1115 Aug  5 22:59 /usr/local/include/libqhull_r/random_r.h
    -rw-r--r-- 1 bbarber 197121  13800 Aug  5 22:59 /usr/local/include/libqhull_r/stat_r.h
    -rw-r--r-- 1 bbarber 197121  37702 Aug  5 22:59 /usr/local/include/libqhull_r/user_r.h
    -rw-r--r-- 1 bbarber 197121 588526 Aug  5 22:59 /usr/local/lib/libqhullstatic_r.a
    -rw-r--r-- 1 bbarber 197121    207 Aug  5 22:59 /usr/local/lib/pkgconfig/qhullstatic_r.pc
    -rw-r--r-- 1 bbarber 197121  46538 May 21 22:29 /usr/local/share/doc/qhull/index.htm
    -rw-r--r-- 1 bbarber 197121  23924 Nov 21  2006 /usr/local/share/doc/qhull/normal_voronoi_knauss_oesterle.jpg
    -rw-r--r-- 1 bbarber 197121  28328 Jun  2 14:04 /usr/local/share/doc/qhull/qconvex.htm
    -rw-r--r-- 1 bbarber 197121  18945 May 21 22:29 /usr/local/share/doc/qhull/qdelau_f.htm
    -rw-r--r-- 1 bbarber 197121  29029 May 23 18:47 /usr/local/share/doc/qhull/qdelaun.htm
    -rw-r--r-- 1 bbarber 197121  50192 Jun 20  2019 /usr/local/share/doc/qhull/qh_findbestfacet-drielsma.pdf
    -rw-r--r-- 1 bbarber 197121   4372 May 12  2002 /usr/local/share/doc/qhull/qh--4d.gif
    -rw-r--r-- 1 bbarber 197121  30216 May 21 22:29 /usr/local/share/doc/qhull/qhalf.htm
    -rw-r--r-- 1 bbarber 197121  79373 Jul 28 18:14 /usr/local/share/doc/qhull/qh-code.htm
    -rw-r--r-- 1 bbarber 197121   2946 May 12  2002 /usr/local/share/doc/qhull/qh--cone.gif
    -rw-r--r-- 1 bbarber 197121   3772 May 12  2002 /usr/local/share/doc/qhull/qh--dt.gif
    -rw-r--r-- 1 bbarber 197121  31924 Jun  4 15:05 /usr/local/share/doc/qhull/qh-eg.htm
    -rw-r--r-- 1 bbarber 197121  58367 Jun  4 15:05 /usr/local/share/doc/qhull/qh-faq.htm
    -rw-r--r-- 1 bbarber 197121    318 May 12  2002 /usr/local/share/doc/qhull/qh--geom.gif
    -rw-r--r-- 1 bbarber 197121   6098 Jul 29 17:36 /usr/local/share/doc/qhull/qh-get.htm
    -rw-r--r-- 1 bbarber 197121   2537 May 12  2002 /usr/local/share/doc/qhull/qh--half.gif
    -rw-r--r-- 1 bbarber 197121  40697 May 21 22:29 /usr/local/share/doc/qhull/qh-impre.htm
    -rw-r--r-- 1 bbarber 197121  12481 May 21 22:29 /usr/local/share/doc/qhull/qh-optc.htm
    -rw-r--r-- 1 bbarber 197121  34129 Jun  4 15:04 /usr/local/share/doc/qhull/qh-optf.htm
    -rw-r--r-- 1 bbarber 197121  11554 May 21 22:29 /usr/local/share/doc/qhull/qh-optg.htm
    -rw-r--r-- 1 bbarber 197121  16197 May 21 22:29 /usr/local/share/doc/qhull/qh-opto.htm
    -rw-r--r-- 1 bbarber 197121  10439 May 21 22:29 /usr/local/share/doc/qhull/qh-optp.htm
    -rw-r--r-- 1 bbarber 197121  38516 May 21 22:29 /usr/local/share/doc/qhull/qh-optq.htm
    -rw-r--r-- 1 bbarber 197121  13409 Jun  4 15:05 /usr/local/share/doc/qhull/qh-optt.htm
    -rw-r--r-- 1 bbarber 197121  19454 May 21 22:29 /usr/local/share/doc/qhull/qh-quick.htm
    -rw-r--r-- 1 bbarber 197121   3875 May 12  2002 /usr/local/share/doc/qhull/qh--rand.gif
    -rw-r--r-- 1 bbarber 197121  19758 May 21 22:29 /usr/local/share/doc/qhull/qhull.htm
    -rw-r--r-- 1 bbarber 197121  40259 Jun 13  2019 /usr/local/share/doc/qhull/qhull.man
    -rw-r--r-- 1 bbarber 197121  52202 Jun 13  2019 /usr/local/share/doc/qhull/qhull.txt
    -rw-r--r-- 1 bbarber 197121  12168 May 21 22:29 /usr/local/share/doc/qhull/qhull-cpp.xml
    -rw-r--r-- 1 bbarber 197121  18075 May 21 22:29 /usr/local/share/doc/qhull/qvoron_f.htm
    -rw-r--r-- 1 bbarber 197121  29418 Jun  4 14:16 /usr/local/share/doc/qhull/qvoronoi.htm
    -rw-r--r-- 1 bbarber 197121  10018 Apr 26  2019 /usr/local/share/doc/qhull/rbox.htm
    -rw-r--r-- 1 bbarber 197121   4565 Jan  2  2016 /usr/local/share/doc/qhull/rbox.man
    -rw-r--r-- 1 bbarber 197121   5413 Jan  1  2016 /usr/local/share/doc/qhull/rbox.txt
    -rw-r--r-- 1 bbarber 197121  40259 Jun 13  2019 /usr/local/share/man/man1/qhull.1
    -rw-r--r-- 1 bbarber 197121   4565 Jan  2  2016 /usr/local/share/man/man1/rbox.1
````

### Qhull's DevStudio builds

The `DevStudio` builds, build/qhull-32.sln and qhull-64.sln, do not include an 
'install' option.  They produce programs and shared libraries in the 'bin' directory, 
and static libraries and export files in the 'lib' directory.  The only shared library 
should be qhull_r.dll.  The DevStudio build currently includes qhull.dll and qhull_p.dll.
The Windows download of Qhull includes the 'bin' directory with 32-bit 
programs and qhull_r.dll.

```
DevStudio 32-bit
     ls -l ../qhull/bin/* ../qhull/lib/*
    -rwxr-xr-x 1 bbarber 197121  632656 Jul 12  2009 qhull/bin/msvcr80.dll*
    -rwxr-xr-x 1 bbarber 197121  344064 Aug 11 18:19 qhull/bin/qconvex.exe*
    -rwxr-xr-x 1 bbarber 197121  344576 Aug 11 18:19 qhull/bin/qdelaunay.exe*
    -rwxr-xr-x 1 bbarber 197121  344576 Aug 11 18:19 qhull/bin/qhalf.exe*
    -rwxr-xr-x 1 bbarber 197121  382464 Aug 11 18:19 qhull/bin/qhull.dll*
    -rwxr-xr-x 1 bbarber 197121  339968 Aug 11 18:19 qhull/bin/qhull.exe*
    -rwxr-xr-x 1 bbarber 197121  402944 Aug 11 18:19 qhull/bin/qhull_p.dll*
    -rwxr-xr-x 1 bbarber 197121  374272 Aug 11 18:19 qhull/bin/qhull_r.dll*
    -rwxr-xr-x 1 bbarber 197121  343552 Aug 11 18:19 qhull/bin/qvoronoi.exe*
    -rwxr-xr-x 1 bbarber 197121   32768 Aug 11 18:19 qhull/bin/rbox.exe*
    -rwxr-xr-x 1 bbarber 197121   33280 Aug 11 18:19 qhull/bin/testqset.exe*
    -rwxr-xr-x 1 bbarber 197121   34816 Aug 11 18:19 qhull/bin/testqset_r.exe*
    -rwxr-xr-x 1 bbarber 197121   13312 Aug 11 18:19 qhull/bin/user_eg.exe*
    -rwxr-xr-x 1 bbarber 197121  320000 Aug 11 18:19 qhull/bin/user_eg2.exe*
    -rwxr-xr-x 1 bbarber 197121  411648 Aug 11 18:19 qhull/bin/user_eg3.exe*
    -rw-r--r-- 1 bbarber 197121   51132 Aug 11 18:19 qhull/lib/qhull.exp
    -rw-r--r-- 1 bbarber 197121   84186 Aug 11 18:19 qhull/lib/qhull.lib
    -rw-r--r-- 1 bbarber 197121   51505 Aug 11 18:19 qhull/lib/qhull_p.exp
    -rw-r--r-- 1 bbarber 197121   85626 Aug 11 18:19 qhull/lib/qhull_p.lib
    -rw-r--r-- 1 bbarber 197121   50511 Aug 11 18:19 qhull/lib/qhull_r.exp
    -rw-r--r-- 1 bbarber 197121   84108 Aug 11 18:19 qhull/lib/qhull_r.lib
    -rw-r--r-- 1 bbarber 197121  571912 Aug 11 18:19 qhull/lib/qhullcpp.lib
    -rw-r--r-- 1 bbarber 197121 1052590 Aug 11 18:19 qhull/lib/qhullstatic.lib
    -rw-r--r-- 1 bbarber 197121  975214 Aug 11 18:19 qhull/lib/qhullstatic_r.lib

DevStudio 64-bit
    ls -l ../qhull/bin/* ../qhull/lib/*
    -rwxr-xr-x 1 bbarber 197121  632656 Jul 12  2009 ../qhull/bin/msvcr80.dll*
    -rwxr-xr-x 1 bbarber 197121  384000 Aug 11 18:41 ../qhull/bin/qconvex.exe*
    -rwxr-xr-x 1 bbarber 197121  383488 Aug 11 18:41 ../qhull/bin/qdelaunay.exe*
    -rwxr-xr-x 1 bbarber 197121  384000 Aug 11 18:41 ../qhull/bin/qhalf.exe*
    -rwxr-xr-x 1 bbarber 197121  424448 Aug 11 18:41 ../qhull/bin/qhull.dll*
    -rwxr-xr-x 1 bbarber 197121  400384 Aug 11 18:41 ../qhull/bin/qhull.exe*
    -rwxr-xr-x 1 bbarber 197121  457728 Aug 11 18:41 ../qhull/bin/qhull_p.dll*
    -rwxr-xr-x 1 bbarber 197121  438784 Aug 11 18:41 ../qhull/bin/qhull_r.dll*
    -rwxr-xr-x 1 bbarber 197121  382976 Aug 11 18:41 ../qhull/bin/qvoronoi.exe*
    -rwxr-xr-x 1 bbarber 197121   32768 Aug 11 18:41 ../qhull/bin/rbox.exe*
    -rwxr-xr-x 1 bbarber 197121   40448 Aug 11 18:41 ../qhull/bin/testqset.exe*
    -rwxr-xr-x 1 bbarber 197121   43520 Aug 11 18:41 ../qhull/bin/testqset_r.exe*
    -rwxr-xr-x 1 bbarber 197121   15360 Aug 11 18:41 ../qhull/bin/user_eg.exe*
    -rwxr-xr-x 1 bbarber 197121  382464 Aug 11 18:41 ../qhull/bin/user_eg2.exe*
    -rwxr-xr-x 1 bbarber 197121  485376 Aug 11 18:41 ../qhull/bin/user_eg3.exe*
    -rw-r--r-- 1 bbarber 197121   50266 Aug 11 18:41 ../qhull/lib/qhull.exp
    -rw-r--r-- 1 bbarber 197121   82154 Aug 11 18:41 ../qhull/lib/qhull.lib
    -rw-r--r-- 1 bbarber 197121   50632 Aug 11 18:41 ../qhull/lib/qhull_p.exp
    -rw-r--r-- 1 bbarber 197121   83580 Aug 11 18:41 ../qhull/lib/qhull_p.lib
    -rw-r--r-- 1 bbarber 197121   49653 Aug 11 18:41 ../qhull/lib/qhull_r.exp
    -rw-r--r-- 1 bbarber 197121   82096 Aug 11 18:41 ../qhull/lib/qhull_r.lib
    -rw-r--r-- 1 bbarber 197121  939526 Aug 11 18:41 ../qhull/lib/qhullcpp.lib
    -rw-r--r-- 1 bbarber 197121 1425056 Aug 11 18:41 ../qhull/lib/qhullstatic.lib
    -rw-r--r-- 1 bbarber 197121 1355264 Aug 11 18:41 ../qhull/lib/qhullstatic_r.lib
```

### Qhull's Qt Creator build

`Qt Creator` is the development environment for Qt.  Qull 
includes *.pro and *.pri files for building Qhull with Qt.  Alternatively, 
'qmake' may be invoked from the command line.

Qt Creator builds the Qhull programs and test programs in the 'bin' directory.
It builds the shared and static libraries in the 'lib' directory.  The only shared library
is libqhull_r.so.  

````
Qt Creator
     ls -l bin/* lib/*
    -rwxr-xr-x 1 bbarber 197121  424960 Aug 13 19:19 bin/qconvex.exe*
    -rwxr-xr-x 1 bbarber 197121  424960 Aug 13 19:19 bin/qdelaunay.exe*
    -rwxr-xr-x 1 bbarber 197121  424960 Aug 13 19:19 bin/qhalf.exe*
    -rwxr-xr-x 1 bbarber 197121  455168 Aug 13 19:19 bin/qhull.exe*
    -rwxr-xr-x 1 bbarber 197121  477184 Aug 13 19:18 bin/qhull_r.dll*
    -rwxr-xr-x 1 bbarber 197121  984576 Aug 13 19:59 bin/qhulltest.exe*
    -rwxr-xr-x 1 bbarber 197121 6623384 Jul 19  2019 bin/Qt5Core.dll*
    -rwxr-xr-x 1 bbarber 197121  336536 Jun 13  2019 bin/Qt5Test.dll*
    -rwxr-xr-x 1 bbarber 197121  424448 Aug 13 19:19 bin/qvoronoi.exe*
    -rwxr-xr-x 1 bbarber 197121  433152 Aug 13 19:19 bin/rbox.exe*
    -rwxr-xr-x 1 bbarber 197121   47104 Aug 13 19:48 bin/testqset.exe*
    -rwxr-xr-x 1 bbarber 197121   50688 Aug 13 19:48 bin/testqset_r.exe*
    -rwxr-xr-x 1 bbarber 197121   18944 Aug 13 19:19 bin/user_eg.exe*
    -rwxr-xr-x 1 bbarber 197121  445952 Aug 13 19:19 bin/user_eg2.exe*
    -rwxr-xr-x 1 bbarber 197121  573440 Aug 13 19:48 bin/user_eg3.exe*
    -rw-r--r-- 1 bbarber 197121  281838 Aug 13 19:18 lib/libqhull_r.a
    -rw-r--r-- 1 bbarber 197121  249300 Aug 13 19:48 lib/libqhullcpp.a
    -rw-r--r-- 1 bbarber 197121  575888 Aug 13 19:18 lib/libqhullstatic.a
    -rw-r--r-- 1 bbarber 197121  537216 Aug 13 19:19 lib/libqhullstatic_r.a
    -rwxr-xr-x 1 bbarber 197121  477184 Aug 13 19:18 lib/qhull_r.dll*
````
