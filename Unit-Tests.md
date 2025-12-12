Meson provides tools to measure line coverage along with meson tests and report the results.

Install lcov and GenHtml(https://mesonbuild.com/Unit-tests.html#coverage)

Run Test:
```  
$meson setup builddir -Dtests=true -Db_coverage=true -Dengines="sw" -Dloaders=all -Dsavers=all -Dextra=""
$ninja -C builddir install test  //make sure the test is working
$ninja -C builddir install test coverage-html 
```

The last update: 13/Dec/2025
<img width="1397" height="auto" alt="image" src="https://github.com/user-attachments/assets/2c48d0b4-aec5-40b0-87d6-d2034e6158fe" />

