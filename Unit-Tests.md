## Overview

ThorVG uses [doctest](https://github.com/doctest/doctest) for unit testing. Test sources and resources are maintained in the separate [thorvg.unit-test](https://github.com/thorvg/thorvg.unit-test) repository and integrated into ThorVG through the test/ Git submodule.

```
thorvg/
└── test/                      # thorvg.unit-test submodule
```
The test repository is built through the main ThorVG project. Run the following build and test commands from the ThorVG repository root.
### 1. Get the latest test code
```
git submodule update --init --recursive test
```
### 2. Install lcov and GenHtml
Install lcov, which provides genhtml, or a supported gcovr installation. Use a compiler toolchain that supports coverage instrumentation.
- https://mesonbuild.com/Unit-tests.html#coverage

### 3. Run Test
```  
$meson setup builddir -Dtests=true -Db_coverage=true -Dengines="all" -Dloaders=all -Dsavers=all -Dextra="lottie_exp"
$ninja -C builddir install test  //make sure the test is working
$ninja -C builddir install test coverage-html 
```

### 4. Check Test Result
The last update: 10/Jul/2026
<img width="1540" height="auto" alt="image" src="https://github.com/user-attachments/assets/d72ba958-fe42-431c-b1fd-bc1eaaa755e8" />


### Appendix
You can also run the executable directly and use doctest filters:
```
# Run all test cases
./builddir/test/tvgUnitTests

# List available test cases
./builddir/test/tvgUnitTests --list-test-cases

# Run test cases matching a name
./builddir/test/tvgUnitTests --test-case="*Picture*"

# Run test cases from a particular source file
./builddir/test/tvgUnitTests --source-file="*testPicture.cpp"

# Show available options
./builddir/test/tvgUnitTests --help
```