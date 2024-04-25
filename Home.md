Welcome to the apytypes wiki!

## User documentation

All user documentation for apytypes are found in a single location: https://apytypes.github.io/apytypes/

## I do not want to rebuild the entire project from source during a development cycle

Make an editable Python installation of apytypes using the `-e` flag during the first installation of apytypes:
```bash
cd ${MY_APYTYPES_PROJECT_DIR}
python3 -m pip install --no-build-isolation --no-deps -vv -e .
```

Then, rebuild only parts of apytypes that need rebuilding:
```bash
ninja -C build/cp3*
```

Or rebuild apytypes followed by running the test suite:
```bash
ninja -C build/cp3* && python3 -m pytest lib/test
```