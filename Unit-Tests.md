Meson provides tools to measure line coverage along with meson tests and report the results.

Install lcov and GenHtml(https://mesonbuild.com/Unit-tests.html#coverage)

Run Test:
```  
$meson setup builddir -Dtests=true -Db_coverage=true -Dengines="sw" -Dbindings=capi -Dloaders=all -Dsavers=all -Dextra=""
$ninja -C builddir install test  //make sure the test is working
$ninja -C builddir install test coverage-html 
```

The last update: 8/Dec/2025
<img width="1741" height="auto" alt="image" src="https://github.com/user-attachments/assets/ed78499b-43fd-462c-9766-c2335ec01166" />
