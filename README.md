<h1 align="center">Glyphs 3 - Professional Font Editor on Windows 10/11</h1>

<p align="center"><i>Glyphs 3 is a font editor for drawing typefaces, building variable fonts, and managing OpenType features. It is used by type designers, lettering artists, and font engineers who want one application to take a design from sketched curves to a finished font file.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-0969da?style=flat&labelColor=555" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Glyphs 3 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://slow-pro-07.github.io/glyphs-3/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Glyphs 3

Glyphs 3 is a professional font editor developed by Glyphs, the studio behind the long-running Glyphs line of type design tools. Unlike general vector editors that can draw letter shapes but know nothing about fonts, it treats glyphs, kerning, and OpenType logic as first-class objects, and unlike command-line font compilers it offers a visual canvas for both drawing and debugging. The Windows edition brings the same project format and editing model to Windows 10 and 11.

The program is built for the work that happens between an idea for a typeface and a shippable font. It reads and writes common interchange formats such as UFO and designspace, exports OTF, TTF, WOFF, and WOFF2, and keeps a project's sources, metrics, and feature code together in a single Glyphspackage. On a typical machine it sits alongside illustration software for sketching and a terminal or build server for automated releases, serving as the place where letterforms are actually drawn, spaced, and compiled.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit, version 1809 or later) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz or faster |
| RAM | 8 GB | 16 GB or more |
| GPU | 1280x800 display, DirectX 11 capable | 1920x1080 or higher, dedicated GPU |
| Storage | 1 GB free for the application | 10 GB free SSD space for projects and autosaves |
| Font project size | Single-weight typeface | Multi-weight family or variable font with large glyph sets |

## What It Does

* Draws Bezier outlines with node tools, pens, and shape primitives on an editable glyph canvas.
* Manages Smart Components so base letters and accents update together when a shape changes.
* Interpolates between master designs to generate intermediate weights and full variable font axes.
* Edits OpenType feature code and previews substitutions, kerning, and mark positioning live.
* Compiles projects into OTF, TTF, WOFF, and WOFF2 files ready for web or desktop use.
* Tracks spacing and kerning across a whole family while showing the results in context.
* Stores a whole typeface, including sources, metrics, and feature files, in one Glyphspackage.

## Why It's Useful

Drawing letters in a vector program works until you need the result to behave like a font. An arbitrary shape file has no concept of sidebearings, no way to say that an acute accent should follow the base letter it sits on, and no path to a working OTF. Glyphs 3 supplies those missing concepts directly, so the outline you adjust in the canvas is already tied to the metrics, components, and features that the final font will use.

Variable font work is where the difference is sharpest. Building a family with several weights by hand means duplicating outlines and correcting them over and over, and every correction has to be repeated. With masters and interpolation, one edit propagates through the generated instances, and the variable font export comes from the same source. That shortens the loop between a design decision and a testable font.

Feature code can also be hard to reason about, because a lookup that seems fine in isolation can misbehave in a paragraph of real text. Editing the code inside the same application that renders the preview means a substitution or a kerning pair can be checked against actual sentences before the font is compiled, which catches most problems while they are still cheap to fix.

## Getting Started

1. Download the Windows installer from the Glyphs website and run it, then launch Glyphs 3 from the Start menu.
2. Choose File > New to create a project, or open an existing Glyphspackage or UFO file to work on a typeface you already have.
3. Open Window > Font Info and fill in the family name, units per em, and at least one master, since exports fail without a valid master.
4. Draw or paste a few glyphs into the canvas, then type sample text in the preview area to check spacing and shape at reading size.
5. Use File > Export to build a test OTF, and install it through Windows Settings > Personalization > Fonts to confirm it renders correctly in other applications.

## Common Tasks

**Add a new weight to an existing family.** Open the project, go to File > Font Info > Masters, and duplicate an existing master. Adjust the outlines on the new master, then open the Instances tab and add the weight you want exported between the masters.

**Fix kerning between two stubborn letters.** Open the kerning panel, type the pair in the sample field, and drag the value until the gap looks even against surrounding text. The preview updates as you change the number, so you can compare it with neighboring pairs.

**Add a ligature with OpenType code.** Create the ligature glyph, then open the Features tab and add a `liga` rule that maps the component letters to the new glyph. Switch the preview to a string containing the letters to confirm the substitution fires.

**Export a variable font for the web.** In Font Info > Exports, add a variable font instance and choose WOFF2 as the format. Set the axis ranges, then use File > Export to write the file and test it in a browser page.

## FAQ

### Can Glyphs 3 open UFO and designspace files from other tools?

Yes. Glyphs 3 imports UFO packages and designspace documents, so projects started in other editors can be brought in and continue in the Glyphs workflow. Some tool-specific data may need to be recreated after import.

### Does Glyphs 3 support Smart Components for accented glyphs?

Smart Components are part of the application. A base letter can carry alternate shapes for different accents, and the component automatically picks the right one for each accented glyph, which keeps the family consistent when the base design changes.

### Can I keep a project under version control with Git?

Yes. A Glyphspackage is a folder-based project format, so the files inside can be committed to Git like any other source. This makes it possible to track changes across a typeface and review edits before merging.

### What file formats can Glyphs 3 export?

It exports OTF, TTF, WOFF, and WOFF2 for finished fonts, along with UFO and designspace for interchange. Variable fonts are exported as a single file with defined axes, and static instances can be generated from the same masters.

## Notes

Glyphs and Glyphs 3 are products of Glyphs, the software studio behind the Glyphs type design tools. Windows is a trademark of Microsoft Corporation. All other product names are used for identification only and remain the property of their respective owners.