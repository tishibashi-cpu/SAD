# SAD
This is a fork version of K.Oide's SAD repository.

## Headless build for Shinku

From a clean checkout with GNU make, a C compiler, gfortran and yacc (bison), on
Apple Silicon (on Linux without `OSTYPE=darwin`):

```sh
make -j4 all OSTYPE=darwin USE_X11=NO USE_TCLTK=NO USE_PYTHON=NO
export SHINKU_SAD="$PWD/bin/gs"
shinku-sadcheck --no-cache
```

Rebuild all objects after changing compiler flags. The default in sad.conf is
-O2 to preserve non-finite values during unstable-orbit detection. A headless
build skips the graphical documentation example. Run the doc target separately
in a graphical build.

The exit fringe in src/tbende.f uses the same radiation flag for the high-field
exit slice as at the entrance. This is the experimental Shinku exit-ramp
correction. It changes Emittance[] and requires physics review before use for
machine settings. The photon direction in src/photons.f uses the reference
frame to avoid rotating the photon twice.

With shinku-sim installed, run the following in the Shinku source tree to check
the orbit and optics repeatedly in fresh processes:

```sh
python3 -m pytest -q tests/test_sources.py tests/test_superkekb.py
for n in 1 2 3 4 5; do
    python3 -m pytest -q tests/test_tunes.py || exit 1
done
```
