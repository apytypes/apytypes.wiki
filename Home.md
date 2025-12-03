## 🛑 User documentation 🛑

All user documentation for APyTypes is found in a single location: https://apytypes.github.io/apytypes/
This Wiki is dedicated to APyTypes developers.

## I do not want to rebuild the entire project from source during development

Make an editable Python installation of APyTypes using the `-e` flag during the first installation of APyTypes. This can be done by running the following command inside the project directory:
```bash
python -m pip install --no-build-isolation --no-deps -vv -e .
```

Re-running this command will only build the parts of APyTypes that need re-building.

## I want to make a debugging build of APyTypes using `pip`

More info from [mesonbuild.com/meson-python](https://mesonbuild.com/meson-python/how-to-guides/debug-builds.html):

> For development work on native code in your Python package, you may want to use a debug build. To do so, we need to pass the -Dbuildtype=debug option, which is equivalent to -Ddebug=true -Doptimization=0, to meson setup. In addition, it is likely most useful to set up an editable build with a fixed build directory. That way, the shared libraries in the installed debug build will contain correct paths, rather than paths pointing to a temporary build directory which meson-python will otherwise use. IDEs and other tools will then be able to show correct file locations and line numbers during debugging.

```bash
pip install -e . --no-build-isolation -Csetup-args=-Dbuildtype=debug -Cbuild-dir=build-dbg
```

## I want to profile some APyTypes benchmarks using Flamegraph

Tested on Ubuntu 24.04
```
sysctl kernel.perf_event_paranoid=3
python3 -m pip install --config-settings=setup-args="-Dbuildtype=debugoptimized" .
flamegraph -- python3 ./bench.py
```

## Debug APyTypes using GDB
```
cd ${APYTYPES_TOP}
python3 -m pip install -v . --no-build-isolation -Csetup-args=-Dbuildtype=debug -Cbuild-dir=build-dbg
gdb
GDB #> exec-file python3
GDB #> symbol-file venv/lib/python3.12/site-packages/apytypes/_apytypes.cpython-312-x86_64-linux-gnu.so
```