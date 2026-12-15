# Parameters

## TDRP

Most LROSE apps use TDRP (Table Driven Runtime Parameters) to specify the parameters for an app.

TDRP provides typed parameter definitions, plus documentation, that becomes compiled into the application.

See the full TDRP docs at:

  http://htmlpreview.github.io/?https://github.com/NCAR/lrose-core/blob/master/docs/tdrp/index.html

## **paramdef** file

The paramters are defined in a ```paramdef``` file.

The following paramter types are supported:

* string (or char *)
* boolean
* int
* long
* float
* double
* enum
* struct
* arrays of any of the above types

In addition, for each parameter, the following may be specified:

* descr - description
* help
* min, max valid values for numerics
* default value

The paramdef file for the TdrpTest application is here:

* [paramdef.TdrpTest](https://github.com/NCAR/lrose-core/tree/master/codebase/apps/tdrp/src/TdrpTest/paramdef.TdrpTest)

## Code generation

The ```tdrp_gen``` app reads the paramdef file, and generates a class, generally called ```Params```.

The command line for tdrp_gen is as follows:

```
tdrp_gen -h
Usage:
  tdrp_gen [moduleName] [-h] -f paramdef_path
           [-c++] [-debug]
           [-class className] [-dir output_dir]
           [-prog progName] [-lib libName]
           [-singleton] [-add_ncar_copyright]

where:
  [moduleName] in C mode all externals are prepended
    with this name.
    moduleName must be first arg if it is specified.
    If first arg begins with -, moduleName is set
    to empty string.
  [-h] gives usage.
  [-f paramdef_path] parameter definition file path.
    This arg is REQUIRED.
  [-c++] C++ mode - generates .hh and .cc class files.
  [-debug] print debug messages.
  [-class className] In C++ mode, set the name of the params class.
    Default is 'Params'.
  [-dir path] optional dir path to which to write the output.
    Default is the current directory.
  [-prog progName] Program name for documenting code files.
  [-lib libName] Library name if the params reside in a library.
    This ensures the includes are set correctly.
  [-singleton] Create a singleton object. Only in C++ mode.
  [-add_ncar_copyright] Add NCAR copyright in C++ mode.

NOTES: TDRP - Table Driven Runtime Parameters.
  tdrp_gen performs code generation.
  tdrp_gen will generate two files, one header and one for code.
  In C mode, the default, it will generate the files:
    moduleName_tdrp.h and moduleName_tdrp.c.
  If moduleName is left out of the command line, the files will be:
    _tdrp.h and _tdrp.c.
  In C++ mode, it will generate the files:
    className.hh and classname.cc.
  If the -class arg is not specified, the files will be:
    Params.hh and Params.cc.
```

The Params class, and example parameter file, for TdrpTest is here:

| Source file | URL      |
| -------------     |:-------------:|
| Params.hh  | [Params.hh](https://github.com/NCAR/lrose-core/tree/master/codebase/apps/tdrp/src/TdrpTest/Params.hh) |
| Params.cc  | [Params.cc](https://github.com/NCAR/lrose-core/tree/master/codebase/apps/tdrp/src/TdrpTest/Params.cc) |
| params.good  | [params.good](https://github.com/NCAR/lrose-core/tree/master/codebase/apps/tdrp/src/TdrpTest/params.good) |

The following is an example of a long parameter file (5000+ lines) for a complex application:

* [Iq2Dsr.test](https://github.com/NCAR/lrose-core/tree/master/codebase/apps/radar/src/Iq2Dsr/Iq2Dsr.test)

## Generating a parameter file.

Once an app is compiled, you can generate an example parameter file with the appropriate defaults, as follows (using Radx2Grid as an example):

```
  Radx2Grid -print_params > Radx2Grid.test
```

If you have a parameter file and you want to update it, you can use the following:

```
  Radx2Grid -params Radx2Grid.old_params -print_params > Radx2Grid.new_params
```

Just make sure .old_params and .new_params are not the same file, otherwise you will end up with an empty file.

## Runtime

At runtime, specify the parameter file on the command line:

```
  Radx2Grid -params Radx2Grid.good ... other args
```

## Environment variables

Environment variables may be specified in a parameter file using the ```$(ENV_VAR)``` syntax.

For example, the file:

* [params.good](https://github.com/NCAR/lrose-core/tree/master/codebase/apps/tdrp/src/TdrpTest/params.good)

has the line:

```
  input_dir = "$(HOME)/input_dir";
```

```$(HOME)``` will be expanded to the home directory of the user.

## Code location

| TDRP code         | URL      |
| -------------     |:-------------:|
| lib       | https://github.com/NCAR/lrose-core/tree/master/codebase/libs/tdrp |
| apps      | https://github.com/NCAR/lrose-core/tree/master/codebase/apps/tdrp |

The most important TDRP app is `tdrp_gen`.

## CMake support

### Apps inside lrose-core

lrose-core builds with CMake. The function `makeTdrpParams()`, defined in
`codebase/CMakeLists.txt`, generates `Params.cc` and `Params.hh` for an app.
An app's `CMakeLists.txt` uses it like this (for example
`codebase/apps/Radx/src/RadxConvert/CMakeLists.txt`):

```
project (RadxConvert)

set (SRCS
      Params.cc
      Args.cc
      Main.cc
      RadxConvert.cc
    )

# generate Params.cc and Params.hh from paramdef.RadxConvert
makeTdrpParams()

add_executable (RadxConvert ${SRCS})

# make sure tdrp_gen is built first
add_dependencies(${PROJECT_NAME} tdrp_gen)
```

The app name comes from `project()`, so the paramdef file must be named
`paramdef.<app>`. `makeTdrpParams()` adds a custom command that runs

```
tdrp_gen -c++ -f paramdef.${PROJECT_NAME} -prog ${PROJECT_NAME} -add_ncar_copyright
```

in the app's source directory, writing `Params.cc` and `Params.hh` there.
It uses the `tdrp_gen` built in the same build tree
(`${CMAKE_BINARY_DIR}/codebase/apps/tdrp/src/tdrp_gen/tdrp_gen`), not one
from the install directory or the `PATH`. The files are regenerated
whenever `paramdef.<app>` changes.

`makeTdrpSingleton()` does the same, but adds `-singleton`
(used by TdrpSingleton and Lucid).

### Code outside lrose-core

A project that builds against an installed LROSE cannot use the build-tree
`tdrp_gen`. Instead, find the installed `tdrp_gen` and add an equivalent
custom command, for example:

```
find_program(TDRP_EXECUTABLE tdrp_gen
             PATHS ${LROSE_PREFIX}/bin /usr/local/lrose/bin)

add_custom_command (
  OUTPUT ${CMAKE_CURRENT_SOURCE_DIR}/Params.hh ${CMAKE_CURRENT_SOURCE_DIR}/Params.cc
  DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/paramdef.${PROJECT_NAME}
  COMMAND cd ${CMAKE_CURRENT_SOURCE_DIR} && ${TDRP_EXECUTABLE}
          -c++
          -f paramdef.${PROJECT_NAME}
          -prog ${PROJECT_NAME}
  COMMENT "Generating Params.hh and Params.cc for ${PROJECT_NAME}"
)
```

Then list `Params.cc` in the target's sources.

## Makefile support (make-based projects, legacy lrose-core Makefiles)

lrose-core builds with CMake. Its old Makefiles are kept as
`Makefile.legacy` for a legacy make build, still available as a
fall-back (`tools/build_lrose_legacy.py` in lrose-core). For a project
that uses plain make, handle tdrp with rules like these:

```
Params.hh: Params.cc

Params.cc: paramdef.appName
        tdrp_gen -f paramdef.appName -c++ -prog appName -add_ncar_copyright

clean_tdrp:
        /bin/rm Params.cc Params.hh
```

