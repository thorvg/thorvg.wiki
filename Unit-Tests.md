Meson provides tools to measure line coverage along with meson tests and report the results.

Install lcov and GenHtml(https://mesonbuild.com/Unit-tests.html#coverage)

Run Test:
```  
$meson setup builddir -Dtests=true -Db_coverage=true -Dengines="sw" -Dloaders=all -Dsavers=all -Dextra=""
$ninja -C builddir install test  //make sure the test is working
$ninja -C builddir install test coverage-html 
```

The last update: 9/Dec/2025
<img width="1544" height="auto" alt="image" src="https://github.com/user-attachments/assets/05551393-750d-45d6-a5c4-32053c4f3ab6" />
