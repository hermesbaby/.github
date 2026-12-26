# HermesBaby visual identity

The orange Hermes Baby portable typewriter represents the HermesBaby organization and its ecosystem: the Software and Systems Engineers' Typewriter.

<img src="hermesbaby-logo.svg" width="300" alt="HermesBaby logo">

## Assets

| Asset | Purpose |
| --- | --- |
| [hermesbaby-logo.svg](hermesbaby-logo.svg) | Authoritative master artwork, with outlined lettering |
| [hermesbaby-logo.png](hermesbaby-logo.png) | 1024 × 1024 transparent PNG for GitHub organization avatars and raster-only applications |
| [hermesbaby-favicon.svg](hermesbaby-favicon.svg) | Simplified, scalable icon for small UI elements and websites |
| [hermesbaby-favicon-16.svg](hermesbaby-favicon-16.svg) | Pixel-aligned source for the 16 × 16 favicon |
| [hermesbaby-favicon.ico](hermesbaby-favicon.ico) | Multi-resolution favicon (16, 32, 48, 64, 128 and 256 pixels) |
| [hermesbaby-monochrome.svg](hermesbaby-monochrome.svg) | Single-ink artwork for monochrome printing, stamps and engraving |

The color master is derived from the organization's previous photographic avatar. All lettering is outlined and the artwork is vector-based. The keyboard is a stylized interpretation of the original typewriter, and the eight distinct characters of HERMESBABY are accentuated in orange.

## Brand palette

The following five colors are normative for the identities of HermesBaby and its official ecosystem projects. Use these exact sRGB hexadecimal values.

| Name | Hex | Role |
| --- | --- | --- |
| HermesBaby orange | `#CF6B3B` | Primary identity color |
| Ivory | `#F3EEE1` | Secondary surfaces |
| Charcoal | `#382C29` | Contours and structural elements |
| Metal | `#C6CCCA` | Optional neutral accent |
| Petrol | `#426B6E` | Optional complementary chromatic accent |

Use a transparent background. Project logos and simplified icons shall use only these five source colors; use opacity only for normal rendering and antialiasing. Do not introduce alternative or nearly identical orange tones. Differentiate projects through their own motifs and shapes, not through variations in the shared brand color. Do not require every identity to use all five colors: orange remains the primary identity color, and Petrol and Metal are optional supporting accents. Petrol is available to official ecosystem project identities and supporting visual materials, but is deliberately not included in the HermesBaby organization's existing master logo, avatar or favicon variants.

### Illustration palette

The detailed HermesBaby master illustration is a deliberate exception: it may retain additional local colors for shading, highlights and the depiction of mechanical details. Its dominant casing and accent letters use HermesBaby orange; ivory keycaps, charcoal structural elements and metal carriage tie it to the shared palette. Illustration-only colors are not additional brand colors and shall not be transferred to simplified icons or independent project identities.

Official monochrome variants are likewise exempt from the brand-palette requirement: they use a single ink color and transparent cutouts.

### Technical asset consistency

The SVG master is the source of the raster logo. Regenerate the PNG when the master changes. The ICO uses the dedicated pixel-aligned SVG for its 16-pixel frame and the simplified SVG for the 32-, 48-, 64-, 128- and 256-pixel frames. Raster antialiasing can naturally produce interpolated colors; the exact brand-palette constraint applies to the source artwork.

Use official variants instead of recoloring or redrawing the artwork. Retain the proportions, transparent background and legibility of the logo. Use the simplified icon at sizes where the master artwork's detail would be lost. Refer to the organization rather than implying endorsement or affiliation. Derivative project identities require prior written permission from the rights holder.

## License

All artwork in this directory is designated exclusively as the visual identity of the HermesBaby organization. It may be used to identify, reference, document or promote that organization, including within project documentation, but must not be used as the visual identity of a different organization, project, product or service without prior written permission.

The visual assets in this directory are governed by the [HermesBaby Brand Asset License](LICENSE.md), version `2026-12-26-2`, identifier `LicenseRef-HermesBaby-Brand-2026-12-26-2`. No source-code license applies to these assets merely because they are part of an open-source project.

The SVG files contain license metadata. The PNG includes textual license information; the ICO is accompanied by a license sidecar.

License revisions use chronological versioning (ChronVer), with the form `YYYY-MM-DD-i` and an incrementing revision number across dates. Each revision states its version and version-specific license identifier in its text. Preserve earlier license texts in Git history, and retain the applicable version in the asset's metadata or accompanying notice whenever the asset is distributed. Earlier grants remain governed by their applicable license text.

## Referencing the logo

Use the central asset rather than copying it into each repository:

```markdown
![HermesBaby](https://raw.githubusercontent.com/hermesbaby/.github/main/branding/hermesbaby-logo.svg)
```

For reproducible references, use a specific commit SHA instead of `main`.

## Origin

The vector illustrations were developed with AI assistance based on the orange typewriter depicted in the previous HermesBaby organization avatar, and iteratively refined according to the maintainer's design direction. This notice does not claim rights over the historical typewriter design or the original photograph.
