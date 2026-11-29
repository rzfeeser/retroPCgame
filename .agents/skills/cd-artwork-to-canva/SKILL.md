---
name: cd-artwork-to-canva
description: Place user-selected finished CD label images into the user's fixed two-label Canva print template, creating named sheets for proofing and self-printing. Use for uploading or arranging CD artwork in Canva; does not generate or redesign artwork.
---

# CD Artwork to Canva

Create saved Canva print sheets from the images the user specifies. Use two images per sheet, in supplied order: first above, second below. Use the latest accepted revisions, including corrected text. Preserve the source artwork and template's physical alignment. Leave printing to the user.

## Fixed defaults

- Brand Template: **template - cd_label**.
- Known template ID: `EAHTWqWtv4Q`.
- Template link: https://www.canva.com/brand/brand-templates/EAHTWqWtv4Q
- Page: US Letter portrait, 8.5 x 11 inches (816 x 1056 Canva units).
- Capacity: two circular labels per page.
- Print oversize: extend the colored disc artwork 1% of the template label diameter beyond each outer edge (102% diameter overall), centered on the original label position. Prefer slight trimming of peripheral artwork over a white rim.
- Saved design title: `cd_label-name_describing_content-YYYY_MO_DD`.
- Use the user's current local date; four-digit year, two-digit month/day. Derive a concise lowercase content description with underscores, including the disc identifiers on that sheet. Example: `cd_label-final_fantasy_7_install_disc_and_disk_1-2026_11_29`.
- Create `ceil(image_count / 2)` separate one-page designs. For an odd count, leave the second position blank; do not duplicate an image.
- Preserve the Brand Template and earlier finished sheets. Avoid title collisions by adding `_v2` to the content description, before the date.

## Resolve inputs

Identify the exact requested image paths, attachments, or Canva assets from the user and current conversation. Resolve obvious references such as "the four finished images" from accepted outputs. Ask only when selection or order is genuinely ambiguous or a source is inaccessible. Do not upload obsolete revisions or unrelated workspace images.

Inspect sources for identity, orientation, text, square dimensions, circular boundary, and center-hole clearance. Flag material source problems rather than silently editing them. Do not generate, redraw, remove backgrounds from, or otherwise change the supplied artwork.

## Efficient workflow

1. Discover available Canva tools. Prefer the connector for template creation/copying, uploads, metadata, and verification. Use the known template ID directly; search the exact name only if the ID is unavailable or rejected. Do not search generic templates or use AI design generation.
2. Inspect one fresh template copy and its actual label geometry. Check autofill fields once if supported. This template previously had **no autofill fields**: both label guides were paths inside one full-page shape, not image frames. Do not treat the guide paths as frames.
3. If the current template has two image autofill fields, upload each unique image once and populate a new design per pair using the confirmed field names. Set its requested title during creation where supported.
4. Otherwise use precise element editing only when its supported schema is available. Do not invent operation names or repeatedly probe an opaque API. If it cannot insert and proportionally scale images reliably, use the visual editor following the available computer-use instructions and the UI procedure below.
5. Upload each unique source once through the working route. Canva's `upload_asset_from_url` supports local files through `asset_file` when available. Verify that connector-uploaded assets appear in the editor's current account/workspace before depending on them. If absent, upload through the editor and verify every filename completed; do not repeatedly reupload blindly.
6. Build and verify the first aligned sheet. For additional pairs, copy this newly aligned design and use **Replace** on its existing images. This reuses the exact positions, size, and fit rather than rebuilding each sheet. Replace both old images; remove the copied lower artwork if the final pair has only one image.
7. Name each design using the fixed convention. Verify saved titles and content. Follow explicit tool preview/approval requirements; otherwise the user's request to save authorizes saving without a redundant approval gate.

Batch independent uploads/reads where supported. Keep dependent layout changes sequential. Use fresh UI state and current element IDs, never past screenshot coordinates, transaction IDs, upload URLs, or output design IDs.

## Print geometry

The live template is authoritative. These observed values are checkpoints; do not override a changed template:

| Property | Canva units | Inches |
| --- | ---: | ---: |
| Label square width and height | 433.333 | 4.51389 |
| Left edge, both labels | 189.613 | 1.97514 |
| Upper label top | 46.947 | 0.48903 |
| Lower label top | 573.613 | 5.97514 |

Use the template geometry above as the nominal cut boundary. Enlarge each image proportionally to 102% of the nominal label diameter and keep its center fixed: subtract half the added width from X and half the added height from Y. For a source whose colored circle fills its square, the observed template yields a 442.000-unit (4.60417-inch) square, X 185.280 units (1.93000 inches), upper Y 42.614 units (0.44390 inches), and lower Y 569.280 units (5.93000 inches). Use live template values when they differ.

Measure the colored outer circle rather than relying only on the source square: if a source has a white margin, increase the square proportionally so the colored circle itself reaches 102% of the nominal label diameter. For square source size S and colored-circle diameter C in source pixels, set image width and height to nominal diameter * 1.02 * S / C, then center the artwork circle on the template circle. Do not count the white margin as printed coverage.

Keep equal width and height, zero rotation, and the original label centers. Fit the complete source into this enlarged square; intentional physical trimming of a small amount of outer artwork is acceptable. Avoid unintended Canva cropping, distortion, or loss of titles, disc identifiers, and important logos at the actual cut boundary. Preserve the white center hole and check its clearance against the template; whole-image enlargement also enlarges that hole, so flag any exposed inner white rim rather than silently accepting it. Do not resize the page, add printable text, or change Canva's page-level bleed settings. This oversize is image placement, not a page-size change.

## Visual editor procedure

Close any automatically opened Canva print-shop panel; do not advance its purchase flow. Open the template copy, set its title, and select the first intended image from Uploads. If using Upload files, verify every selected filename finished: a prior four-file upload showed only three, requiring a separate upload for the missing fourth file.

Insert independent image elements above the guide shape. Open Position / Arrange / Advanced and enter the calculated oversized image dimensions and center-adjusted X/Y in the units displayed. The observed UI used inches while connector dimensions used 96 units per inch.

**Changing Width and Height independently with Ratio unlocked previously cropped the image instead of scaling its contents.** Prefer aspect-ratio locking and proportional resizing. Verify the image itself, not only its square bounding box.

If cropped, open Crop and fit the whole original image inside the calculated oversized square. In the observed UI this was possible by dragging the image's outer corner handle to the corresponding crop-frame corner, keeping the opposite corner fixed, then Done. Identify handles from a current screenshot; do not confuse the crop-frame edge with the image handle. Recheck dimensions and position after adjustment. The full source circle must be visible in the enlarged image element, with colored artwork extending slightly beyond the template cut boundary and important bottom logos remaining inside it.

Repeat for the lower position. Preserve underlying template guides; do not overlay guide lines on the finished artwork. Deselect and inspect the full sheet. Wait for Canva's saved state.

For subsequent sheets, duplicate the verified first sheet with copy-design, rename it, select the upper image, choose **Replace**, and select the next uploaded source. Repeat below. Replacement preserved exact position, square size, and full-image fit in the observed workflow; verify it still does. For an odd final sheet, remove the copied lower image without disturbing the template guides.

Keep UI output compact: current relevant control names/IDs plus screenshots for visual fit. Re-read UI state after actions. Follow the computer-use runtime's completion reporting requirements once the final UI outcome is observed.

## Final verification and delivery

Check each sheet against its sources: correct pair/order and revisions, centered circles and holes, readable disc designations, colored coverage extending 1% of the nominal diameter past every outer cut edge, important text/logos inside the cut boundary, no exposed white outer rim, and no leftover prior-pair images. Accept slight physical trimming of peripheral artwork. Confirm consistent oversized dimensions and original label centers, original US Letter dimensions, requested names, and saved changes. If blocked by a tool or policy, honor the stop and clearly report remaining work; never label an unfinished sheet ready.

Return one clickable Canva link per completed sheet, using the saved title or a short content description. Say the sheets are saved for proofing. Do not purchase printing, submit print jobs, publish publicly, or change sharing permissions.
