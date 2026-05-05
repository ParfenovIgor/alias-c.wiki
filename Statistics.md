This section contains some useful scripts for gathering statistics.

# Code coverage

<img width="1920" height="609" alt="coverage" src="https://github.com/user-attachments/assets/857211d5-3023-434e-a5f8-799efa1f3bf7" />

This can be made only for C code. Currently code coverage is ~90% lines of code.

1. Add flag `--coverage` to both compilation and link stages in Makefiles.
2. Compile and run all tests: `make`. Optionally, run language server, to also test its coverage.
3.
```
mkdir -p build/coverage
lcov -t "Report" -c -d build/compiler/ --output-file build/coverage.info
genhtml build/coverage.info --output-directory build/report
```
4. Open file `build/coverage/index.html` in your browser.

# Flamegraphs

<img width="1798" height="920" alt="flamegraph" src="https://github.com/user-attachments/assets/c89b1c25-7c62-4359-a228-6c2d8c5eb0c7" />

This can be made only for C code. In this picture calias used 2.35% of CPU time.

1. Clone this [repository](https://github.com/brendangregg/flamegraph).
2. Prepare script, which will execute what you want to measure. To measure compilation and testing, better repeat it multiple times. The example script:
```
for i in $(seq 1 10); do
    make clean ;
    make test ;
done
```
3. Probably you will need to allow perf events, which depends on your OS distribution.
```
mkdir -p build/flamegraph
perf record -F 99 -a -g -- ./script.sh
perf script | <FlameGraph>/stackcollapse-perf.pl | <FlameGraph>/flamegraph.pl > build/flamegraph/flamegraph.svg
```
4. Open file `build/flamegraph/flamegraph.svg` in your browser.