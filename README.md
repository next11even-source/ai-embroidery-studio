# Milestone 1: Disneyland script lettering

A small one-colour souvenir word design for a bag, sweatshirt, or patch. It reads **Disneyland** in an original flowing script. The lettering uses an open-license script face adapted from Pinyon Script; it is not a trace of the official Disney wordmark.

The Script face is from [Templatemaker's single-stroke text generator](https://www.templatemaker.nl/singlelinetext/), which credits Shriinivas and identifies the source typeface as OFL-licensed Pinyon Script.

## Files

- `disneyland.svg` — editable vector paths with Ink/Stitch running-stitch settings.
- `disneyland.pes` — the file to load on the Brother Innov-is M340e.
- `disneyland-stitch-preview.png` — preview rendered from the PES needle-down path.

## Checked PES details

- Stitched bounds: **79.7 × 20.7 mm**
- Needle stitches: **837** (bean-style, three-pass running lettering)
- Threads/colors: **1**, Peacock Blue
- Jumps: **12**; trims: **11**
- Hoop: fits the M340e's **100 × 100 mm** field. Centered, side margins are about 10 mm.
- Orientation: reads left to right. Load at 100% and leave rotation at 0°.

I read the PES back with PyEmbroidery and checked its bounds, needle stitches, jumps, trims, and thread count. Ink/Stitch's desktop exporter could not start in the headless build session because its macOS extension needs a logged-in display; its installer also requested an interactive administrator password. So the checked PES was written and read back with PyEmbroidery from the vector paths and the 1.6 mm, three-pass running-stitch settings saved in the SVG. Exporting the SVG through Ink/Stitch may alter the stitch count or path. The physical sew-out is still required.

## Re-export with Ink/Stitch

Install Inkscape and Ink/Stitch using [Ink/Stitch's macOS instructions](https://inkstitch.org/docs/install-macos/). The Homebrew route is `brew install inkstitch`.

1. Open `disneyland.svg` in Inkscape.
2. Select the lettering and open **Extensions → Ink/Stitch → Params**. Confirm running stitch, 1.6 mm stitch length, and a bean stitch repeat of 1 (three passes).
3. Choose **File → Save a Copy…**.
4. Select **Ink/Stitch: Brother Embroidery Format (.pes)** and save as `disneyland.pes`.

See Ink/Stitch's [supported export workflow](https://inkstitch.org/docs/import-export/) and [running stitch / bean stitch settings](https://inkstitch.org/docs/stitches/running-stitch/).

## Transfer to the machine

### Artspira

1. AirDrop `disneyland.pes` from the Mac to an iPhone/iPad, or save it where Artspira can open it.
2. In Artspira, choose **My Creations → + → Import External Files**, then select the PES.
3. Open the imported design, tap **Transfer**, then retrieve it on the M340e from its wireless/Artspira pattern source.

Brother documents [PES import in Artspira](https://support.brother.com/g/s/hf/mobileapp_info/artspira/plan/func1/en.html) and [M340e-family Artspira transfer](https://support.brother.com/g/b/faqend.aspx?c=gb&faqid=faqh00101625_000&lang=en&prod=hf_inovm340edeuk).

### USB drive

1. Copy `disneyland.pes` to the root of a USB flash drive supported by the machine.
2. Insert the drive into the M340e, open embroidery designs, choose the USB source, select `disneyland.pes`, and confirm **Set**.

Brother lists PES as supported and the M340e's maximum design area as 100 × 100 mm in its [embroidery-data guidance](https://support.brother.com/g/b/faqend.aspx?c=eu_ot&faqid=faqh00100271_002&lang=en&prod=hf_inovm340edeuk). Some USB drives may not be compatible.

## First sew-out

Hoop scrap woven cotton with stabilizer. On the M340e preview, confirm **Disneyland**, about **80 × 21 mm**, reading left to right. Keep the size and rotation unchanged. Stitch it with one top-thread color and a matching bobbin, then check legibility, tension, and puckering before using it on a finished item.
