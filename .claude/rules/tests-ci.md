---
paths:
  - "tests/**/*.py"
  - ".github/**"
  - "requirements.txt"
  - "tests/conftest.py"
  - "tests/test_conftest.py"
  - "tests/test_rules_paths.py"
  - "docs/TEST_SUITE_REVIEW.md"
---
# Tests and CI

## Tests

```bash
python -m pytest -q tests
```
Needs `pytest`. Tests that need bash (`gen_context.sh`), Node, a browser, Pillow or `kicad-cli` skip without them (resvg-py is required: `pip install -r requirements.txt`); set `THOMSONLINT_REQUIRE_TOOLS=1` to make such a skip a failure. Tests marked `kicad_cli` still may skip then (only CI's `kicad` job installs KiCad) unless `THOMSONLINT_REQUIRE_KICAD=1` is set too. `tests/staging.py` lists every file the review pipeline runs (`PIPELINE_FILES`): a new module it imports must be added there, or the pipeline tests fail with "could not check". The capture modules (`fusion_export`, `fusion_bridge`, `kicad_capture`, `capture_common`, `kicad-export.py`) are deliberately not in it: `run_review.py` imports them only to capture, and the pipeline tests replace the capture. A test of a step must run that step through its real entry point; a helper test alone does not show that `main()` calls it.

CI (`.github/workflows/tests.yml`) runs the suite on Windows and macOS only: Fusion doesn't run on Linux, and the path handling there assumes WSL. A second job, `kicad`, runs just the KiCad tests on Ubuntu with the real `kicad-cli` of every supported KiCad series, from KiCad's PPAs, without the libraries, so a kicad-cli change shows up there. **Nobody edits its series list:** the `kicad-series` job derives it from Launchpad's API on every run: each `ppa:kicad/kicad-<N>.<M>-releases` from `kicad_capture.MIN_KICAD_MAJOR` up that has published `kicad` for the runner's Ubuntu (a PPA can exist before its release, with only release candidates in it, as `kicad-11.0-releases` had in December 2026). A series of which no final build was ever published (only release candidates, betas …: Launchpad versions with a `~` qualifier before `~ubuntu`; a Debian revision, `9.0.0-1~ubuntu…`, is still a final build), and the dev nightly (`kicad-nightly` from `ppa:kicad/kicad-dev-nightly`), are `optional` (`continue-on-error`): their failure shows as a failed job without failing the run, and a series becomes required by itself once its release is out. Each job finds its kicad-cli from the package's file list (`dpkg -L`; the nightly installs beside a release) and passes it as `KICAD_CLI`. `kicad-series` reads `MIN_KICAD_MAJOR` from the source (`ast`), not by importing it, since it installs nothing. The `kicad` job runs on the Ubuntu `kicad-series` checked (its `runner` output, `ubuntu-$(lsb_release -rs)`, `-arm` on arm64; the architecture asked of Launchpad is the runner's own, `dpkg --print-architecture`), so `runs-on` is written once; a released series not built for that Ubuntu fails `kicad-series` with the Ubuntus it is built for: move its `runs-on` then. If Launchpad can't be reached (three tries), or lists no release from `MIN_KICAD_MAJOR` up, `kicad-series` fails and the KiCad tests don't run: a run never passes on a guessed list. The test project is in KiCad 9's file format so all of them read it.
