# jb-research-analysis

Generated iOS firmware diff reports for `iPhone17,3`:

- iOS 27.0.1 (`24A446`)
- iOS 27.2 (`24B119`)

This repository is a browsable copy of the `analysis/` output produced by the
local workflow in [wiyw/jb-research](https://github.com/wiyw/jb-research). The
reports are text-only Markdown generated with `ipsw diff --markdown --fw`; no
IPSWs, Apple binaries, extracted dylibs, or decompiled code are included.

Start with
[`27_0_1_24A446_vs_27_2_24B119/README.md`](27_0_1_24A446_vs_27_2_24B119/README.md).

Regenerate the reports locally from the main repository:

```sh
scripts/regenerate-analysis.sh
```

## License

The original analysis text in this repository is dedicated to the public
domain under CC0 1.0. See [LICENSE](LICENSE).

Apple firmware and binary artifacts referenced by the reports remain Apple's
property and are not distributed here.
