Welcome to the APyTypes wiki!

## User documentation

All user documentation for APyTypes is found in a single location: https://apytypes.github.io/apytypes/

## I do not want to rebuild the entire project from source during development

Make an editable Python installation of APyTypes using the `-e` flag during the first installation of APyTypes. This can be done by running the following command inside the project directory:
```bash
python3 -m pip install --no-build-isolation --no-deps -vv -e .
```

Then, rebuild only parts of APyTypes that need rebuilding:
```bash
ninja -C build/cp3*
```

Or rebuild APyTypes followed by running the test suite:
```bash
ninja -C build/cp3* && python3 -m pytest lib/test
```