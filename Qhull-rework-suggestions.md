## Qhull rework suggestions

## qhullcpp

### ErlerPhilipp [#145](https://github.com/qhull/qhull/pull/145)

I'm using [the C++ interface to Qhull] and I think the results are correct and fast. The code is still the same as above, I just fall back to old-C interface for actually using the triangulation, e.g. for finding the closest facet. Thanks for QHull!

There are several points that could be improved, mostly from a programmer's usability point of view. Here some things that come to my mind from my QHull journey:
1. Usability vs performance: A nice and clean C++ interface would be much easier to use but likely a bit slower. I don't know much about the use cases but I would expect that CPU is NOT a bottleneck for most. For me, it's about deep learning and I'm GPU-bound. So, I would argue to sacrifice a bit of speed for a nicer interface.
2. C++ vs C interface: The C++ interface is not very useful on its own. For many, not even advanced features of QHull, you need to fall back to C. To make C++ useful, you need to cover most of the features.
3. QHull containers vs STD containers: People are used to STD containers and iterators. Any difference to that should be clearly documented, e.g. the .size() vs .count() as described above. I don't really see the point why custom containers are used at all. The functions could return STD containers. With move semantics, this should be very fast. I don't know about lazy evaluation but there might be something in STD or Boost.
4. C++ Documentation: I think the selectAll() and similar are never mentioned in the docu. There should be more examples and/or unit tests. In general, I found the documentation very math-heavy. If you don't really care about the details and don't want to spend time on understanding all the parameters, it's very easy to get unexpected results and errors. E.g. Qt vs QJ. When my 2D test data had 4 points and accidentally 3 were or on a line, I got an unexpected, hard-to-understand error. A trivial 3 points-example didn't work at all, if I remember correctly. I spent some time on finding the most robust parameters, which is now simply "d Qt".
5. Static, re-entrant, lib, default etc.: The different variants of the lib, which duplicate parts of the code, are quite confusing. Wouldn't it be better to have all of this in one place instead of many separate pieces. Switches with defines could be enough.
6. State-Machine semantics: selectAll() sounds like a finite state machine, which makes everything unnecessarily complicated, e.g. OpenGL which is moved towards stateless. Another bad example is the old Meshlabserver. Please don't go this direction. Just offer functions for procedural programming. Lazy evaluation could be a solution. In general, I would expect this structure: triangulate once, get requested data at once in a STD vector (e.g. all real facets).
7. 2D/3D vs nD: I expect most people are using QHull in 2D or 3D. A dedicated interface for that would be much easier to understand.
8. Double vs float: Float should be fine for me but I ran into memory issues when I tried. If I got this right, users are supposed to change the user.h and/or user.c. I can't really check in this change to my repo, so it's a fundamental problem. Usually this switch is a define or template. A template would be a nice point for the C++ interface.
9. Remove outdated stuff: There is so much old, likely useless stuff floating around. E.g. Borland projects. I guess cmake is standard nowadays. I found a strange define somewhere (ANSI C? forgot unfortunately), which dates back to when C didn't know return types.

TLDR:
1. The C++ interface needs to cover more features. My application requires Delaunay triangulation and efficiently finding the facet closest to a given point.
2. The C++ interface should be mostly procedural. Some OOP for interfaces is ok but otherwise it should be independent function calls. 
3. The C++ interface should use default STD containers. Any deviation from STD should be clearly documented.
4. More examples please. I had to use e.g. the Scipy implementation as a reference.
5. The QHull library in general should be updated to modern coding standards, e.g. no user settings in lib files, get rid of legacy stuff. Only one library? No duplicate code. If you want to keep the non-re-entrant version, make a separate branch?
6. CPU is likely no bottleneck anymore. Feel free to sacrifice some efficiency for usability.

## CMakeLists.txt

### LecrisUT Cmake improvements [#158](https://github.com/qhull/qhull/pull/158)

- Use `GNUInstallDirs`. This has been the standard install interface since CMake 3.0
- Add higher policy bound (it is not the maximum version of CMake that can build, it's an indication that the lower bound can be bumped up to that version without degradation)
- Use `target_include_directories` to propagate the include directory.
  Note: I don't know how the user consumes the package as `#include <file.h>` or `#include <dir/file.h>`, it is the latter in this implementation.

Some other comments:
- Please don't populate the `CMAKE_*` variables. These are usually defined by the user. One exception might be `CMAKE_BUILD_TYPE` though
- The definition of both shared and static library in the same file should be deprecated. Instead have only one target and let the `BUILD_SHARED_LIBS` or equivalent to decide it.
- Why is the C++ library always static?
- Consider splitting the `CMakeLists.txt` and moving part of the implementations in the subfolders

> Any changes to the build output for CMakeLists.txt ought to be propagated to the other build systems for Qhull. Best to do this at a full release of Qhull.
> [Qhull Build Systems](https://github.com/qhull/qhull/wiki/Qhull%20build%20systems)

I would recommend to reconsider this:
- `qmake` is deprecated
- plain makefiles are simply not customizable enough for practical usage, especially when there are dependencies
- devstudio, it should be able to wrap it around cmake

The main concern is that supporting and mirroring all of these build scenarios is a non-insignificant effort and likely you will not have people with the expertise across all of them to maintain such equivalent support. I can offer my reviews on the CMake side and recommend best practices to minimize maintenance and take advantage of its capabilities as much as possible, but I would not be able to replicate it on the other sides.

CMake has become the defacto build system, and it is able to export its artifacts for all all other realistic build backends, e.g. `meson` can import CMake artifacts. The standard these days is to export the Config.cmake files, and pkg-config files (a new standard is being developed to unify these as well), and the user will be able to consume the project however they build it. The opposite is not true, i.e. if you build from makefiles, you will not have the Config.cmake files that a CMake project consumer would be using.

There are various advantages of sticking with CMake, particularly in the cross-compilation, compiler and OS support, but I will not bore you with the details.

($Id: //main/2019/qhull/working/Qhull rework.md#2 $$Date: 2025/08/17 $)
