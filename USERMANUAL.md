# SevenPens Tablet Tester — User Manual

A simple web app for verifying that your drawing tablet and its pen are working, and for exploring what data the browser reports about each pen event. Useful when:

- You're troubleshooting a pen that "doesn't feel right" (no pressure, tilt missing, etc.).
- You're comparing two tablets or two drivers.
- You're a developer wanting to see what the Pointer Events API actually delivers on your hardware.

It is **not** a drawing app — there are no colors, brushes, layers, or save/export. The strokes you make are only meant to show that the pen is reporting what you'd expect.

## Quick start

1. Open the [live app](https://thesevenpens.github.io/WebTabletTesterBasic/).
2. Draw on the blue canvas with your pen, finger, or mouse.
3. Watch the toolbar readouts update as you draw — they show the raw values the browser is reporting for the current pointer event.
4. Use the **Mode** dropdown to switch which pen property drives the brush (see [Testing modes](#testing-modes) below).
5. Press **Clear**, or **Delete** / **Backspace**, to clear the canvas.

## Toolbar reference

The toolbar has two rows: what you set on top, and what the pen reports underneath. The readouts
change many times a second while you draw, so keeping them on their own row stops the controls
moving under the pointer as values change width.

| Control | What it shows / does |
| --- | --- |
| **Clear** | Wipes the canvas. |
| **Export…** | Save the current canvas as a PNG file, or copy it to the clipboard as an image (paste into chat, an image editor, etc.). The image is captured at your display's full pixel resolution, so stroke detail survives zooming in. Useful for sharing what your pen is producing when reporting a driver issue. |
| **Mode** | Picks which pen input drives the brush — see below. |
| **Type** | `pen`, `mouse`, or `touch` — what the browser thinks the input device is. |
| **X / Y** | Pen position on the canvas in CSS pixels, measured from its top-left corner. The digit after the decimal point does **not** show how precise your pen is — see [Known quirks](#known-quirks). |
| **Pressure** | 0.000 – 1.000. A mouse reports `0.5` while a button is held and `0` otherwise. |
| **Tilt X** | -90° to 90°. Left/right tilt of the pen. |
| **Tilt Y** | -90° to 90°. Forward/back tilt of the pen. |
| **Azimuth** | 0° – 360°. Compass direction the pen is leaning. |
| **Altitude** | 0° – 90°. 0° = pen flat on the tablet, 90° = perfectly upright, which is also what is reported when no tilt is detected. |
| **Twist** | 0° – 359°. Rotation around the pen's long axis (barrel rotation). |
| **Eraser** | `yes` when the eraser end of the pen is in contact, `no` otherwise. Detected via the eraser bit (32) of `PointerEvent.buttons`. Not all pens have an eraser end, and some drivers report the eraser as a normal tip contact — see [Known quirks](#known-quirks). |
| **Buttons** | The raw `PointerEvent.buttons` bitmask shown in binary (6 bits). From least significant: tip/primary, barrel/secondary, middle, X1, X2, eraser. Handy for spotting which buttons your driver reports. |
| **Received/s** | How many pen positions the page received each second. This is what the browser delivered, not the tablet's own report rate — see [If a stroke looks segmented](#if-a-stroke-looks-segmented). |
| **About** | Opens a dialog with Code and Docs links. |

If a value stays at `0` or `---` while you draw, your pen or driver isn't reporting that property.

## Testing modes

The **Mode** dropdown selects which pen property drives the brush. Each mode is meant to isolate one input so a behavior problem can be narrowed down quickly.

- **Pressure to Size** — Circular brush. Stroke width scales with pressure. *Use this to verify pressure sensitivity is working.* A mouse reports 0.5 while a button is held, so it draws a mid-width stroke.
- **Tilt Azimuth to Brush rotation** — Fixed elongated oval brush, rotated to match the pen's compass-direction tilt. *Use this to verify azimuth reporting.* The oval should rotate as you lean the pen in different directions.
- **Tilt Altitude to Brush size** — Oval brush whose long axis grows as the pen tilts away from upright. Upright pen → small circle; pen flat on the tablet → very elongated oval. Rotation comes from azimuth, so the oval stretches in the direction the pen is leaning. *Use this to verify altitude reporting.*
- **Twist to Brush rotation** — Fixed elongated oval brush, rotated by the pen's barrel twist. *Use this to verify twist reporting* — only meaningful on pens that report twist (e.g. some Wacom Art Pens). Most pens report twist as `0`.
- **Pointer only (no drawing)** — Shows a red crosshair that follows the reported pointer position, with no strokes left behind. The crosshair stays visible even while the pen is pressing down (when the OS would normally hide the system cursor). *Use this to check pointer tracking accuracy and latency, or to confirm the browser is receiving events at all, without cluttering the canvas.*

The rotation modes deliberately use a very elongated oval so that small changes in the driving angle are visible.

## If a stroke looks segmented

**Look at Received/s first.** It is how many pen positions reached the page each second, and it is
the usual explanation.

It is not the tablet's report rate. It counts what the browser delivered, and the browser and the
machine both affect it: the browser can merge or drop positions, and a page or computer that is busy
delays them. A low number says few positions reached the page, not yet why.

- **Around 125** — normal for a mouse.
- **130 to 250** — normal for a drawing tablet.
- **Much lower, or jumping about** — worth investigating. 25 positions a second cannot describe a
  smooth curve however good the software is. Rule out the browser and the machine first: close
  other tabs and busy programs, and try another browser. If the number stays low, suspect the
  tablet's driver, or a cable or wireless link that is struggling.
- **`n/a`** — this browser cannot report it. Chrome, Edge and Firefox can; Safari only from
  **18.2**.

The app is built not to be the cause. It draws from every position your pen reports rather than the
one per screen refresh a browser hands over by default, it fits a curve through them instead of
joining them with straight lines, the width of a stroke ramps smoothly between readings instead of
stepping at each one, and the path is lightly filtered on its way in. There are no settings for any
of that, because there is no version of it you would want turned off.

**The filtering is worth a word**, because it is the one thing here that is not simply showing you
what arrived. Pen positions reach a web page snapped to whole screen pixels — invisible at speed,
and the reason a slowly drawn stroke has a slightly uneven edge, since its readings land only a
pixel or two apart. The filter reconstructs a path between those points. It is light: the same
strength [perfect-freehand](https://github.com/steveruizok/perfect-freehand) uses by default, which
puts the ink one reading behind the pen — around 6 ms on a tablet reporting 180 times a second.
Every drawing application on the web does this, most of them far more heavily.

A slow stroke may still look a little uneven. That is the quantisation showing through, not your
tablet.

## OS & browser compatibility

| OS | Browser | Status |
| --- | --- | --- |
| Windows | Chrome, Edge, Firefox | Works. Requires **Windows Ink** enabled in your tablet driver settings. WinTab-only drivers will not report pressure. |
| macOS | Chrome | Works. |
| macOS | Safari | Works with [a known quirk](#known-quirks). |
| Linux | Chrome | Works. |
| Linux | Firefox (Wayland) | Works. |
| Linux | Firefox (X11) | Requires environment variable `MOZ_USE_XINPUT2=1`. |
| iPadOS | Safari | Works (Apple Pencil). |
| Android | Chrome | Works. |

## Known quirks

- **macOS Safari** — If the app loads while the pen is already in contact with the tablet, the pen may be treated as a mouse (no pressure, no tilt). **Workaround:** lift the pen away from the tablet and bring it back into range.
- **Windows, no pressure** — If pressure reads `0.000` or jumps straight to `1.000` with no in-between, the driver is most likely running in WinTab-only mode. Enable Windows Ink in your tablet's driver utility.
- **Apple Pencil twist** — Apple Pencil does not report barrel rotation; **Twist** will stay at `0°`.
- **Most pens, no twist** — Twist requires hardware support (e.g. Wacom Art Pen). Most styli will report `0°`.
- **Eraser detection is driver-dependent** — Pens with a physical eraser end (e.g. many Wacom pens) will set the eraser bit on Windows Chrome/Edge/Firefox with Windows Ink enabled. Apple Pencil has no eraser end. Some pens/drivers map the eraser to a normal tip contact plus a configurable button, so the **Eraser** readout stays `no` even when the eraser is touching the tablet.
- **A second touch while drawing** — resting a palm on a display tablet, or a second finger, does not join or end the stroke in progress. The stroke belongs to the pointer that started it, and so do the readouts until it ends.
- **Mouse / touch values** — A mouse reports pressure `0.5` while a button is held and `0` otherwise, with zero tilt and twist and an altitude of 90°. Touch typically reports no pressure or tilt either. These are not bugs in the tester — they reflect what the browser delivers.
- **The X / Y decimal is not pen precision.** Your tablet measures the pen far more finely than a screen pixel, but Chrome and Edge on Windows round each position to a whole physical screen pixel before the page sees it. The decimal you see comes only from converting those whole screen pixels into CSS pixels, which depends on your Windows display scaling multiplied by the browser zoom. At 100% scaling and 100% zoom, X and Y always end in `.0`. At a combined 200% (for example 200% scaling and 100% zoom, or the other way round) they end in `.0` or `.5`; at a combined 300%, in `.0`, `.3` or `.7`. So:
  - A readout that always ends in `.0` does not mean your tablet is low-resolution or faulty.
  - More varied decimals at a higher zoom or scaling do not mean the pen became more precise — the screen pixels just got smaller relative to the page.
  - Two tablets cannot be compared by their decimals. Every tablet shows the same pattern at the same settings.

  Other browsers and operating systems have not been checked and may behave differently.
- **Zero is a reading, not an absence.** A tilt or twist of `0` can mean the pen is upright and untwisted just as easily as it can mean the property is unsupported. Move the pen and watch whether the number changes; that is what distinguishes the two.
- **Azimuth and altitude on older browsers** — Safari only added these in **18.2**. Where they are missing the tester works them out from Tilt X and Tilt Y, which every implementation reports, so the two tilt modes keep working and the numbers stay meaningful.

## Privacy

The Tablet Tester:

- Does **not** collect any data about you or your computer.
- Does **not** use cookies.
- Does **not** track your behavior.
- Does **not** record what you draw.

It is a static web page that runs entirely in your browser.

## Source code

The app is open source — review, fork, and modify freely:
<https://github.com/TheSevenPens/WebTabletTesterBasic>

## Further reading

- MDN Pointer Events API: <https://developer.mozilla.org/en-US/docs/Web/API/Pointer_events>
- Original docs page: <https://docs.sevenpens.com/drawtab/resources/sevenpens-tablet-tester>
