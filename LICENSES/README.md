# Distribution license index

The project code uses [MIT](../LICENSE). Third-party runtime code, fonts and artwork retain the separate licenses below. The project MIT license does not relicense those materials. Full texts are included locally; source links are additional provenance, not a substitute for the copies.

## Runtime components

The resolved graph is recorded in [manifest.json](manifest.json). The browser bundle embeds compiled dependency code. The source package declares these dependencies and does not vendor their source.

| Component | Version / scope | License copy | Attribution notice |
| --- | --- | --- | --- |
| [Milky2018/svg](https://github.com/Milky2018/svg) | 0.6.1 | [Apache-2.0](Milky2018-svg-LICENSE) | [svg NOTICE](Milky2018-svg-NOTICE) |
| Milky2018/css | 0.6.1 | [Apache-2.0](Milky2018-css-LICENSE) | [css NOTICE](Milky2018-css-NOTICE) |
| Milky2018/xml | 0.6.1 | [Apache-2.0](Milky2018-xml-LICENSE) | No upstream NOTICE in the installed module |
| [moonbitstack/moonbase](https://github.com/moonbitstack/moonbase) | 0.5.0 | [Apache-2.0](moonbitstack-moonbase-LICENSE) | No upstream NOTICE in the installed module |
| [moonbitstack/mooncrypt](https://github.com/moonbitstack/mooncrypt) | 0.5.0 | [Apache-2.0](moonbitstack-mooncrypt-LICENSE) | No upstream NOTICE in the installed module |
| [moonbitstack/moondate](https://github.com/moonbitstack/moondate) | 0.1.7 | [Apache-2.0](moonbitstack-moondate-LICENSE) | No upstream NOTICE in the installed module |
| [moonbitstack/moonimage](https://github.com/moonbitstack/moonimage) | 0.2.0 | [Apache-2.0](moonbitstack-moonimage-LICENSE) | No upstream NOTICE in the installed module |
| [moonbitstack/moonrgba](https://github.com/moonbitstack/moonrgba) | 0.1.3 | [Apache-2.0](moonbitstack-moonrgba-LICENSE) | No upstream NOTICE in the installed module |
| [moonbitstack/moonseed](https://github.com/moonbitstack/moonseed) | 0.1.3 | [Apache-2.0](moonbitstack-moonseed-LICENSE) | No upstream NOTICE in the installed module |
| [moonbitstack/moonxml](https://github.com/moonbitstack/moonxml) | 0.2.0 | [Apache-2.0](moonbitstack-moonxml-LICENSE) | No upstream NOTICE in the installed module |
| [moonbitstack/moonzip](https://github.com/moonbitstack/moonzip) | 0.4.0 | [Apache-2.0](moonbitstack-moonzip-LICENSE) | No upstream NOTICE in the installed module |
| [moonbitlang/x](https://github.com/moonbitlang/x) | 0.5.7 | [Apache-2.0](moonbitlang-x-LICENSE) | [moonbitlang-x-NOTICE](moonbitlang-x-NOTICE) |
| [moonbitlang/core](https://github.com/moonbitlang/core) | compiler-bundled | [Apache-2.0](moonbitlang-core-LICENSE) | [0.10.22 NOTICE](moonbitlang-core-NOTICE), [1.0.0-rc2 NOTICE](moonbitlang-core-1.0.0-rc2-NOTICE) |
| [mizchi/font](https://github.com/mizchi/font) | 0.8.0 | [Apache-2.0](moonbitlang-x-LICENSE) | No bundled upstream NOTICE |
| [mizchi/svg](https://github.com/mizchi/svg) | 0.2.3 | [Apache-2.0](moonbitlang-x-LICENSE) | No bundled upstream NOTICE |
| [mizchi/brotli](https://github.com/mizchi/brotli) | 0.2.2 | [Apache-2.0](moonbitlang-x-LICENSE) | No bundled upstream NOTICE |
| [mizchi/zlib](https://github.com/mizchi/zlib.mbt) | 0.4.10 | [Apache-2.0](mizchi-zlib-LICENSE) | No bundled upstream NOTICE |
| [Milky2018/moon_swash](https://github.com/moonbit-community/moon_swash) | 0.1.15 | [Apache-2.0](Milky2018-moon_swash-LICENSE) | No bundled upstream NOTICE |
| [Milky2018/moon_skrifa](https://github.com/moonbit-community/moon_skrifa.git) | 0.2.0 | [Apache-2.0](Milky2018-moon_skrifa-LICENSE) | No bundled upstream NOTICE |
| [Milky2018/moon_zeno](https://github.com/moonbit-community/moon_zeno.git) | 0.1.5 | [Apache-2.0](Milky2018-moon_zeno-LICENSE) | No bundled upstream NOTICE |
| [Milky2018/moon_yazi](https://github.com/moonbit-community/moon_yazi.git) | 0.1.4 | [Apache-2.0](Milky2018-moon_yazi-LICENSE) | No bundled upstream NOTICE |
| [moonbit-community/unicode-bidi](https://github.com/moonbit-community/tonyfettes-unicode) | 0.7.1 | [Apache-2.0](moonbitlang-x-LICENSE) | No bundled upstream NOTICE |

The core NOTICE is the complete upstream SDK file, including third-party component license texts and attributions. The x notice records the module source and copyright. Upstream notices are retained where supplied. The moonbitstack license copies are identical to the installed modules after normalizing Git line endings.

## Fonts and artwork

| Distributed files | Applicable license | Source, attribution and modifications |
| --- | --- | --- |
| `web/assets/inter.woff2` | [SIL OFL 1.1 + copyright](font-inter-OFL.txt) | [Inter project](https://github.com/rsms/inter); bundled font unchanged |
| `web/assets/instrument-serif.woff2` | [SIL OFL 1.1 + copyright](font-instrument-serif-OFL.txt) | [Instrument Serif project](https://github.com/Instrument/instrument-serif); bundled font unchanged |
| Capitole artwork, preview, practice variant, background PNG and Krita reference | [CC BY 4.0 full text](CC-BY-4.0.txt) | [Author, source URLs, source hash and changes](capitole-artwork-NOTICE.txt); [practice modifications](sample-artworks-NOTICE.txt) |
| In Bloom, Spooky Cute House and Rain City: original/practice/reference ORA and PNG, including `fixtures/samples/` | [CC BY 4.0 full text](CC-BY-4.0.txt) | [Per-work source, hashes, modifications and author statement](sample-artworks-NOTICE.txt) |
| `web/assets/import-samples/` | [Project MIT](../LICENSE) | Original format exercises generated by [build_format_samples.py](../scripts/build_format_samples.py) and the MoonBit core. |
| `fixtures/gradient16.ora` | [Project MIT](../LICENSE) | Original procedural gradient, generated by the independent test script; [fixture provenance](../fixtures/README.md) |
| `fixtures/krita-5.3.4.ora` and `.png` | [Project MIT](../LICENSE) | Project-generated Light study, independently exported by Krita; [fixture provenance](../fixtures/README.md) |

The artwork author also states **AI derivation prohibited**; the linked notices retain that statement and explain the actual format conversions and practice edits. No generative image model was used to create or split these artwork layers. Technical metadata and instruction code do not change the artwork license.

The complete CC BY 4.0 text was copied from [Creative Commons](https://creativecommons.org/licenses/by/4.0/legalcode.txt). File-level patterns, line-ending-normalized full-text hashes and source references are in [manifest.json](manifest.json).

## Verification and distribution

Run `python scripts/check_licenses.py` to check complete texts, source/license coverage of every bundled binary asset, resolved upstream licenses and notices. The core source-file check requires the license/notice files in its planned file list. The optional offline-web packager also verifies their bytes in its output archive. These checks cover their stated source-tree or archive scope; a source-file check alone does not verify a published registry package. Missing or stale notices fail the corresponding check.

Playwright and Pillow are development tools installed separately. Their implementation code is not included in the source or offline-web archives; `node_modules/` and `.mooncakes/` are excluded.
