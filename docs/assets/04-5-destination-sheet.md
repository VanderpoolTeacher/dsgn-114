# Two Destinations, With Their Actual Requirements

**DSGN 114 · Week 4 · asset `04-5`**

**Issued in the lab at step 8, before either export.** One print, one screen.

---

## Why this exists

**Export is an answer to a question.** Without a stated destination there is no question, and a student picks whatever the dialog opened on — which is producing a file, not exporting one.

**These are real requirements, not teaching approximations.** Every number below is what the named destination actually asks for. A student who meets them has met a professional requirement, and that is the point of the week.

---

## Destination 1 · Print — a commercial print shop

**A short-run job on card: the A3 notice, three copies, trimmed to size.**

| Setting | Value | Why the destination needs it |
|---|---|---|
| **Format** | **PDF/X-1a:2001** | A locked-down PDF: fonts embedded, no live transparency, no colour surprises. It is what a press RIP expects and the most commonly specified preset |
| **Colour** | **CMYK**, not RGB | The press has four inks. An RGB file gets converted by somebody who is not you, at a moment you cannot see |
| **Resolution** | **300 ppi** at final size | Below ~250 the halftone screen starts to show. **At final size** is the load-bearing half — a 300 ppi image scaled up 200% is a 150 ppi image |
| **Bleed** | **3 mm** on every edge | The guillotine is not perfect. Artwork that stops exactly at the trim leaves a white sliver when the cut drifts |
| **Marks** | **Crop marks on**, offset beyond the bleed | They tell the cutter where the trim actually is |
| **Fonts** | **Embedded** | A font the shop does not own gets substituted silently |

**The one that catches everybody:** artwork must **extend into** the bleed, not just have bleed switched on in the export dialog. **Setting the bleed does not create it.**

---

## Destination 2 · Screen — a square social post

**1080 × 1080 px, posted to the organisation's account.**

| Setting | Value | Why the destination needs it |
|---|---|---|
| **Dimensions** | **1080 × 1080 px** | The platform's upload width. Larger gets downsampled by their compressor; smaller gets upscaled and softens |
| **Format** | **PNG** for flat colour and type · **JPEG** for photographs | PNG keeps letterform edges crisp. JPEG at high quality is smaller for continuous-tone images and worse for type |
| **Colour** | **RGB**, **sRGB** profile | Screens are RGB. A CMYK export posts as a dull, shifted version of what was on the monitor |
| **Resolution** | **Irrelevant — the pixel count is the spec** | The ppi field in the export dialog does nothing here, and this is the single most persistent confusion in the week |
| **Compression** | **JPEG quality 80 or above** | Below that, ringing appears around type first |

**The one that catches everybody:** `72 ppi` is not a screen requirement. **A screen destination is specified in pixels**, and the ppi box is a leftover from print. A 1080 × 1080 image is the same image at 72 ppi and at 300 ppi.

---

## What goes in the deliverable

**Two exports, and this, written:**

> **Destination 1:** ____________________
> **Settings used:** ____________________
> **Why this destination needs them:** ____________________
>
> **Destination 2:** ____________________
> **Settings used:** ____________________
> **Why this destination needs them:** ____________________

**The sentence is part of the deliverable.** LO 3 asks students to *say what those requirements are* — an exported file on its own evidences none of that.

---

## For the instructor

**Confirm the print figures against whoever actually prints for you** before the week. The values above are the common commercial defaults and they are correct as stated, but a specific shop may ask for **0.125 in** rather than 3 mm bleed, or supply its own PDF preset. **If you have a real quote or a real spec sheet, use it and replace this section** — a real requirement from a named supplier beats a correct generic one.

**The two destinations must differ in more than format.** These do: one is measured in millimetres and inks, the other in pixels and profiles, and the resolution field means something in the first and nothing in the second. **That asymmetry is what makes the pair teach.**

**If a student's own commission has a real destination, use it instead.** Better than either of these, for the same reason.
