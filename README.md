# TIME REAPER ULTIMATE

**Version:** 3.0.0  
**Creator:** Braneeth Aathis  
**Type:** Offline, terminal-only Python animation

TIME REAPER is a dramatic terminal show with a deliberately ridiculous finale. Run it, watch the cinematic effects, type `1+1`, and let the terminal announce the answer like it saved the universe.

## Feature collection

- Animated ASCII title and skull reveal
- Character-by-character boot messages
- Matrix-style falling characters
- Starfield / warp effect
- Fake cinematic boot and diagnostic logs
- Animated progress bars
- Core heartbeat waveform
- Rotating orbital radar indicator
- Hexadecimal data stream
- Binary waterfall
- Expanding and contracting ASCII tunnel
- Grid scanning effect
- Flickering glitch and signal-restoration scene
- ASCII starburst
- Random humorous system events
- Five color themes: matrix, ice, inferno, violet, classic
- Replayable extra-scene control menu
- Restricted arithmetic prompt using a safe AST parser (never `eval`)
- Quick mode and no-menu option
- Runs offline; no third-party runtime dependencies

> **Safety/accuracy note:** All computer, satellite, scan, core, and network-style messages are theatrical text effects. The program does not connect to, scan, or modify any external system or device.

## Requirements

- Python 3.8 or newer
- Windows, macOS, Linux, or Android Termux terminal
- No extra Python packages are needed to run from source

## Run directly from the source folder

```bash
python -m time_reaper
```

On Windows, you can also run:

```powershell
py -m time_reaper
```

## Install as a command

After the project is published to PyPI under the name `time-reaper-braneeth`:

```bash
python -m pip install time-reaper-braneeth
reaper
```

Options:

```bash
reaper --theme ice
reaper --theme inferno --quick
reaper --no-menu
reaper --version
```

If your terminal says `reaper` is not found after installation, use `python -m time_reaper` (or `py -m time_reaper` on Windows) and check that Python's Scripts directory is on PATH.

## Android Termux

```bash
pkg update
pkg install python
python -m pip install time-reaper-braneeth
reaper
```

The package name may not be available on PyPI until the author publishes it. If it is not published yet, run from the extracted source folder with `python -m time_reaper`.

## Windows

1. Install Python 3 from the official Python website and enable the option to add Python to PATH.
2. Open PowerShell in the extracted project folder.
3. Run `py -m pip install .` to install the package from that folder.
4. Run `reaper` (or `py -m time_reaper`).

You can also double-click `windows\run_reaper.bat` to launch from the extracted source tree.

## Tests

From the project root:

```bash
python -m unittest discover -s tests -v
```

## Publish it publicly

See `PUBLISHING.md` for beginner-friendly instructions to publish the source on GitHub and the installable package on PyPI. The PyPI project name is not reserved until a successful first publication; check availability before announcing the install command.

## License

MIT. See `LICENSE`.
