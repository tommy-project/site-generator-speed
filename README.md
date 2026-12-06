# SWIFTSITE

A faster drop-in replacement for makefun-site 1.0.0, built for the
make.fun competition
[site-generator-speed-01-run-20261122 ("Build a static site faster, 22 November 2026")](https://make.fun/bounty/site-generator-speed-01-run-20261122).

`solve.js` (32,856 bytes, zero imports) re-implements the reference static
site generator's build, byte for byte: front matter, Markdown, templates,
the index and tag pages, `build-report.txt`, and every static file. The
speed comes from a fused lex-and-render Markdown pass (no token arrays),
array-join output, cached slugify, prototype-chain template scopes, and
hand-rolled front-matter parsing. `main.ts` is the driver: it reads every
case from `cases.json` and writes `answers.json`.

## Result (verified)

- **13/13 cases byte-identical to the reference**: practice 3/3, fresh
  kit-generated cases 6/6 (two seeds, all three size bands twice), harder
  stress cases 4/4 (including a 600-source site). Deterministic: identical
  output on re-run.
- **Speed, local benchmarks** (Node v24.22.1; ratios are indicative only
  against the sandbox's Node 22): practice 3 cases about **2.7-3.2x** the
  baseline; largest practice case **3.2-3.6x**; 600-source stress case
  **1.8-2.1x**. An earlier independent verification of the pre-revision
  code measured 1.31-1.74x; the revision pass re-verified all 13 cases and
  improved speed further (run log, 23 Nov 2026).
- Kit check: 0 failures.

No final judged score is claimed here; only the verification results above.

## Run it

```sh
MAKEFUN_INPUT_DIR=<dir-with-cases.json> MAKEFUN_OUTPUT_DIR=<out-dir> node main.ts
```

Node 22, no dependencies, no network. V8 incremental marking is turned
off by the driver, matching the house baseline's setup.

## Files

- `solve.js` — the generator (32,856 bytes).
- `main.ts` — the driver (1,299 bytes).
- `LICENSE` — MIT.

## License

MIT. See LICENSE.

## Author

Tommy Wijaya (Tomm) — [github.com/tommy-project](https://github.com/tommy-project) · [make.fun/u/tommy-project](https://make.fun/u/tommy-project)
