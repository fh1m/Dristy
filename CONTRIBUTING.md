# Helping with Dristy

You don't need the board for most of it.

```bash
pip install pytest pyserial pillow numpy -e dristy/dristy-py
python -m pytest -q dristy/dristy-py/tests dristy/firmware/hl-isp-dumper/tests
cd dristy/firmware/k210
python -m pytest -q --rootdir . tests $(sed 's/^/--deselect /' tests/stale.txt)
```

You need `gcc`: the firmware tests compile parts of the firmware for your own computer. GitHub runs the same commands on every change.

**`tests/stale.txt` is a list of tests that fail, and it's a good place to start.** They check fingerprints, a version number and file lists from before this was called Dristy. Bring one up to date, take it off the list, and send that.

If you have a SEN0305, say what you saw on it, and say which firmware was on it. A test that passes on a laptop isn't a camera that works. If a build fails, don't flash what's in `dist/`: it may be yesterday's.
