Meson provides tools to measure line coverage along with meson tests and report the results.

Install lcov and GenHtml(https://mesonbuild.com/Unit-tests.html#coverage)

Run Test:
```  
$meson setup builddir -Dtests=true -Db_coverage=true -Dengines="cpu" -Dloaders=all -Dsavers=all -Dextra=""
$ninja -C builddir install test  //make sure the test is working
$ninja -C builddir install test coverage-html 
```

The last update: 14/Jan/2026
<img width="1265" height="auto" alt="image" src="https://github.com/user-attachments/assets/13b2dfdf-18cb-4a0d-9bd1-2836e871f48d" />


