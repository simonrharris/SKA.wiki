




Benchmarking methods:
Timings were done using the duration function using high resolution clock time points from the c++ chrono library. This timing is reported by SKA for many of the functions it performs.
Memory usage was calculated using valgrind massif with the following command for each analysis run:
```
valgrind --tool=massif --pages-as-heap=yes --massif-out-file=massif.out **<command here>**; grep mem_heap_B massif.out | sed -e 's/mem_heap_B=\(.*\)/\1/' | sort -g | tail -n 1
```