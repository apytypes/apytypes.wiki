Welcome to the APyTypes wiki!

## User documentation

All user documentation for APyTypes is found in a single location: https://apytypes.github.io/apytypes/

## I do not want to rebuild the entire project from source during development

Make an editable Python installation of APyTypes using the `-e` flag during the first installation of APyTypes. This can be done by running the following command inside the project directory:
```bash
python -m pip install --no-build-isolation --no-deps -vv -e .
```

Re-running this command will only build the parts of APyTypes that need re-building.

## I want to test some changes to the publishing job

Add this testing job step at the end of `.github/workflows/publish-test-pypi.yml`:

```yml
  # TESTING:
  publish-to-testpypi:
    name: Publish to TestPyPI 📦
    needs:
    - build-wheel
    - build-sdist
    runs-on: ubuntu-latest
    environment:
      name: testpypi
      url: https://test.pypi.org/p/apytypes/
    permissions:
      id-token: write  # IMPORTANT: mandatory for trusted publishing
    steps:
    - name: Download all the distributions
      uses: actions/download-artifact@v4
      with:
        pattern: apytypes-dist-*
        path: dist
        merge-multiple: true
    - name: Publish distribution 📦 to TestPyPI
      uses: pypa/gh-action-pypi-publish@release/v1
      with:
        repository-url: https://test.pypi.org/legacy/
        skip-existing: true  # Skip if already published this exact version

```