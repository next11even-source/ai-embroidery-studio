# Milestone 1: Orientation Arrow

This starter design is a single-color, right-pointing asymmetric leaf/pennant for a first sew-out on the Brother Innov-is M340e.

## Files

- `orientation-arrow.svg` — editable vector source with Ink/Stitch fill and underlay settings saved on the path.
- `orientation-arrow.pes` — PES file to load on the machine.
- `stitch-preview.png` — preview drawn from the PES stitch coordinates; jumps and trims are not drawn as thread.

## Verified PES details

- Stitched bounds: **49.9 × 29.9 mm** (about 50 × 30 mm)
- Needle stitches: **1,142**
- Thread/color blocks: **1**, Peacock Blue
- Jumps: **4**; trims: **3**
- Hoop: fits the M340e's **100 × 100 mm** field. Centered, the nominal side margins are about 25.1 mm and the top/bottom margins about 35.1 mm.
- Orientation: the pointed end faces **right** in the file and in the stitch preview. Load at 100% and leave the rotation at 0° for the orientation check.

The PES was read back with PyEmbroidery to check its bounds, stitch commands, and thread count. In this headless build session the Ink/Stitch desktop exporter could not start: its macOS wxPython executable requires an active logged-in display, and the Homebrew package installer required an interactive administrator password. The checked-in PES was therefore written and round-tripped with PyEmbroidery from the same polygon and stitch settings recorded in the SVG. Re-exporting from Inkscape may produce a different stitch count or path.

## Reproduce the Ink/Stitch export

Install Inkscape and Ink/Stitch using Ink/Stitch's [macOS installation instructions](https://inkstitch.org/docs/install-macos/). The Homebrew route is `brew install inkstitch`; open Inkscape once after installation and restart it if the extension menu does not appear.

1. Open `orientation-arrow.svg` in Inkscape.
2. Select the arrow and open **Extensions → Ink/Stitch → Params** to review the saved fill settings.
3. Choose **File → Save a Copy…**.
4. Select **Ink/Stitch: Brother Embroidery Format (.pes)**, name the output `orientation-arrow.pes`, and save.
5. Keep the SVG as the editable source. Re-run the PES round-trip check after replacing the checked-in PES.

Ink/Stitch's supported export route is documented under [Import and Export Files](https://inkstitch.org/docs/import-export/).

## Transfer and first sew-out

### Artspira

1. AirDrop `orientation-arrow.pes` from the Mac to the iPhone or iPad, or save it somewhere the Artspira app can open.
2. In Artspira, use **My Creations → + → Import External Files** and select the PES.
3. Open the imported design, tap **Transfer**, then retrieve the transferred design on the M340e through its wireless/Artspira pattern source.

Brother lists PES as an importable embroidery format and the Innov-is M340e as Artspira-compatible. See [Import External Files](https://support.brother.com/g/s/hf/mobileapp_info/artspira/plan/func1/en.html) and [Brother's Artspira transfer steps for the M340e family](https://support.brother.com/g/b/faqend.aspx?c=gb&faqid=faqh00101625_000&lang=en&prod=hf_inovm340edeuk).

### Mac and USB

1. Copy `orientation-arrow.pes` to the root of a USB flash drive supported by the machine. Use the drive's existing format; don't place the file inside a folder for this first test.
2. Insert the drive into the M340e, open the embroidery pattern source screen, choose the USB source, select `orientation-arrow.pes`, and confirm **Set**.

Brother documents PES support and the 100 × 100 mm maximum design area in its [embroidery-data precautions](https://support.brother.com/g/b/faqend.aspx?c=eu_ot&faqid=faqh00100271_002&lang=en&prod=hf_inovm340edeuk). Some USB drives may not be compatible with the machine.

### Test on scrap fabric

1. Hoop a scrap of stable woven cotton with suitable embroidery stabilizer.
2. On the machine preview, confirm a design around **50 × 30 mm** with its point facing **right**. Do not resize or rotate it for this check.
3. Use one top-thread color and a matching bobbin. Run the design on the scrap, then check that the point still faces right and inspect the fill, thread tension, and fabric puckering before using the design on a finished item.

The physical sew-out is still pending. Stop here after the scrap test so the stitch density and finish can be reviewed before starting larger designs.
