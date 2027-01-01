# Browser Mouse Hardware Bench

Zero-dependency, single-file vanilla JavaScript diagnostic bench for testing mouse hardware behavior right inside any modern browser:

- **Live Demo (GitHub Pages):** https://yhlzluo.github.io/browser-mouse-hardware-bench/
- **Full 69+ Tool Production Workbench:** https://cpstest.top/

## What It Measures

1. **Click Dwell Time (`pointerdown → pointerup`) & Event Pipeline Lag (`pointerdown → click`)**
   - Uses monotonic `performance.now()` timestamps across Left, Middle, and Right buttons.
   - Flags unnaturally short `<15 ms` micro-bounces that commonly indicate failing microswitches or over-aggressive `0 ms` debounce settings.
2. **Coalesced High-Speed Flick Trajectory (`PointerEvent.getCoalescedEvents()`)**
   - Reads batched sub-frame pointer samples to plot rapid horizontal flicks, peak cursor velocity (`px/s`), and highlights sudden vertical spinout spikes in red.
3. **Scroll Wheel Rotary Encoder Reversals (250 ms Window)**
   - Tracks dominant scroll direction and flags opposing `deltaY` pulses arriving within `250 ms` of the previous notch.

> **Honest Browser Boundary:** Web browsers receive OS-filtered CSS pixel coordinates and pointer events rather than raw USB HID packets, so this bench complements—rather than replaces—hardware oscilloscopes or desktop USB analyzers for 8000 Hz lab tests.

## Related Full Production Tools on cpstest.top

- [Mouse Click Latency & Switch Dwell Analyzer](https://cpstest.top/games/mouse-click-latency-test/) (with exportable 1200×630 PNG report)
- [Mouse Sensor Spinout & Flick Tracking Test](https://cpstest.top/games/mouse-sensor-spinout-test/)
- [Mouse Scroll Wheel Jumping Test (RMA PNG Card)](https://cpstest.top/games/mouse-wheel-scroll-direction-test/)
- [Auto Clicker & Debounce Interval Analyzer](https://cpstest.top/games/auto-clicker-test/)
- [Mouse Double Click Test](https://cpstest.top/games/double-click-test/)
- [30-Second CPS Endurance Test](https://cpstest.top/30-second-cps-test/)
- [Mouse Click Latency & Dwell Guide](https://cpstest.top/guides/mouse-click-latency-and-switch-dwell-guide/)

## Usage

Open `index.html` directly in Chrome, Edge, or Firefox—no build step, no bundler, no network calls.

## License

MIT
