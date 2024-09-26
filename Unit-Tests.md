Meson provides tools to measure line coverage along with meson tests and report the results.

Install lcov and GenHtml(https://mesonbuild.com/Unit-tests.html#coverage)

Run Test:
```  
$meson setup builddir -Dtests=true -Db_coverage=true -Dengines=all -Dbindings=capi -Dloaders=all -Dsavers=all -Dextra=""
$ninja -C builddir install test  //make sure the test is working
$ninja -C builddir install test coverage-html 
```

The last update: 27/Sep/2024
![image](https://github.com/user-attachments/assets/8d476ea6-de78-4ab8-bbea-d84bc96ab5a9)