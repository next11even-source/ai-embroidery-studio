# Milestone 1: Disneyland + Eiffel Tower

This test design combines the existing **Disneyland** script lettering with a simple Eiffel Tower line drawing behind it. The tower sews first in gold; the lettering sews over it in blue-green. The script uses an open-license typeface, not a trace of the official Disney wordmark.

## Does the app support uploads or text-to-design yet?

No. This repository currently contains the embroidery design files only; it does not have an app flow for image upload or text-to-image generation. This is a composed SVG/PES test asset for the requested “add a tower behind the lettering” idea. Upload and generation features can be built after the first sew-out.

## Files

- `disneyland.svg` — editable SVG paths and Ink/Stitch running-stitch settings.
- `disneyland.pes` — the PES file to load on the Brother Innov-is M340e.
- `disneyland-stitch-preview.png` — preview rendered from the PES needle-down path.

## Checked PES details

- Stitched bounds: **79.7 × 65.7 mm**
- Needle stitches: **1,095**
- Thread/color blocks: **2** — Light Brown/gold tower, then Peacock Blue/blue-green lettering
- Jumps: **18**; trims: **17**
- Hoop: fits the M340e's **100 × 100 mm** field. Centered, side margins are about 10.2 mm and top/bottom margins about 17.2 mm.
- Orientation: tower above the left-to-right word. Load at 100% and leave rotation at 0°.

I read the PES back with PyEmbroidery and checked its bounds, needle stitches, jumps, trims, and thread count. Ink/Stitch's macOS exporter could not run in the headless build session, so this PES was written and round-tripped with PyEmbroidery from the paths and stitch settings saved in the SVG. Re-exporting through Ink/Stitch may change the exact stitch path or count. The physical sew-out is still needed.

## Re-export with Ink/Stitch

Install Inkscape and Ink/Stitch using [Ink/Stitch's macOS instructions](https://inkstitch.org/docs/install-macos/). The Homebrew route is `brew install inkstitch`.

1. Open `disneyland.svg` in Inkscape.
2. Select the tower paths and confirm running stitch at 1.9 mm with no bean repeat. Select the word paths and confirm running stitch at 1.6 mm with bean repeat 1 (three passes).
3. Choose **File → Save a Copy…**.
4. Select **Ink/Stitch: Brother Embroidery Format (.pes)** and save as `disneyland.pes`.

See Ink/Stitch's [export workflow](https://inkstitch.org/docs/import-export/) and [running-stitch settings](https://inkstitch.org/docs/stitches/running-stitch/).

## Transfer to the machine

### USB drive

1. Copy `disneyland.pes` to the root of a USB flash drive supported by the machine.
2. Insert the drive into the M340e, open embroidery designs, choose the USB source, select `disneyland.pes`, and confirm **Set**.

### Artspira

1. AirDrop `disneyland.pes` from the Mac to an iPhone/iPad, or save it somewhere Artspira can open it.
2. In Artspira, choose **My Creations → + → Import External Files**, select the PES, open it, and tap **Transfer**.
3. Retrieve the transferred design on the M340e from its wireless/Artspira pattern source.

Brother lists PES as supported and the M340e's maximum design area as 100 × 100 mm in its [embroidery-data guidance](https://support.brother.com/g/b/faqend.aspx?c=eu_ot&faqid=faqh00100271_002&lang=en&prod=hf_inovm340edeuk). Artspira supports [external PES import](https://support.brother.com/g/s/hf/mobileapp_info/artspira/plan/func1/en.html) and Brother documents [M340e-family transfer](https://support.brother.com/g/b/faqend.aspx?c=gb&faqid=faqh00101625_000&lang=en&prod=hf_inovm340edeuk).

## First sew-out

Hoop scrap woven cotton with stabilizer. On the M340e preview, confirm the tower above **Disneyland** and a design around **80 × 66 mm**. Keep the size and rotation unchanged. Stitch the gold tower first, then switch to Peacock Blue for the lettering. Check legibility, tension, and puckering before using it on a finished item.
