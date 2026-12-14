## Overview

ThorVG uses [doctest](https://github.com/doctest/doctest) for unit testing.

The test repository is built through the main ThorVG project. Run the following build and test commands from the ThorVG repository root.
### 1. Install lcov and GenHtml
Install lcov, which provides genhtml, or a supported gcovr installation. Use a compiler toolchain that supports coverage instrumentation.
- https://mesonbuild.com/Unit-tests.html#coverage

### 2. Run Test
```  
$meson setup builddir -Dtests=true -Db_coverage=true -Dengines="all" -Dloaders=all -Dsavers=all
$ninja -C builddir install test  //make sure the test is working
$ninja -C builddir install test coverage-html 
```

### 4. Check Result
The last update: 10/Jul/2026
<img width="1520" height="auto" alt="image" src="https://github.com/user-attachments/assets/3461509d-a530-448f-8762-8d3cb7884b35" />

### 5. Success Criteria
All modules must have more than 80% code coverage, except for third-party modules such as `rapidjson`.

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