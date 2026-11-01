# fpga-logic-analyzer

An 8-channel logic analyzer built on a DE10-Lite (MAX 10). It samples GPIO pins at 100+ MHz into block RAM, triggers on an edge or a pattern, keeps the samples before and after the trigger, and sends the capture over UART to a Python client that plots it and exports `.vcd` for PulseView and GTKWave. I use it to measure my other projects.

<!-- photo:start -->
<!-- photo:end -->

<!-- results:start -->
<!-- results:end -->

## How it works

```
 8 GPIO inputs --> 2-FF sync --> rate divider --> trigger unit (edge / pattern + mask)
                    (sample clock, PLL 100+ MHz)          |
                                                          v
                               pre-trigger ring buffer in dual-clock M9K RAM
                                                          | read side
                                                          v
 PC  <-- CP2102 <-- UART TX/RX + command parser <-- control FSM (50 MHz)
 Python client: plot (matplotlib) + .vcd export
```

- **Two clock domains.** A PLL sample clock (100 MHz+) and the 50 MHz control clock. Every input goes through a 2-flip-flop synchronizer.
- **Pre-trigger ring buffer.** Samples are written continuously into dual-clock block RAM (about 8 channels × 64k samples), so the capture keeps what happened before the trigger as well as after.
- **Trigger unit.** Edge or pattern triggers, with a don't-care mask per channel.
- **Control state machine.** IDLE → ARMED → WAITING → TRIGGERED → DONE. Status bits are synchronized and multi-bit settings are handshaked across the two clock domains.
- **UART commands** through a CP2102: set rate, set trigger, arm, status, read.

## Hardware

| Part | Notes |
|---|---|
| Terasic DE10-Lite | 10M50DAF484C7G |
| CP2102 USB-UART | 3.3 V |
| Jumpers | probes to the device under test, shared ground |
| USB logic analyzer | reference for accuracy checks |

## Build and run

Toolchain: Quartus Prime Lite, Timing Analyzer, SignalTap, cocotb + Icarus Verilog, Python (pyserial, matplotlib), PulseView.

```bash
cd tb && make                                   # cocotb tests
pip install pyserial matplotlib
python client/capture.py COMx --rate 100M --trigger rise:0 --out capture.vcd
```

Open the Quartus project, compile, program over USB-Blaster, then open `capture.vcd` in PulseView or GTKWave.

## Verification

- A Python golden model predicts the buffer contents and trigger position for random inputs; cocotb compares every sample.
- Separate tests per trigger mode, sample rate and buffer wrap, run in CI.
- On hardware: an on-board counter drives spare pins looped back to the inputs, then real signals (the STM32 bench's servo PWM, the tank's UART) are captured and compared with a USB logic analyzer.

## Photos and captures

<!-- DE10-Lite capturing servo PWM, PulseView vs USB analyzer, tank UART trigger capture -->

## Repo layout

```
rtl/          SystemVerilog
tb/           cocotb testbenches + Python golden model
constraints/  .sdc and pin assignments
client/       Python capture client + VCD export
docs/         photos, captures
```
