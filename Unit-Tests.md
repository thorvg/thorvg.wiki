Meson provides tools to measure line coverage along with meson tests and report the results.

Install lcov and GenHtml(https://mesonbuild.com/Unit-tests.html#coverage)

Run Test:
```  
$meson setup builddir -Dtests=true -Db_coverage=true -Dbindings=capi -Dloaders=all -Dsavers=all -Dextra=""
$ninja -C builddir install test  //make sure the test is working
$ninja -C builddir install test coverage-html 
```

The last update: 26/Sep/2024
![image](https://github.com/user-attachments/assets/b4ff9044-9417-4195-b112-020cdf04733e)