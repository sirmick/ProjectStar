# Star

Follow [Contributing](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md). Target code PRs at `test`, document new functions and features as specified there, and report security issues privately.

## Native compiler

Build only the entry point with `g++ -std=c++17 src/star.cpp -o star`. It includes the implementation files directly. Use a scratch directory for runs. The CLI writes `staroutput.cpp`, invokes `g++`, executes the result and removes `staroutput`. Run only trusted input.

For a smoke check, put `print(1 + 2)` in `sample.star` and run `./star sample.star` beside the binary. Check for a printed 3 and inspect the emitted C++. A generated C++ compilation failure can still leave the CLI exit status at zero.

## Playground

With Emscripten on PATH, run `./web/build.sh` and open [the playground](web/index.html) locally. Treat `web/star.js` as generated. See the [build notes](README.md#web-playground).

Both entry points share `transpile_source` in [starfuncs.cpp](src/starfuncs.cpp). The browser displays output collected during transpilation. Check both output and generated C++ against the native example. Run twice with different variables in one page to catch state leaks. Keep file imports native-only and check the [known import error](TODO.md).
