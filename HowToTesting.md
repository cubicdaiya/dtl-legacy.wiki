# Software necessary for testing dtl

dtl uses [googletest](http://code.google.com/p/googletest/) and [SCons](http://www.scons.org/) with testing dtl-self.

# Building test programs

If you build test programs for dtl, execute 'scons' in test direcotry.

```bash
$ GTEST_ROOT=${gtest_root_dir} scons
```

# Execute test programs

If you execute all tests for dtl, execute 'scons check' in test direcotry. (it is necessary that gtest is compiled)

```bash
$ GTEST_ROOT=${gtest_root_dir} scons check
```

If you execute sectional tests, you may exeucte 'dtl\_test' directly after you execute 'scons'.
Following command is the example for testing only Strdifftest.

```bash
$ ./dtl_test --gtest_filter='Strdifftest.*'
Note: Google Test filter = Strdifftest.*
[==========] Running 19 tests from 1 test case.
[----------] Global test environment set-up.
[----------] 19 tests from Strdifftest
[ RUN      ] Strdifftest.diff_test0
[       OK ] Strdifftest.diff_test0 (1 ms)
[ RUN      ] Strdifftest.diff_test1
[       OK ] Strdifftest.diff_test1 (1 ms)
[ RUN      ] Strdifftest.diff_test2
[       OK ] Strdifftest.diff_test2 (1 ms)
[ RUN      ] Strdifftest.diff_test3
[       OK ] Strdifftest.diff_test3 (1 ms)
[ RUN      ] Strdifftest.diff_test4
[       OK ] Strdifftest.diff_test4 (1 ms)
[ RUN      ] Strdifftest.diff_test5
[       OK ] Strdifftest.diff_test5 (1 ms)
[ RUN      ] Strdifftest.diff_test6
[       OK ] Strdifftest.diff_test6 (1 ms)
[ RUN      ] Strdifftest.diff_test7
[       OK ] Strdifftest.diff_test7 (1 ms)
[ RUN      ] Strdifftest.diff_test8
[       OK ] Strdifftest.diff_test8 (1 ms)
[ RUN      ] Strdifftest.only_editdis_test0
[       OK ] Strdifftest.only_editdis_test0 (1 ms)
[ RUN      ] Strdifftest.only_editdis_test1
[       OK ] Strdifftest.only_editdis_test1 (0 ms)
[ RUN      ] Strdifftest.only_editdis_test2
[       OK ] Strdifftest.only_editdis_test2 (1 ms)
[ RUN      ] Strdifftest.only_editdis_test3
[       OK ] Strdifftest.only_editdis_test3 (1 ms)
[ RUN      ] Strdifftest.only_editdis_test4
[       OK ] Strdifftest.only_editdis_test4 (1 ms)
[ RUN      ] Strdifftest.only_editdis_test5
[       OK ] Strdifftest.only_editdis_test5 (1 ms)
[ RUN      ] Strdifftest.only_editdis_test6
[       OK ] Strdifftest.only_editdis_test6 (1 ms)
[ RUN      ] Strdifftest.only_editdis_test7
[       OK ] Strdifftest.only_editdis_test7 (1 ms)
[ RUN      ] Strdifftest.only_editdis_test8
[       OK ] Strdifftest.only_editdis_test8 (1 ms)
[ RUN      ] Strdifftest.custom_comparator_test0
[       OK ] Strdifftest.custom_comparator_test0 (1 ms)
[----------] 19 tests from Strdifftest (18 ms total)

[----------] Global test environment tear-down
[==========] 19 tests from 1 test case ran. (18 ms total)
[  PASSED  ] 19 tests.
$
```


'--gtest-filters' is the function of googletest. googletest has many useful functions for testing software flexibly.
If you want to know other functions of googletest, see the [AdvancedGuide](http://code.google.com/p/googletest/wiki/AdvancedGuide) in the official site of googletest or execute './dtl\_test --help'.