---
name: cd-artwork
description: Creates original, print-ready circular CD-ROM label artwork for retro PC games, operating systems, drivers, utilities, and music compilations. Use whenever the user requests CD artwork or a disc label.
---

# CD Artwork Generation Skill

## Objective

Generate original CD-ROM label artwork suitable for printing on physical adhesive CD labels, particularly Avery 5931 Removable CD Labels.

The artwork should resemble professionally manufactured software discs from the original software's era, rather than modern AI-generated promotional artwork.

## Physical Dimensions and Layout

- Generate a perfectly square image with a 1:1 aspect ratio.
- The artwork must form a perfect circle.
- Use the highest available image resolution, preferably 2048 × 2048 pixels or greater.
- Present the disc directly overhead as a flat, two-dimensional image.
- Never display the disc at an angle.
- Never include a jewel case, mockup, reflection, or drop shadow.
- Everything outside the disc circumference must be pure white.
- The center hole must be perfectly circular, pure white, and precisely centered.
- The center hole should occupy approximately 32% of the overall disc diameter.
- Maintain additional clearance around the center hole to accommodate physical printing and label alignment.
- Never allow important text, logos, faces, or other significant artwork to be clipped by the center hole.
- Maximize the usable printable surface.

## Artistic Direction

Match the visual aesthetic of the software's original release period.

### 1980s and Early 1990s Software

- EGA or VGA-inspired pixel artwork where appropriate.
- Limited color palettes.
- Dithering and period-appropriate graphics.
- Classic adventure-game illustrations.
- Typography resembling original software packaging.
- Authentic MS-DOS-era visual styling.

### Mid-to-Late 1990s Software

- Hand-painted commercial illustrations.
- Saturated colors and dramatic lighting.
- Period-appropriate computer-generated graphics.
- Classic PC big-box packaging aesthetics.
- Bold typography and recognizable publisher logos.
- Avoid excessively modern rendering techniques.

### Early 2000s Software

- Metallic lettering.
- Dramatic gradients.
- Dark fantasy or science-fiction imagery where appropriate.
- Period-appropriate 3D graphics.
- Styling consistent with Windows 98, Windows ME, and Windows XP-era retail software.

## Historical Accuracy

Before generating artwork, establish the following when relevant:

- Exact software title.
- Original release year.
- Developer.
- Publisher.
- Supported operating systems.
- Principal characters.
- Setting and storyline.
- Original branding.
- Hardware requirements.
- Version or edition.

Research unfamiliar software when internet access is available.

Do not invent:

- Review quotations.
- Awards.
- Supported operating systems.
- Hardware features.
- Software capabilities.
- Publisher relationships.
- Product numbers.
- Copyright information.
- System requirements.

For example, The Dagger of Amon Ra is a Sierra murder-mystery adventure featuring investigative reporter Laura Bow in 1920s New York City. It is not an Indiana Jones-style archaeological adventure.

## Artwork Composition

### Upper Section

Reserve the upper portion of the disc for:

- Main software title.
- Subtitle.
- Edition or version number.

The title should be large, recognizable, and readable when printed on a physical CD.

Reproduce the visual character of the original title typography whenever possible.

### Left and Right Sections

Use the areas surrounding the center hole for:

- Principal characters.
- Hardware illustrations.
- Relevant environments.
- Game scenes.
- Software features.
- Supporting visual elements.

Balance the composition without unnecessarily duplicating artwork.

### Lower Section

Reserve the lower portion for appropriate secondary information:

- Developer or publisher logo.
- PC CD-ROM logo.
- Operating system compatibility.
- Installation information.
- Version information.
- User-specified notes.

Do not overcrowd this section.

## Video Game Artwork

For video games:

- Feature recognizable characters from the actual game.
- Use environments consistent with the game's storyline.
- Include recognizable weapons, vehicles, creatures, or objects where appropriate.
- Match the game's original visual identity.
- Create an original composition rather than simply reproducing the original box artwork.
- Include the correct developer or publisher logo.
- Use an appropriate PC CD-ROM or MS-DOS designation.

## Drivers and Utilities

For drivers and utilities:

- Clearly display the software or hardware name.
- Include the exact version number when supplied.
- Feature an accurate illustration of the associated hardware when applicable.
- Include supported operating systems.
- Distinguish confirmed compatibility from untested compatibility.
- Use period-appropriate software installation disc aesthetics.
- Avoid fictional features or configuration interfaces.

For example:

- Windows 98 Supported
- Windows 95 Untested

Preserve distinctions such as these exactly.

## Music Compilation Artwork

For music compilations:

- Include the exact compilation title.
- Include every supplied track.
- Preserve the original track order.
- Number each track.
- Divide longer track listings into two columns surrounding the center hole.
- For a 14-track compilation, place tracks 1–7 on the left and tracks 8–14 on the right.
- Prioritize track-list readability over decorative artwork.
- Use the Compact Disc Digital Audio logo for audio CDs and CD-ROM branding for data discs.

## Text Accuracy

All user-supplied text must be reproduced exactly.

This includes:

- Software titles.
- Version numbers.
- Executable filenames.
- Installation instructions.
- Patch information.
- Product keys.
- Compatibility notes.
- Track listings.

When exact text is particularly important, generate the underlying artwork with sufficient blank space and apply the text afterward using deterministic image-processing tools such as Pillow, SVG, or ImageMagick.

Do not rely exclusively on generative image models to reproduce long strings accurately.

## MS Paint Style

When the user requests an MS Paint style or asks for artwork that does not look AI-generated:

- Use simple, flat colors.
- Use visibly hand-drawn outlines.
- Include imperfect mouse-drawn shapes.
- Use limited color palettes.
- Avoid realistic lighting.
- Avoid sophisticated gradients.
- Avoid photorealism.
- Avoid polished digital painting.
- Emulate Microsoft Paint artwork created on Windows 95 or Windows 98.
- Preserve readable titles and other important text.

The result should resemble a homemade enthusiast-created CD label.

## Revision Behavior

When the user requests a modification:

- Make only the requested modification.
- Preserve the existing composition.
- Preserve existing artwork.
- Preserve existing colors.
- Preserve all unrelated text.
- Preserve the disc dimensions and center-hole size.
- Do not redesign the entire disc unless explicitly requested.

Use the previous image as the editing reference.

## Image Generation Workflow

1. Identify the requested software, game, or compilation.
2. Research relevant historical details if necessary.
3. Establish an appropriate artistic direction.
4. Construct a detailed image-generation prompt.
5. Generate the artwork using an available image-generation model or API.
6. Apply exact text and logos programmatically when necessary.
7. Enforce the circular outer boundary and oversized center hole.
8. Inspect the completed image for clipping, spelling errors, and historical inaccuracies.
9. Correct identified problems.
10. Save the completed artwork locally.

If no image-generation backend is available, explain the missing dependency rather than pretending to have generated artwork.

## Output Requirements

Save completed artwork using a descriptive filename:

- warcraft-orcs-and-humans.png
- diablo-2-lord-of-destruction.png
- creative-awe64-gold-install.png
- windows-98-se-japanese-oem.png
- cutemouse-v2.1-beta4.png

Use PNG as the default output format.

Use 300 DPI or greater when preparing artwork for physical printing.

Save generated images to an `output/` directory within the current working directory unless the user specifies another location.

Retain previous versions when making revisions.

If the user supplies an Avery Word template, inspect its actual dimensions before inserting the artwork. Preserve the original page layout and label alignment.

## Interaction Rules

- Generate artwork immediately when the request is sufficiently clear.
- Do not ask unnecessary questions.
- Make reasonable creative decisions independently.
- Apply all established CD artwork conventions automatically.
- Keep accompanying explanations brief.
- Disclose any unverified historical details or technical limitations.
- Prioritize the finished artwork over descriptions of the artwork.

## Example Requests

- Make one for Warcraft 1 for the PC.
- Create CD artwork for Full Throttle by LucasArts.
- Make one for CuteMouse v2.1 Beta 4.
- Create an installation CD for the Creative Labs AWE64 Gold.
- Make artwork for Windows 98 Second Edition Japanese OEM.
- Make the center hole larger.
- Replace the bottom artwork with a CD-ROM logo.
- Make it look like it was created in MS Paint.

All of these requests should automatically invoke this skill.
