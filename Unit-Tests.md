Meson provides tools to measure line coverage along with meson tests and report the results.

Install lcov and GenHtml(https://mesonbuild.com/Unit-tests.html#coverage)

Run Test:
```  
$meson setup builddir -Dtests=true -Db_coverage=true -Dengines="all" -Dloaders=all -Dsavers=all -Dextra="lottie_exp"
$ninja -C builddir install test  //make sure the test is working
$ninja -C builddir install test coverage-html 
```

The last update: 22/May/2026
<img width="1525" height="auto" alt="image" src="https://github.com/user-attachments/assets/2ab28d33-fd79-473d-98f5-069c460fef61" />