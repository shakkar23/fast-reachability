# fast-reachability

A header-only C++ library for Tetris piece reachability using bitboards and binary breadth-first search. It includes SRS piece definitions, a conventional BFS implementation for comparison, and benchmark/perft programs.

## Build the benchmark

Use CMake 3.23+ and a C++23 compiler. The benchmark uses the x86 timestamp counter, and the Makefile enables `-march=native`.

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --target Fast_ReachabilityTest
./build/Fast_ReachabilityTest
```

`Fast_ReachabilityTest` builds `bench.cpp`. The separate `main.cpp` compares binary and ordinary BFS and includes long-running timing loops. With GNU Make, `make all` builds both programs in `build/`; the default `make` target runs the benchmark pinned to CPU 0 through Linux `taskset`.

## Use from CMake

```cmake
add_subdirectory(fast-reachability)
target_link_libraries(my_bot PRIVATE Fast_Reachability)
target_compile_features(my_bot PRIVATE cxx_std_23)
```

The interface target exports the repository root as an include directory. Adding the subdirectory also defines the benchmark executable.

```cpp
#include "board.hpp"
#include "search.hpp"

reachability::board_t<10, 24> board{};
auto reachable = reachability::search::binary_bfs<
    reachability::blocks::SRS, reachability::coord{4, 20}, 0uz>(board, 'T');
```

The result contains bitboards indexed by rotation, marking reachable placement coordinates. See `bench.cpp` for iterating placements and constructing successor boards, and `main.cpp` for comparing implementations.

## Layout

| File | Purpose |
| --- | --- |
| `board.hpp` | Packed board representation and operations |
| `block.hpp` | Pieces and rotation systems |
| `search.hpp` | Binary and ordinary reachability searches |
| `stme.hpp`, `utils.hpp` | Storage and compile-time helpers |
| `bench.cpp`, `bench.hpp` | Performance experiments and timing utilities |

## License

See [LICENSE](LICENSE).
