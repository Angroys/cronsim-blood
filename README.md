# cronsim-blood: a port of the Python library cronsim in Blood

cronsim-blood is an independent port of part of the Python library [cronsim](https://github.com/cuu508/cronsim) 2.9 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: times of a cron expression, the way Debian's cron finds them. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/dates.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`CronSim` in both directions, for 5 and 6 fields with names, lists, ranges, steps, `L`, `LW` and `#`, and `CronSimError`

**Limits:** No time zones with daylight saving time, only naive times and fixed offsets. No `explain`, and the parsed sets of values are not attributes. The error text does not name the bad field.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/cronsim-blood.git
cd cronsim-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("cronsim")
```

## Tests

3 tests in Blood, and 2706 cases with the same result as the original.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| 200 times of a weekday schedule | 3.92 | 0.669 | 5.9 times faster |
| Next time of 70 expressions | 2.44 | 0.575 | 4.2 times faster |
| Last 50 month ends | 2.95 | 0.165 | 18 times faster |
| Next five leap days | 0.8 | 0.0225 | 36 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can cronsim-blood replace the Python library cronsim?

Only for the part it covers: `CronSim` in both directions, for 5 and 6 fields with names, lists, ranges, steps, `L`, `LW` and `#`, and `CronSimError`. No time zones with daylight saving time, only naive times and fixed offsets. No `explain`, and the parsed sets of values are not attributes. The error text does not name the bad field. For input it does not cover it stops with an error. You build it yourself, and importing cronsim still loads the original.

### Is cronsim-blood faster than cronsim?

In the main task (200 times of a weekday schedule) this project measured 3.92 ms for the original and 0.669 ms for the Blood version, which is 5.9 times faster. No measured task was slower.

### Does cronsim-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under BSD-3-Clause, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
