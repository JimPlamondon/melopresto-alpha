# Convert a score to MeloPresto

## Convert a MusicXML exercise

Run these commands from the Alpha source root. Use Python 3.13 and a current stable Rust toolchain. Rust 1.85 does not support the integer midpoint used by the workspace; use at least Rust 1.87 for that API. The hosted build used stable Rust, not a minimum-version matrix.

```sh
python3.13 -m venv .venv
. .venv/bin/activate
python -m pip install -r tools/musicxml_to_melo/requirements.txt
cargo build --manifest-path Libraries/melo/Cargo.toml --locked --release -p melo-api --example chord_name
mkdir -p out
python -m tools.musicxml_to_melo.cli stock tools/tests/fixtures/stock_musicxml_c_major.musicxml --output out/demo.melo.musicxml --analysis out/demo.analysis.json
```

This first-party example contains a short C-major exercise. The enriched output is Melo-MusicXML version 5. The analysis sidecar is a local working file and can contain names and paths from your machine. Inspect it before sharing. For more material, substitute a score you have permission to use; the converter does not check publication rights.

## Validate the generated file

Install `xmllint` (Debian: the `libxml2-utils` package) and install the [Schematron checker’s Python dependency](../notation/musicxml/README.md) in the activated environment. The conversion itself does not need SaxonC.

```sh
python -m pip install saxonche==13.0.0
export XML_CATALOG_FILES="$PWD/notation/musicxml/schema/catalog.xml"
xmllint --noout --schema notation/musicxml/schema/musicxml.xsd out/demo.melo.musicxml
python notation/musicxml/tests/schematron.py notation/musicxml/tests/validations/melo.xsl out/demo.melo.musicxml
```

Both commands should exit successfully. For music files you intend to share in issues or pull requests, follow the [fixture-rights policy](CONVERTER-FIXTURE-RIGHTS.md).

- [Melo-MusicXML](../notation/musicxml/README.md) documents the schema and ordinary MusicXML fallback.
- [Melo-MEI](../notation/mei/README.md) documents the direct MEI conversion and validators.
- [Melo-SmuFL](../notation/smufl/README.md) documents the proposed glyphs and implementation.
- For corpus adapters, run `python -m tools.tims_to_melo --help` and the selected subcommand's `--help`. Input corpora and analyses must be supplied separately. The toolchain does not convey a license to any corpus.

## Validate the TiMS-to-MeloPresto research authority

The repository includes the 144-file, MeloPresto-authored research authority
under `research/tims_to_melopresto/`, including its `.license` sidecars. The
third-party source corpora remain outside the repository. Run the offline
checker from the repository root:

```sh
python tools/check_tims_to_melo_data.py --root research/tims_to_melopresto --mode incremental
```

The unit-test smoke check runs the same command against this real checked-in
authority. Use `--mode final` only after populating the restricted local
partition described by `research/tims_to_melopresto/restricted-data.md`.
