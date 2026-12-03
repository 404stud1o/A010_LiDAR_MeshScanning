# A010 LiDAR Mesh Scanner

A browser app that turns a Sipeed MaixSense A010 ToF depth camera into a handheld 3D scanner, by Henry Li.

The A010 plugs straight into an Android phone (USB-C OTG) or a computer, and the app tracks the sensor as you move it around an object, fuses the depth frames into a 3D model and shows the mesh building up live. Once the scan is finished, the model can be exported for Bambu Studio, Autodesk Fusion, AutoCAD and Dalux. Everything runs locally in the browser, so no scan data is uploaded anywhere.

## Hosting it on GitHub Pages

The app is just static files, so GitHub Pages can host it as it is. This is also needed for the USB connection, because browsers only allow WebUSB and Web Serial on pages served over https:// (or localhost).

1. Create a new repository and upload everything in this folder to the root of the `main` branch (keep the `vendor` folder and the `.nojekyll` file).
2. Go to Settings >> Pages, set 'Source' to 'Deploy from a branch', then choose `main` and `/ (root)` and press Save.
3. After a minute or so, the app will be live at `https://<your-username>.github.io/<repository-name>/`. If the site still isn't there after a few minutes, check the 'Actions' tab for a 'pages build and deployment' run. Pages only builds when something is pushed, so if the files went up before Pages was switched on, push any small change (or re-save the Pages settings) to start the first build.

All paths in the app are relative, so it works from a project sub-folder like the one above as well as from a custom domain. three.js is stored in `vendor/three` rather than loaded from a CDN, so the app has no outside dependencies. The `.nojekyll` file simply tells GitHub Pages to serve the files as they are.

Opening `index.html` directly from your file system will not work, as browsers block ES modules and USB access on `file://` pages. To try it locally, run a small web server in this folder (e.g. `python -m http.server 8000`) and open `http://localhost:8000`.

## Installing it on a phone

Once hosted, open the page in Chrome on Android and choose ⋮ >> Add to Home screen (or Install app). It then opens full screen like a normal app, and a service worker keeps a copy of the app so it still loads without signal, which is handy when scanning on site. New versions are picked up automatically the next time the app is opened with a connection.

## Connecting the A010

- **Android (Chrome):** plug the A010 into the phone with a USB-C OTG cable or adapter, press 'Connect over USB' and pick the device. The A010 shows up as an FTDI-style USB device (0403:6010) [1], and Android doesn't give browsers a serial port for it, so the app includes its own small FTDI driver over WebUSB.
- **Windows, macOS or Linux (Chrome or Edge):** press 'Connect over Serial' and pick the A010's port. On a computer the operating system's driver owns the device, so 'Connect over USB' won't work there.
- **No sensor to hand?** Press 'Start Simulator'. It renders a virtual mug, ball and box on a table with similar noise to the real sensor, so you can try the whole process, including exports.

When connecting, the app sends the start-up AT commands (AT+DISP, AT+BINN, AT+UNIT and AT+FPS) [2]. It also sends a keep-alive ping every second, because the A010's USB stream has been reported to stall without one [1].

## Scanning

1. Set 'Ignore Further Than' just past the object, so that the background is ignored.
2. Point the sensor at the object and press 'Start Scan'. The scan box is centred on whatever is in view at that moment.
3. Move slowly around the object, about a hand's width per second, keeping it in view. The bar at the bottom of the view shows how well each frame matches the model so far.
4. If it says 'TRACKING LOST', go back to where it was last working and it will pick up again.
5. Press 'Finish' to build the final mesh, then adjust 'Smoothing Passes' or 'Fill Holes' and press 'Rebuild Mesh with These Settings' if needed. Set 'Fill Holes' to 'All (Watertight)' if the model needs to be watertight for printing or for converting to a solid.

The default depth step is 2mm (AT+UNIT=2), which gives finer depth than the sensor's automatic mode but limits the range to about 0.5 m [2]. For bigger things, choose a larger 'Depth Step' in 'Sensor Settings'.

## Exporting

Meshes are saved in millimetres with Z up, and point clouds are saved in metres.

| Software | Formats |
| --- | --- |
| Bambu Studio | 3MF, STL, OBJ, AMF, STEP |
| Autodesk Fusion | STL, OBJ, 3MF (Insert >> Insert Mesh), STEP and FBX (Data Panel >> Upload) |
| AutoCAD | DXF (polyface mesh or 3D faces), STEP and FBX (IMPORT), 3DS |
| AutoCAD point clouds | E57, LAS, PTS, XYZ – convert in ReCap first, then POINTCLOUDATTACH |
| Dalux | IFC 2x3 for the 3D model, DXF, plus E57, LAS, PLY, PTS and XYZ point clouds |
| Other | ASCII STL, PLY mesh, glTF binary (GLB) |

STEP and IFC files describe every triangle as a separate face, so they get very large very quickly. This is why they are simplified to 10,000 triangles by default (adjustable). The simplifier keeps the mesh manifold, so a watertight scan exported as STEP opens as a proper solid.

On Android, ticking 'Use the Share Sheet Instead of Downloading' sends the file straight to Drive, email, etc. instead of saving it to Downloads.

## Calibration

Sipeed don't publish lens values for the A010, so the defaults are worked out from its 70° × 60° field of view [3]. If measurements come out slightly off, point the sensor squarely at a wall at a known distance and adjust 'Depth Scale' in the 'Calibration' section until it matches.

## Limitations

- The A010 is only 100 × 100 pixels with 8-bit depth values, so scans are fairly coarse. They are fine for objects around the size of a mug or larger, but not for small detailed parts.
- There is no loop closure, so a full 360° scan can drift by a few percent and leave a slight seam where it meets the start.
- Plain or very shiny objects give the tracking less to grip onto. Scanning them on a textured surface, or with other objects nearby, helps.

## Files

- `index.html` – the whole app (interface, A010 driver, tracking and fusion, mesh tools and exporters).
- `sw.js`, `manifest.webmanifest`, `logo_v2_1x1_circled.png` (favicon), `apple-touch-icon.png`, `icon*.png` – offline support, home-screen install and the site icon.
- `vendor/three/` – three.js r170 (MIT licence, see `vendor/three/LICENSE`) for the 3D view.

## References

[1] hulumulu801, "maixsense-a010," GitHub. Accessed: Dec. 3, 2026. [Online]. Available: https://github.com/hulumulu801/maixsense-a010

[2] Sipeed, "MaixSense-A010 development," *Sipeed Wiki*. Accessed: Dec. 3, 2026. [Online]. Available: https://wiki.sipeed.com/hardware/en/maixsense/maixsense-a010/at_command_en.html

[3] Sipeed, "MaixSense series," *Sipeed Wiki*. Accessed: Dec. 3, 2026. [Online]. Available: https://wiki.sipeed.com/hardware/en/maixsense/index.html
