# Visual QA and closure record

## Achievement artwork refinement — 11 December 2026

Replaced the native achievement table with desktop (1600 × 990) and mobile (800 × 1720) SVG artwork using the existing archive palette, outlined fonts and geometric instrument motif. All nine achievements are retained at their existing stages. CYPHER and Digiweek remain distinct entries. The README's visible achievement-source link and explanatory note were removed at the owner's request. The section heading and navigation anchor remain unchanged; the image alternative contains every achievement.

The local desktop and 390px phone renders were visually inspected: the correct responsive image loads, lettering fits, and the phone document stays 390px wide. The design scan returned no findings. Project assets and the text-only Devfolio page are outside this change.

## Final project hierarchy — 11 December 2026

The selected work follows the owner's final order: Lava Labs, STEPLOCK, REGULENS, SatQuery AI, Warscythe, REFLEX, GhostTrace, AEGIS and SatQuery Flood Lab. Desktop/mobile serial numbers and native descriptions follow the same sequence. Devfolio uses this sequence with balanced text descriptions and no embedded images; the earlier image-based Devfolio checkpoint below is superseded.

Verified after publication: GitHub shows all nine cards in this order on desktop and at 390px. All images loaded, mobile sources were selected, and the mobile document width was 375px inside the 390px viewport. Devfolio's fresh editor retained 4,900 characters after trimming the final newline. Its public README shows all nine descriptions in order, keeps the achievements, and contains no project images. Each project occupies approximately 350 characters of visible text, including its heading and link labels. The LavaLabs repository README also loads the new terrain/RGB/query hero.

## Terrain screenshot replacement — 11 December 2026

Replaced the Lava Labs trend screenshot with a fresh 1280 × 720 Terrain & flood capture showing the 3D DSM, complete RGB observation and contextual query together. The local query completed with two tools, reporting 3.61 ha of water candidates, one building intersection and 87.4 m of road intersections. The LavaLabs optical-panel layout was restored using its existing visual treatment; at 390px the panel stacks and the document stays 390px wide. The profile's desktop and mobile plates retain proportional full-frame images.

## 11 December 2026 refresh

Published the nine-project archive and checked the live GitHub profile at 1280px and 390px. The new Lava Labs, AEGIS and STEPLOCK images loaded, with `picture` selecting the corresponding 800px mobile SVG sources at phone width. DOM checks reported no page-wide horizontal overflow at either width. The achievement table was then reduced to two columns for a narrower reading path. Existing native text and the nine complete original screenshot links remain accessible outside the artwork.

The local audit passed 39 README file references (37 unique), all 18 project SVG parses and embedded-image checks, screenshot decoding/dimensions and whitespace checks. [Hashes and scope](REFRESH_2026_12_11.json). No product, model or physical-validation tests were rerun.

The Devfolio README was saved through its existing editor. Its server rejected the first expanded version with HTTP 422 because the README exceeded 5,000 characters. The final version is 4,975 characters, preserves the nine achievements, and adds the separate Lava Labs/SatQuery descriptions, AEGIS, expanded supporting projects and three actual screenshots. The empty short bio also required a valid string; a 96-character professional bio was supplied. The successful save returned HTTP 200. A fresh editor visit retained the exact 4,975-character value; the public page subsequently displayed the new projects, ETHChiangmai acceptance and all three loaded images. A 390px DOM check found no page-wide overflow. Browser viewport emulation does not establish behavior in the native Devfolio mobile app.

Local browser captures are retained under ignored `.review/`. No email bodies, private identifiers or RSVP tokens were added to the public source.

**27 October 2026 — published and verified on the live GitHub profile.**

## Mobile correction after publication

The user's phone screenshots exposed a missed content check: SatQuery still used an overlay crop, and GhostTrace still used a schematic. Image-loading and overflow checks had passed, but did not prove the intended screenshots were present. Both mobile plates now show the complete actual UI, scaled proportionally, using the same approved public sources as desktop. All six projects now have full-size UI links.

The updated README passed GitHub's Markdown API (8 pictures / 8 mobile sources). Local Chromium renders passed at 1440, 1024 and 390 pixels in both themes: no broken images, overflow, missing anchors or page errors. The two corrected phone cards were visually inspected. Their embedded image bytes match uncropped proportional encodings of the full sources; image frames are 712 × 494 and 712 × 445 source pixels. All 29 other tracked asset files remain byte-for-byte unchanged, including all six desktop cards. The new original-image links returned anonymous HTTP 200 and matched their recorded SHA-256 hashes.

The local mobile page now measures 7222 pixels high, versus 6980 in the initial publication; desktop remains 4745. After publication, the actual anonymous GitHub profile passed at **1440, 1024, 390 and 350 pixels in both themes**: HTTP 200, eight picture blocks, six full-UI links, no broken images or horizontal overflow. The delivered SatQuery/GhostTrace SVG hashes match the reviewed local files in every case, with mobile/desktop sources selected correctly. Live phone-card screenshots at 390 dark and 350 light were visually inspected. Actual iPhone hardware and the native GitHub iOS app have not been tested. See [VERIFICATION.json](VERIFICATION.json) and [PUBLICATION.md](PUBLICATION.md).

The sections below retain the **initial publication checkpoint**, whose mobile composition assessment is superseded by this correction.

## What actually ran

1. GitHub's anonymous, stateless Markdown API rendered the final public-safe README successfully (HTTP 200). All **8 picture elements and 8 mobile source elements** survived its sanitizer. No repository was created or written. The renderer returned no scripts.
2. That exact HTML was opened locally in headless **Chrome 156.0.8078.48**, controlled with Playwright on **Node 24.18.0**. The harness used `github-markdown-css` and local heading IDs to emulate GitHub navigation. The README content hash was checked to reject stale HTML.
3. Full-page and top-of-page screenshots were captured at **1440, 1024 and 390 pixels**, each in **light and dark** mode. The viewport height was 1000 pixels, device scale 1.
4. Browser checks recorded image loading, selected picture sources, element bounds, document overflow, anchor targets and page errors. Every SVG's outlined-lettering bounds were checked against its viewBox.
5. Actual screenshots were visually inspected: cover typography, desktop/mobile project treatments, working principle, top sections, evidence and footer. The current revision restores alternating image/text desktop cards for all six projects while preserving the approved UI inputs and phone compositions. The six changed desktop plates, including the enlarged SatQuery image half, were inspected directly.

The local matrix below records **GitHub-rendered Markdown HTML inspected in a local browser**. After the user approved publication, the actual anonymous GitHub profile was additionally rendered and inspected at 1440, 1024 and 390 pixels in both color schemes. The [publication record](PUBLICATION.md) reports live container widths, image delivery, full-size routes and responsive selection.

## Final render matrix

| Viewport | Theme | Article width | Page height | Broken images | Document overflow | Missing navigation targets / page errors |
| --- | --- | ---: | ---: | ---: | --- | --- |
| 1440 × 1000 | Dark | 896 px | 4745 px | 0 / 14 | None | 0 / 0 |
| 1440 × 1000 | Light | 896 px | 4745 px | 0 / 14 | None | 0 / 0 |
| 1024 × 1000 | Dark | 896 px | 4745 px | 0 / 14 | None | 0 / 0 |
| 1024 × 1000 | Light | 896 px | 4745 px | 0 / 14 | None | 0 / 0 |
| 390 × 1000 | Dark | 366 px | 6980 px | 0 / 14 | None | 0 / 0 |
| 390 × 1000 | Light | 366 px | 6980 px | 0 / 14 | None | 0 / 0 |

The article includes its padding and border. Actual artwork is approximately 846 pixels wide on desktop and 332 pixels on mobile. Desktop/tablet share a conservative 896-pixel maximum article width. GitHub's exact profile sidebar was not reproduced.

## Visual findings and corrections

- **Typography bug caught and fixed:** the first SVG export used character strings against an integer-codepoint font map. Images loaded, but lettering became missing-glyph boxes. The exporter now uses codepoints and stops on missing glyphs. Corrected lettering was rendered and inspected. Image-load success alone was insufficient.
- **Restored alternating direction:** all six desktop cards now alternate right/left screenshots. Each inner card is exactly half text / half image: 784 pixels each inside a 1600-pixel source SVG. Image height follows its own aspect ratio, so no large fitting bands remain beside the screenshot. Geometry checks find less than 0.41 source-layout pixels of rounding slack, with no cropping. The colored rule stays on the text side.
- **Approved images preserved:** Warscythe, REGULENS, REFLEX and Flood Lab still use the same complete captured viewports. SVG scaling remains `meet`, not `slice`, and their desktop/mobile embedded bytes match their standalone **Open full UI** destinations. These are viewport captures, not a claim that every scrollable app panel is fully visible.
- **Mobile direction:** the name and project titles reflow above each screen. Small app labels are naturally reduced at phone width; selectable native copy and the four full-size links remain the reading and inspection routes. SatQuery's existing mobile output crop and GhostTrace's schematic are unchanged.
- **Scope and regression:** README copy, taglines and approved image files are unchanged. All 16 SVGs outside the six changed desktop project plates match their previous SHA-256 hashes, including every mobile plate, the hero, icons, method and rule. The desktop page falls from 6033 to 4745 pixels; mobile remains 6980 pixels.
- **Hierarchy:** the name, handle and founder/engineer line appear before the introduction. The first-screen routes expose repositories, hosted v1, the recorded demonstration and evidence. A 15-second visitor comprehension study was not performed; quick orientation is an editorial judgment from the rendered page.
- **Clipping/consistency:** all 22 SVGs parse, and all outlined text stays inside its viewBox. Titles, rules, frames, captions and full UI bounds were inspected. No clipped critical text or overlapping mobile identity was found.
- **Themes:** artwork backgrounds remain explicitly charcoal in both modes; native text follows GitHub light/dark typography. No attempt is made to impose unsupported page CSS.
- **Length:** the restored alternating desktop structure reduces page length while preserving complete screenshots and all requested content. The secondary archive remains compact. No project or content scope was added.

## Asset and content checks

- **22 SVGs**, four standalone complete-UI WebPs, one **1600 × 500 PNG** hero fallback, font notices and three text-only OFL notices. No font binaries, JavaScript, animation, remote SVG resources, CSS-dependent SVG text or foreignObject elements.
- Publication assets total **3,628,560 bytes**, including the four full-size click targets, notices and fallback. The four optimized UI inputs remain **672,102 bytes**. Original supplied PNGs are ignored and excluded from those publication totals. Outlined coordinates remain rounded to 0.01 source pixels.
- The two retained public specimens matched their pinned Git blob hashes. The four replacement originals and their optimized outputs have SHA-256 records; all four original hashes remain unchanged. Desktop/mobile embeds match their complete standalone WebP sources byte-for-byte.
- **25 distinct README external links** returned anonymous HTTP 200. Candidate destinations excluded from the README include the old Peekolitix Vercel URL (404), a Warscythe DNS failure and an untitled candidate page. The profile-repository API returned 404.
- Local Markdown/document/image links are checked separately at package close. The Evidence navigation anchor works in the local heading-ID emulation.
- REGULENS includes one explicitly authorized actual dashboard screenshot on fictional demo records, replacing the schematic. Its private documents, datasets, benchmark figures, submission files and inaccessible repository link remain excluded.
- Public measurements retain dates, denominators, method scope and limitations. No new product inference, training, software-suite run or deployment occurred in this task.

## Definition of Done

- [x] Isolated root README and exact-name local profile folder.
- [x] Original hero, responsive project plates, five authored discipline icons, method plate and rule.
- [x] Identity, introduction, six projects, disciplines, philosophy, secondary archive, evidence and contact/current work.
- [x] Actual repository inventory, supportable copy, public routes and attribution.
- [x] Design system, content provenance, visual QA, maintenance/publishing notes and file manifest.
- [x] Bio of 141 characters and six public pin recommendations.
- [x] Rendered checks at all requested widths/themes; actual visual inspection and correction.
- [x] No project-source edits or publication actions.
- [x] User approval received; public profile repository created and reviewed package pushed.
- [x] Actual GitHub profile inspected at all requested widths/themes, including live SVG delivery, responsive hero, full-size UI routes and sidebar/container behavior.

Publication gates are closed. The actual GitHub checks are recorded separately from the earlier local-render measurements.

## Local review artifacts

The ignored `.review/` folder contains six `profile-WIDTH-THEME.png` full-page screenshots, six `top-WIDTH-THEME.png` covers, evidence crops, individual plate screenshots, `render-checks.json`, `glyph-bounds.json`, `link-checks.json`, the GitHub-rendered HTML and its content-hash receipt. These are local review files and are not linked as public repository assets.

The final response links the desktop/mobile previews directly for review. [Publishing and maintenance](MAINTENANCE.md) explains the remaining live-host check.

Earlier checkpoints and QA reports are preserved locally in `.review/revisions/before-full-ui/` and `.review/revisions/before-side-by-side/`. The image receipt remains `tools/ui_sources.json`; local checks are `.review/ui-revision-checks.json` and `.review/side-by-side-checks.json`.

## Publication closure

The user approved publication on 27 October 2026. [Live profile and verification receipt](PUBLICATION.md). No source project or account bio/pin change accompanied publication.
