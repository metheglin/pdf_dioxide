# Changelog

Version scheme: `<upstream pdf_oxide version>.<pdf_dioxide build>`
(`.claude/rules/versioning.md`). Every fourth-segment bump gets an entry here;
breaking changes to the wrapper or the Ext surface are called out explicitly.

## 0.3.78.4.fix20261128

**Exception build (patched upstream), prerelease.** pdf_oxide 0.3.78 keeps the
decoded images of every Form XObject it has seen for as long as the document
is open, with no limit on their size; on a scanned PDF that is tens of
gigabytes. The build tree now limits that cache to 64 MiB. No API change and
no change in any result. Parity baseline is unchanged (pdf_oxide **0.3.78**,
tag `ad49c4cb`). Everything in 0.3.78.3.fix20261126 is still in.

### What changes for callers

Measured on a 569-page scanned PDF (385 MB, 41,332 images, nearly all inside
Form XObjects), calling `extract_images` on every page of one open document.
Memory is the process's physical footprint on macOS (`vmmap --summary`), not
RSS: RSS leaves out compressed memory and showed only 4.8 GB for the "before"
run.

| | before (0.3.78.3.fix20261126) | now |
|---|---|---|
| peak memory | 60.2 GB | 1.0 GB |
| memory after the last page | 15.7 GB | 0.9 GB |
| time for all pages | 31.2 s | 13.6 s |

- Of the 1.0 GB, 0.75 GB is there right after `open`: the document keeps the
  whole file in memory (upstream's
  https://github.com/yfedoseev/pdf_oxide/issues/2657, not touched here).
- `extract_images` returns the same list as before: identical on all 569
  pages of that file and on 51 other PDFs.
- `extract_images` still decodes the pixels of the page it is asked for (up
  to a few hundred MB on the heaviest pages), and frees them when it returns.
  It only stopped keeping them. Reading image metadata without decoding is a
  separate change.
- A Form XObject whose images decode to more than 64 MiB is decoded again
  each time a page paints it. Smaller ones are reused from the cache as
  before.

### Exception build — expires at the next sync

- Fork branch (own fork `metheglin/pdf_oxide`): `pdf_dioxide/ad49c4cb-fixtrailer`
  at `78f726f0`: the tree of 0.3.78.3.fix20261126 (`010144fc`) + one commit
  (`3cf9724d`) + a version-metadata commit. Crate version
  `0.3.78+fixtrailer.fix20261128`, visible as `PdfDioxide::UPSTREAM_VERSION`.
- Patch and its upstream issue:

  | patch | file | upstream |
  |---|---|---|
  | the per-form image cache is bounded by the size of the image data it holds (64 MiB, least recently used evicted first), not only by 1,024 entries; a list over the budget is neither kept nor copied | `src/document.rs` (`FormImagesCache`) | https://github.com/yfedoseev/pdf_oxide/issues/2658 (fixed on the unreleased 0.3.79 branch, same budget) |

- Deviations from `.claude/rules/versioning.md`: **not opt-in** (a memory fix
  with identical results has no mode worth keeping off), and **one branch,
  several patches**, as in the earlier exception builds.
- Pinning: `gem "pdf_dioxide", "0.3.78.4.fix20261128"`.
- Expiry: redundant at the sync to pdf_oxide 0.3.79.

## 0.3.78.3.fix20261126

**Exception build (patched upstream), prerelease.** A slowdown of pdf_oxide
0.3.78 on PDFs whose page dictionaries are large and share one object stream
(CAD exports with several hundred viewports per page) is fixed in the build
tree. No API change and no change in any result: only the time differs. Parity
baseline is unchanged (pdf_oxide **0.3.78**, tag `ad49c4cb`). Everything in
0.3.78.2.fix20261118 is still in.

### What changes for callers

Measured on a 278-page CAD export (120 MB) and on synthetic files with 660
viewports per page:

| | before (0.3.78.2.fix20261118) | now |
|---|---|---|
| `page_rotation`, 278-page export | about 27 s **per call** | 1.7 s for all 278 pages |
| first `extract_text`, 278-page export | 129 s | 4.1 s |
| first `extract_text`, synthetic 70 pages / 150 pages | 55 s / about 10 min | 2.8 s / 3.4 s |

- Everything that reads a page property through the editor (`page_rotation`,
  page boxes) and everything that loads page dictionaries gets faster on such
  files. Text, rotations and all other results are identical: checked page by
  page on the export and on the test PDFs.
- Other PDFs take the same code path as before, except that the editor now
  lists a document's pages once instead of once per call.
- The first `extract_text` of a document still grows with the page count up to
  64 pages (2 s at 60 such pages). That part is upstream's
  https://github.com/yfedoseev/pdf_oxide/issues/2697 and is not touched here.

### Exception build — expires at the next sync

- Fork branch (own fork `metheglin/pdf_oxide`): `pdf_dioxide/ad49c4cb-fixtrailer`
  at `010144fc`: the tree of 0.3.78.2.fix20261118 (`0c09e786`) + one commit
  (`5295dbb4`) + a version-metadata commit. Crate version
  `0.3.78+fixtrailer.fix20261126`, visible as `PdfDioxide::UPSTREAM_VERSION`.
- Patches and their upstream issues:

  | patch | file | upstream |
  |---|---|---|
  | an object stream that decodes to more than 1 MiB is kept decoded (up to 64 MB of them) and only the member asked for is parsed | `src/objstm.rs` (`DecodedObjectStream`), `src/document.rs` (`load_compressed_object`) | https://github.com/yfedoseev/pdf_oxide/issues/2704 (fixed on the unreleased 0.3.79 branch) |
  | `DocumentEditor` walks the source page tree once and keeps the page list | `src/editor/document_editor.rs` (`get_page_refs`) | not yet filed |

- Deviations from `.claude/rules/versioning.md`:
  - **Not opt-in.** A performance fix with identical results has no mode worth
    keeping off.
  - **One branch, several patches**, stacked on the 0.3.78.2.fix20261118 tree.
- Memory: up to 64 MB of decoded object streams may be held per open document,
  in addition to the existing 64 MB object cache. Only documents with an object
  stream over 1 MiB use any of it.
- Pinning: `gem "pdf_dioxide", "0.3.78.3.fix20261126"`.
- Expiry: at the sync to pdf_oxide 0.3.79 the first patch is expected to be
  redundant; check the second against upstream before re-declaring it.

## 0.3.78.2.fix20261118

**Exception build (patched upstream), prerelease.** Non-embedded Japanese
fonts: three defects of pdf_oxide 0.3.78 in rendering, one of them also in
text extraction, are fixed in the build tree ahead of upstream's 0.3.79. No
API change: same parity surface, same Ext surface. Parity baseline is
unchanged (pdf_oxide **0.3.78**, tag `ad49c4cb`). Everything in
0.3.78.1.fix20261111 is still in.

### What changes for callers

| | before (0.3.78.1.fix20261111) | now |
|---|---|---|
| Half-width Latin letters, digits and symbols in a non-embedded Japanese font (Identity-H, no `/ToUnicode`) | **text**: Latin-1 / Latin Extended junk ("Cocon" as `ĊĶĪĶĵ`); **render**: missing or junk | correct in both |
| Ideographs the CID table mapped to a radical form (示, 長, 民, 戸, 青, ...) in such a font | **text**: a radical code or another character ("長" as U+2ED1, "民" as "工"); **render**: missing where the fallback font has no radical forms | correct in both |
| Digits and Latin text in a non-embedded font under `UniJIS-UCS2-H`, `90ms-RKSJ-H` and the other Japanese predefined CMaps | **render**: laid out at the full-width advance, overlapping what follows | **render**: at the font's own widths |
| A character neither the chosen font nor the CJK fallback has (Latin, digits, bullets, circled numbers where Droid Sans Fallback is the only CJK font) | **render**: nothing | **render**: taken from another installed font, if one has it |
| A character painted from a fallback font | **render**: advanced by the fallback font's width | **render**: advanced by the PDF font's width |

- **`extract_text` and everything built on it change** on pages that use a
  non-embedded Identity-H Adobe-Japan1 font: junk becomes text, radical forms
  become ideographs. Pages without such fonts extract exactly as before.
- **`render_page` changes** on pages with non-embedded Japanese fonts. Other
  pages render byte-identically.
- Rendering still depends on the fonts installed on the host. A font name
  pdf_oxide looks for must be present (DejaVu Sans, Liberation Sans, Arial,
  Noto Sans, ...): without one, text is still drawn as filled rectangles. A
  character no installed font has is still not drawn (circled 11-20 need a
  font such as IPA Gothic).

### Exception build — expires at the next sync

- Fork branch (own fork `metheglin/pdf_oxide`): `pdf_dioxide/ad49c4cb-fixtrailer`
  at `0c09e786`: the tree of 0.3.78.1.fix20261111 (`a5c97488`) + one commit per
  patch below + a version-metadata commit. Crate version
  `0.3.78+fixtrailer.fix20261118`, visible as `PdfDioxide::UPSTREAM_VERSION`.
- Patches and their upstream issues:

  | patch | file | upstream |
  |---|---|---|
  | Adobe-Japan1 CID table completed from Adobe's `Adobe-Japan1-UCS2`: 6,458 missing CIDs added, 266 radical-form entries corrected; other existing entries untouched | `src/fonts/cid_mappings/adobe_japan1.rs` | https://github.com/yfedoseev/pdf_oxide/issues/2189, https://github.com/yfedoseev/pdf_oxide/issues/1060 (fixed on the unreleased 0.3.79 branch) |
  | the 22 Adobe-Japan1 predefined CMaps bundled as code-to-CID tables; the renderer reads `/W` at that CID | `src/fonts/predefined_cmap.rs` (new), `src/fonts/font_dict.rs` (`painted_glyph_width`) | https://github.com/yfedoseev/pdf_oxide/issues/1626 (fixed on the unreleased 0.3.79 branch) |
  | a missing glyph is taken from any face of the font database; a fallback glyph advances by the PDF width | `src/rendering/text_rasterizer.rs` | not yet filed |

  The two generated files come from `tools/gen_japan1_cid_table.py` and
  `tools/gen_predefined_cmaps.py` in this repository.
- Deviations from `.claude/rules/versioning.md`:
  - **Not opt-in**, for the same reason as before: these are table and layout
    corrections with no meaningful wrong mode to keep.
  - **One branch, several patches**, stacked on the 0.3.78.1.fix20261111 tree.
  - **Narrower than upstream on purpose.** Upstream 0.3.79 applies the
    predefined-CMap widths to text extraction too and regenerates the whole CID
    table. Here the widths reach the renderer only, and existing CID entries
    other than radical forms are kept, so that text which extracts correctly
    today does not move. Expect further extraction changes at the 0.3.79 sync.
- Third-party data: both tables derive from Adobe's CMap resources
  (BSD-3-Clause). The notice is in the fork's `NOTICE` and in this gem's README.
- Pinning: `gem "pdf_dioxide", "0.3.78.2.fix20261118"`.
- Expiry: at the sync to pdf_oxide 0.3.79 the first two patches are expected to
  be redundant; check the third against upstream before re-declaring it.

## 0.3.78.1.fix20261111

**Exception build (patched upstream), prerelease.** Four image defects in
pdf_oxide 0.3.78 are fixed in the build tree ahead of upstream's 0.3.79. No API
change: same parity surface, same Ext surface as 0.3.78.0. Parity baseline is
unchanged (pdf_oxide **0.3.78**, tag `ad49c4cb`).

### What changes for callers

| | before (0.3.78.0) | now |
|---|---|---|
| Flate image whose `/DecodeParms` `BitsPerComponent` is not 8 (PNG predictor), incl. 16-bit images | decoded as horizontal colour noise, no error | decoded correctly |
| Image with `/ColorSpace [/DeviceRGB]` (also `[/DeviceGray]`, `[/DeviceCMYK]`) | missing from `render_page` and `extract_images` | rendered and extracted |
| Stencil mask (`/ImageMask true`) | rendered, but `extract_images` returned nothing | also returned by `extract_images`, as a 1-bit gray image (painted samples black) |
| 1-bit `/Indexed` image with `/CCITTFaxDecode` | missing from `render_page` (blank page) and `extract_images` | rendered and extracted |

The third row is the only one that changes a result that was not simply
broken: **`extract_images` (and everything built on it) now returns more
images on pages that carry stencil masks** — typically scanned pages stored as
one full-page CCITT stencil, which used to look like pages with no image.
`render_page` output is unchanged for stencils.

### Exception build — expires at the next sync

- Fork branch (own fork `metheglin/pdf_oxide`): `pdf_dioxide/ad49c4cb-fixtrailer`
  at `a5c97488`, i.e. the `v0.3.78` tag + the trailer patch of 0.1.2 + one
  commit per patch below + a version-metadata commit. Crate version
  `0.3.78+fixtrailer.fix20261111`, visible as `PdfDioxide::UPSTREAM_VERSION`.
- Patches and their upstream issues (all four are fixed upstream on the
  unreleased 0.3.79 branch, which is not public yet):

  | patch | file | upstream issue |
  |---|---|---|
  | PNG predictor steps back one whole pixel, `ceil(Colors x BitsPerComponent / 8)` bytes | `src/decoders/predictor.rs` | https://github.com/yfedoseev/pdf_oxide/issues/2243 |
  | one-element device colour space array reads as the bare name | `src/extractors/images.rs` (`parse_color_space`) | https://github.com/yfedoseev/pdf_oxide/issues/3099 |
  | a stencil mask lists as a 1-bit gray image where a page's images are listed | `src/extractors/images.rs` (`stencil_mask_as_gray_image`), `src/document.rs` | https://github.com/yfedoseev/pdf_oxide/issues/3100 |
  | an Indexed fax image is decoded before the palette lookup | `src/extractors/images.rs` | https://github.com/yfedoseev/pdf_oxide/issues/3101 |

- Deviations from `.claude/rules/versioning.md`:
  - **Not opt-in.** Like the trailer patch, these are decoder / parser
    corrections with no meaningful "decode it wrongly" mode and no Ext method
    to gate them behind, so they are unconditional. Inputs that already decoded
    correctly are unaffected (8-bit predictors, bare-name colour spaces,
    unfiltered Indexed images, CCITT DeviceGray images: each has a regression
    test in the fork). The stencil change is the one behavioural addition; it
    matches what upstream ships in 0.3.79.
  - **One branch, several patches.** The rule asks for "base + one patch" per
    branch, but the gem builds from a single tree, so the four commits are
    stacked on the existing `-fixtrailer` branch. They are dropped together at
    the next sync.
- Pinning: a prerelease is never picked by `~> 0.3.78`. Consumers pin it
  explicitly: `gem "pdf_dioxide", "0.3.78.1.fix20261111"`.
- Expiry: at the sync to pdf_oxide 0.3.79 the four image patches are expected
  to be redundant. Start from the unpatched tag and re-declare only what
  upstream still lacks (the trailer patch has no upstream issue yet, so check
  it separately).

## 0.3.78.0

**Switched to pinned mode.** The sibling checkout now sits on the `v0.3.78`
release tag instead of tracking `main`, so the gem leaves the `0.1.x`
tracking series and takes the `<upstream release>.<build>` scheme. Upstream
baseline: pdf_oxide **0.3.78** (tag `ad49c4cb`) plus the local trailer patch
(`UPSTREAM_VERSION` reports `0.3.78+fixtrailer`).

No API change from 0.1.2 — same parity surface, same Ext surface.

### Distribution: precompiled gems only

The gem is now shipped **exclusively as platform (native) gems** with the
compiled extension bundled. Installing one needs no Rust toolchain, no cargo
and no network fetch of crates; `gem install` just unpacks.

| platform | Ruby |
|---|---|
| `arm64-darwin-24` | the building host's Ruby (4.0) |
| `aarch64-linux` | 3.4 and 4.0 |
| `x86_64-linux` | 3.4 and 4.0 |

- Build them all with `tools/build_release.sh`; verify a Linux artifact in a
  Rust-less container with `tools/verify_native_gem.sh`.
- **No source gem is published.** `rake build` / `rake install` still exist for
  development, but they compile Rust at install time and are not the delivery
  path.

## 0.1.2

Parity baseline: pdf_oxide **0.3.78** (tag `ad49c4cb`). The previous baseline
was unreleased main (`3be1951`); the sibling checkout now sits on a release tag.

### Parity (re-sync to 0.3.78)

- `LineCap#inspect` / `LineJoin#inspect` (upstream added `__repr__` to both).
- `PdfDioxide::Ext.content_operators` now emits `"s"` for the new
  `Operator::CloseAndStroke` variant (ISO 32000-1 Table 60: close and stroke,
  `h S`). Previously that operator did not exist upstream.
- No behaviour changes to existing methods: the large python.rs diff is a pure
  move of `new` / `from_bytes` / `authenticate` / `save_encrypted` /
  `to_bytes_encrypted` into a separate `#[pymethods]` block (upstream did it so
  static analysis stops treating a `password` argument as tainting the whole
  block). Bodies are identical.

### Ext: `experimental_render_page` graduated

Upstream 0.3.78 fixes issue #1309 in `render_page` itself (it now resolves an
indirect Form XObject `/Resources` before loading fonts), so the 0.1.1 fork
patch and its opt-in flag are gone.

- **`PdfDocument#render_page` is now correct on its own** — use it.
- `experimental_render_page` is kept for one release as a deprecating shim:
  it warns once per process and delegates to `render_page`. Registry entry is
  `status: :graduated, graduated_in_upstream: "0.3.78"`. It will be deleted in
  a later release.

### Exception build (patched upstream) — expires at the next sync

- Fork branch (own fork `metheglin/pdf_oxide`): `pdf_dioxide/ad49c4cb-fixtrailer`,
  cut from the `v0.3.78` tag. Crate version `0.3.78+fixtrailer`, visible as
  `PdfDioxide::UPSTREAM_VERSION`.
- Patch: `src/xref.rs` traditional-xref parser. ISO 32000-1 7.5.5 does not
  require whitespace between the `trailer` keyword and its dictionary, so
  `trailer<</Size 5>>` (what linearized writers commonly emit) is well-formed;
  the parser dropped the dict, losing `/Prev` and leaving every earlier xref
  section unmerged. Upstream issue: not yet filed.
- Deviation from `.claude/rules/versioning.md`: the rule wants an exception
  patch to be **opt-in behind a flag** so parity methods stay byte-identical.
  That does not apply to a parser-level fix — there is no meaningful "parse the
  trailer incorrectly" mode, and no Ext method to gate it behind. The patch is
  therefore unconditional. It only *adds* handling for the glued form, so files
  that already parsed are unaffected.

## 0.1.1

Parity baseline: pdf_oxide main @ `3be1951` (crate version 0.3.77 + 95
unreleased commits); re-synced (python.rs +8 lines → 1 new getter, below).

### Parity (re-sync to main @ `3be1951`)

- `TextSpan#page_bbox` (new upstream getter: bbox with text-matrix rotation
  resolved to an axis-aligned page-space hull).

### Exception build (patched upstream) — expires at the next sync

- Upstream issue: https://github.com/yfedoseev/pdf_oxide/issues/1309 (text in
  a Form XObject whose `/Resources` is an indirect reference is not rendered).
- Fork branch (own fork `metheglin/pdf_oxide`): `pdf_dioxide/3be1951-fix1309`,
  cut from `3be1951`; one commit adding the opt-in
  `RenderOptions::resolve_form_resources` (default off — `render_page` is
  byte-identical to upstream). Crate version `0.3.77+fix1309`, visible as
  `PdfDioxide::UPSTREAM_VERSION`.
- Exposed only through Ext: `PdfDocument#experimental_render_page(page, **opts)`
  (same kwargs as `render_page`). Graduates into `render_page` when the
  upstream fix lands.

### Ext (pdf_dioxide-only, `require "pdf_dioxide/ext"`)

Object-model and content-stream access — the layer upstream exposes to Rust
but to no binding:

- `PdfDioxide::Ext::ObjectRef` (`5 0 R`, value semantics) and
  `PdfDioxide::Ext::Stream` (`#dict` / `#data` / `#raw_data`).
- `PdfDocument#page_object`, `#catalog_object`, `#trailer_object`,
  `#load_object(ref)`, `#resolve(obj)`, `#form_xobject?(ref)`,
  `#page_content(index)`, `#stream_data(ref)`.
- `PdfDioxide::Ext.content_operators(bytes, text_only: false)` — content
  stream as `[mnemonic, *operands]` arrays.
- Object mapping: Dictionary→Hash (String keys), Name→Symbol, String→binary
  String, Reference→ObjectRef, Stream→Stream.
- Not available for encrypted PDFs: `Stream#data` / `#stream_data` raise
  `PdfDioxide::UnsupportedError` (stream decryption is `pub(crate)` upstream).

### Versioning

- `VERSION` switched to the four-segment scheme; added `PdfDioxide::PARITY`,
  `PdfDioxide::UPSTREAM_VERSION` (linked crate, set natively),
  `PdfDioxide::CARGO_FEATURES` and `PdfDioxide.version_info`.

## 0.1.0

Initial port of python.rs (594 / 610 tracked items).
