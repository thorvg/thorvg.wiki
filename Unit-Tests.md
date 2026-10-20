Meson provides tools to measure line coverage along with meson tests and report the results.

### Install lcov and GenHtml
- https://mesonbuild.com/Unit-tests.html#coverage

### Run Test
```  
$meson setup builddir -Dtests=true -Db_coverage=true -Dengines="all" -Dloaders=all -Dsavers=all -Dextra=""
$ninja -C builddir install test  //make sure the test is working
$ninja -C builddir install test coverage-html 
```

The last update: 10/Jul/2026
<img width="1540" height="auto" alt="image" src="https://github.com/user-attachments/assets/d72ba958-fe42-431c-b1fd-bc1eaaa755e8" />

### See Also
- https://github.com/thorvg/thorvg.unit-test