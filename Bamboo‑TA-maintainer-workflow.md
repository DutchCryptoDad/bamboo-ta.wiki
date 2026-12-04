# Bamboo‑TA maintainer workflow

Use this checklist to add or correct an indicator, verify the release, and publish Bamboo‑TA to PyPI. Run the commands from the repository root in Bash using Python 3.10 through 3.14. Stop when a check fails and investigate before continuing.

## 1. Check the starting point

```
git status --short
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[dev]'
python indicator_baselines.py compare
```

Run the baseline comparison before editing. If it already fails, record the failure and the installed dependency versions so you can distinguish it from a regression introduced by your change.

## 2. Add or correct the indicator

1. Place the implementation in the appropriate category under bamboo_ta/. Follow 00.AI_INSTRUCTIONS.md for the Series-first API, validation, naming, and docstring conventions.
2. For a new public indicator, register it and update the category and top-level exports. Add its module smoke-test hook.
3. Validate the calculation against an analytical example or an independent implementation. For a correction, add a focused regression test that fails on the old calculation and passes with the fix. Preserve intentional warm-up NaNs, indexes, and output names.
4. Run the focused check and update generated files. Replace my_indicator with the public function name.

```
indicator=my_indicator

python test_indicator.py "$indicator" 1d
python generate_type_stubs.py
python generate_type_stubs.py --check
python validate_indicator_docstrings.py
python validate_indicator_examples.py
python fetchdocstrings.py
git diff --check
```

Review the generated stubs and documentation before committing. For a refactor that preserves calculations, run python indicator_baselines.py compare again and keep the existing baseline files.

## 3. Review any baseline change

Use this step for a new public indicator or an intentional calculation correction. Generate candidate files outside the checkout:

```
review_dir=$(mktemp -d)

python indicator_baselines.py generate --review \
--output "$review_dir/indicator_baselines.json.gz" \
--manifest-output "$review_dir/indicator_baseline_manifest.json"
```

For a new indicator, use --expect-added. For a correction, replace it with --expect-changed.

```
python indicator_baselines.py diff \
--candidate-baseline "$review_dir/indicator_baselines.json.gz" \
--candidate-manifest "$review_dir/indicator_baseline_manifest.json" \
--expect-added "$indicator"

python indicator_baselines.py compare \
--baseline "$review_dir/indicator_baselines.json.gz" \
--manifest "$review_dir/indicator_baseline_manifest.json"

BAMBOO_TA_HYPOTHESIS_PROFILE=ci python -m pytest -q
```

The full suite compares against the authoritative files. For an intentional addition or correction, that one test can still report the pending baseline change while the candidates are under review. Investigate any other failures before promotion.

Review the candidate diff and independent calculation evidence. Once the candidate comparison passes and the diff contains exactly the intended indicator, promote the files and rerun the full suite:

```
cp "$review_dir/indicator_baselines.json.gz" tests/baselines/
cp "$review_dir/indicator_baseline_manifest.json" tests/baselines/

python indicator_baselines.py compare
BAMBOO_TA_HYPOTHESIS_PROFILE=ci python -m pytest -q
```

An unexplained mismatch is a reason to investigate the failing value, input, and dependency versions before changing the reference. See the baseline review guide (documentation/indicator_baselines.md).

## 4. Prepare the PyPI release

1. Set the version in bamboo_ta/__version__.py. Use YYYYMM, such as 202611, or a same-month revision such as 202611.1.
2. Move the release notes from Unreleased into a dated section in CHANGELOG.md and leave a fresh Unreleased heading.
3. Commit the intended release changes and confirm git status --short is empty. Confirm the version is unused on PyPI.
4. Build and verify the exact source archive:

```
./prepare-pypi-release.sh
```

For an additional TestPyPI upload, download, and installation check, run this instead:

```
./prepare-pypi-release.sh --testpypi
```

TestPyPI uses a separate account and API token. The script runs the full release gate and prints the verified .tar.gz path and production upload command after it succeeds. The archive is under /tmp, outside the Git checkout.

## 5. Publish, verify, and tag

1. Run the Twine command printed by the script. Use a production PyPI API token scoped to bamboo-ta. Upload the exact archive that passed verification.

```
/tmp/bamboo-ta-pypi.FsMXiE/venv/bin/python -m twine upload --repository pypi --username __token__ /tmp/bamboo-ta-pypi.FsMXiE/dist/bamboo_ta-202611.tar.gz
```

2. Install the published version in a fresh environment outside the checkout. Set version to the release you just uploaded.

```
version=202611
verify_dir=$(mktemp -d)

(
cd "$verify_dir"
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --index-url https://pypi.org/simple/ "bamboo-ta==$version"
python -m pip check
python -c 'from importlib.metadata import version; import sys; assert version("bamboo-ta") == sys.argv[1]' "$version"
bta-start-here --help
bta-test-indicators relative_strength_index 1d
bta-test-all-indicators 1d
)
```

3. After the public install passes, tag the exact commit used to build the archive. Run the following from the release checkout with origin pointing to the release repository.

```
git tag -a "v$version" -m "Bamboo-TA $version"
git push origin "refs/tags/v$version"
```

For a fix after publication, increment the revision and repeat the workflow. Run the release gate even for packaging- or documentation-only changes so stale test expectations surface before upload. PyPI publishing guide (documentation/publishing_to_pypi.md)

## Uploading to Pypi

### Preparations

Twine reads ~/.pypirc automatically. Create it in the home directory of the user who runs prepare-pypi-release.sh, on the machine where you upload.

```
(umask 077; touch ~/.pypirc)
chmod 600 ~/.pypirc
nano ~/.pypirc
```

Add these sections. If the file already has a [pypi] or [testpypi] section, update that section in place.

```
[pypi]
username = __token__
password = pypi-REPLACE_WITH_YOUR_PRODUCTION_TOKEN

[testpypi]
username = __token__
password = pypi-REPLACE_WITH_YOUR_TESTPYPI_TOKEN
```

Replace each placeholder with the full token, including its pypi- prefix. The file stores the tokens in plaintext, so keep it in your home directory with permissions set to 600. Use only the placeholders in your wiki. PyPA .pypirc documentation (https://packaging.python.org/en/latest/specifications/pypirc/)

Your existing script already works with this setup. ./prepare-pypi-release.sh --testpypi uses the [testpypi] token, and the production upload command it prints uses the [pypi] token. No script changes are needed.

Once ./prepare-pypi-release.sh prints Verified upload file, use that exact .tar.gz for both uploads. You don’t need to rebuild it between TestPyPI and PyPI.

### 1. Upload to TestPyPI

Replace the example path with the one your script printed:

```
archive="/tmp/bamboo-ta-pypi.XXXXXX/dist/bamboo_ta-202611.tar.gz"
release_dir="$(dirname "$(dirname "$archive")")"

"$release_dir/venv/bin/python" -m twine upload \
--repository testpypi --username __token__ "$archive"
```

When Twine asks for the password, paste your TestPyPI API token, including the pypi- prefix. If you already ran ./prepare-pypi-release.sh --testpypi successfully, it handled this upload and the download/install test for you. Skip straight to production.

If you uploaded manually, follow the download and install check in the publishing guide (documentation/publishing_to_pypi.md) before publishing to production.

### 2. Upload to production PyPI

```
"$release_dir/venv/bin/python" -m twine upload \
--repository pypi --username __token__ "$archive"
```

This time, paste your production PyPI API token for bamboo-ta. Then verify the public release from a fresh virtual environment:

```
python -m pip install "bamboo-ta==202611"
python -c 'import bamboo_ta; print(bamboo_ta.__version__)'
bta-test-indicators relative_strength_index 1d
```

Once the installed version is 202611 and the smoke test passes, tag the commit used for the build.

### 3. Testing in a tem directory

Install from production PyPI in a fresh environment outside the checkout:

```
  verify_dir=$(mktemp -d)
  (
    cd "$verify_dir" &&
    python3 -m venv .venv &&
    .venv/bin/python -m pip install --index-url https://pypi.org/simple/ "bamboo-ta==202611" &&
    .venv/bin/python -c 'import bamboo_ta; print(bamboo_ta.__version__)' &&
    .venv/bin/bta-test-indicators relative_strength_index 1d
  )
```

If it prints 202611 and the indicator check passes, tag the exact commit used to build the upload as v202611. For the next release, run --testpypi first if you want a staging check, then use the production upload command it prints for the same archive.

### Running from a Macbook

You can run ./prepare-pypi-release.sh on your MacBook from a Bamboo‑TA checkout with Python 3.10–3.14 available as python3. The script uses Bash and builds a pure-Python source archive, so this workflow doesn’t require the macOS wheel builder or Rosetta. 

If you’ve already built and verified the archive on Linux, you can copy just the .tar.gz to your Mac and upload that exact file. The printed command points to the Linux machine’s temporary Python environment, so use a local one instead:

````
python3 -m venv ~/.venvs/bamboo-publish
~/.venvs/bamboo-publish/bin/python -m pip install twine

archive="$HOME/Downloads/bamboo_ta-202611.tar.gz"
~/.venvs/bamboo-publish/bin/python -m twine upload --repository testpypi "$archive"
```
`
Twine will read the tokens from ~/.pypirc on the Mac. For a future production release, use the same command with --repository pypi. Since 202611 is
already on production PyPI, skip that upload for this version.
