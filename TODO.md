# Playground

- [ ] Clear stale output on rejected imports. In one WebAssembly instance, run `print(1 + 2)` then `starimport "test.star"`. The second result contains the import error and the previous 3, which the page displays above the error. [The wrapper](src/star_wasm.cpp) rejects imports before `transpile_source` resets `program_output`. Add a same-instance regression check for empty output and C++ with a nonempty error on both import forms.
