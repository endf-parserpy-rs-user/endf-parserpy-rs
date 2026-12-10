# endf-wasm

WebAssembly bindings for [`endf`](https://crates.io/crates/endf), a
recipe-driven parser and writer for
[ENDF-6](https://www.nndc.bnl.gov/endfdocs/ENDF-102-2023.pdf) nuclear data
files. Parse ENDF text into plain JavaScript objects, edit them, and write
them back to ENDF, entirely client-side in the browser.

## Building

Build the JavaScript package with [wasm-pack](https://rustwasm.github.io/wasm-pack/):

```bash
cargo install wasm-pack
wasm-pack build --target web --release
```

This produces a `pkg/` directory with `endf_wasm.js`, the `.wasm` binary,
and TypeScript declarations.

## Usage

```js
import init, { WasmEndfParser } from './pkg/endf_wasm.js';

await init();

// Formats: "endf6" (default), "endf6-ext", "jendl", "pendf", "errorr"
const parser = new WasmEndfParser("endf6");

const data = parser.parse(endfText);    // { mf: { mt: { field: value, ... } } }
console.log(data[3][1].AWR);

data[3][1].QM = 1.25e6;
const text = parser.write(data, { preserve_value_strings: true });
```

### API

- `new WasmEndfParser(format?)` creates a parser for the given recipe
  flavour. Parsing is tolerant: number, zero and variable-spec mismatches,
  missing SEND records, a missing tape header and blank lines are accepted.
- `parse(text)` returns the parsed file as nested objects keyed by MF, MT
  and variable name. Sections without a recipe are returned as raw text.
- `write(data, opts?)` returns ENDF text. `opts` may contain the booleans
  `preserve_value_strings`, `keep_E`, `abuse_signpos`, `skip_intzero` and
  `prefer_noexp`. With `preserve_value_strings`, numbers left unchanged since
  the last `parse` are written exactly as they were read, so only edited
  values are reformatted.
- `WasmEndfParser.available_formats()` returns the supported format names.

## Demo

The [repository](https://github.com/gschnabel/endf-parserpy-rs) includes an
ENDF Explorer web page (`crates/endf-wasm/www/`) built on this crate, plus a
script that bundles it into a single offline HTML file.

## License

MIT
