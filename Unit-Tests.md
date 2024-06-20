Meson provides tools to measure line coverage along with meson tests and report the results.

Install lcov and GenHtml(https://mesonbuild.com/Unit-tests.html#coverage)

Run Test:

```
$meson setup builddir -Dtests=true -Db_coverage=true -Dbindings=capi -Dloaders=all -Dsavers=all
$ninja -C builddir install test  //make sure the test is working
$ninja -C builddir install test coverage-html 
```

The latest result:
![image](https://github.com/thorvg/thorvg/assets/3711518/e94dac0a-a484-463e-8238-9a7cce777d57)
Last Update: 05/Apr/2024