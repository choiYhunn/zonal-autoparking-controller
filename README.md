# Zonal autoparking controller

[한국어](README.ko.md) · [Technical record](README.en.md) · Four-zone CAN/Ethernet workshop, July 2026

Designed and integrated an ultrasonic-triggered parking maneuver on an HPC connected to four zone controllers and ECUs. The parking sequence uses timed steering and drive requests; the engineering challenge was matching logical commands to physical sensor and actuator behavior.

![Planned parking command phases and the four-zone physical communication path](docs/portfolio-overview.svg)

## Engineering work

- Detect a vehicle on the right, drive straight for 1 s, left-forward for 2.5 s, right-reverse for 3 s, then reverse until the rear distance is below 20 cm.
- Inspect the sensor response, distinguish missing and no-echo values, and debug steering polarity, state transitions and a Zone 3 drive-direction mismatch.
- Specify the sequence and test conditions; integrate and debug Python control code with AI-assisted edits on the supplied workshop baseline.

The public Python module is an independent portable reconstruction, not the original workshop runtime. It adds freshness checks, monotonic-time guards, scan timeout and stop-latching for host verification.

## Inspect and run

| Artifact | Purpose |
|---|---|
| [Architecture](docs/architecture.md) | HPC / ZCU / ECU interfaces and CAN IDs |
| [State machine](docs/parking-state-machine.md) | States, transitions and timing |
| [Debugging](docs/debugging.md) | Sensor and actuator issues |
| [Hardware evidence](results/hardware-evidence.md) | Original observations and limitations |
| [Controller](src/parking_controller.py) · [tests](tests/) | Portable model and regression tests |
| [Provenance](docs/provenance.md) | Historical code, observations and reconstruction boundaries |

```bash
python -m unittest discover -s tests -v
python -m src.demo
```

The demonstration uses synthetic sensor inputs. Original evidence shows sensor-frame reception and entry into rear approach, followed by timeout and a stop request; **final parking success was not established**. The last polarity correction was not followed by a preserved vehicle retest. Host tests do not establish vehicle safety, physical stopping or closed-loop parking accuracy.

MIT license applies to the public reconstruction; supplied workshop code is excluded.
