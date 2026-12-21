---
name: round2-website
description: Design, prototype, implement and test the Round 2 Oxford nightlife website. Use for its art direction, scroll effects, event updates, sponsor experiences, mobile QA or requests to reuse the Round 2 design process.
---

# Round 2 Website

Build a useful student club site that also shows sponsors and prospective employers what the organisers can do. A guest should find the next night, save the date and reach their photos in seconds. Let real posters, projects and audience participation demonstrate the founders’ work.

When applying this process to another brand, carry over the way we compare prototypes, judge motion and test screens. Develop that brand’s own typography, imagery, voice and product priorities.

## How to collaborate

1. **Start with the visitor’s question.** State what each section shows and what someone can do there. “Upcoming events” and “Photos from past nights” should be understandable without scrolling through an animation.
2. **Find the baseline.** Inspect the current page and relevant source files. For an exploratory change, preserve the favourite as a control. For a precise tweak, edit just that detail and check neighbouring layouts.
3. **Explore with real material.** For a new direction, make a few distinct working studies with short names, stable preview links and equivalent content. Change composition, image treatment or movement deliberately. Keep studies outside production. For visual research, use actual references and inspect available open-source components before proposing dependencies.
4. **Compare design, movement and purpose separately.** Ask which looks best at rest, which feels most satisfying to scroll, and whether the effect explains anything. Show wide and narrow versions. A still image cannot establish whether a scroll effect works.
5. **Keep the winning parts.** A design can win on composition and lose on movement. We combined the record shop’s artwork with sticky scrolling and the colour changes of another study. Keep a short record of the winning choices, their context and the reasons for rejecting alternatives.
6. **Integrate and verify.** Move the chosen treatment into the real page, remove experiment switches and check every intermediate state. Share the working preview and explain what to look for. Distinguish a local preview from a GitHub change and a public deployment.

## Creative direction

- Pair the direct hierarchy of The Warehouse Project with the personality of independent British cinema, photocopied flyers and 1990s rave graphics. Use the actual Round 2 mascot, matchbox, posters and guest photography. Preserve the full white details in the footer logo.
- Use strong sans-serif headlines, italic serif emphasis and small monospaced print details. Start from the existing ink, cream, cobalt, acid yellow and red palette. The footer red is `#ff2538`. Use rings, print texture and perforations where they support the composition.
- **No text may overlap or be covered.** Reserve space for headings, icons, captions and controls. Clip moving artwork to its own region. Check the first and last frame, mid-scroll, long labels and viewport changes.
- Choose photographs for the job. A strong subject, club lighting, movement and enough dark space for type matter more than technical sharpness. Compare the original with rave and soft blue treatments. Flash worked above the illustrated tickets. Xerox worked for some editorial images. Neither is a universal preset.
- Keep the voice specific, British and human. Use verifiable figures. Never turn a one-off reward into a loyalty programme, invent reviews or imply an unconfirmed partnership. Leave the private birthday backstory out of public copy. Keep founder names and meme references out of the What We Do introduction.

## Production map

Use the current Vite and vanilla JavaScript implementation. The older Three.js story and editorial experiments are historical references. The live matchbox still reuses their model. Check `vite.config.js` for current entry points.

| Visitor task | Files and design decisions |
| --- | --- |
| Find the next night | `index.html`, `src/main.js`, `src/home/hero.css`. Keep the mascot and title left, the two actions centred and the next date prominent. |
| Update events | `src/editorial/eventsData.js` contains the three upcoming slots, past nights and album link. Keep ISO dates chronological. The first drives the hero. Set theme, poster and verified ticket URL per night. Leave links null until confirmed. Update the term heading and venue copy when needed. |
| Save dates and find photos | `src/home/dates.js` builds individual and combined calendar files. Keep date-only entries while times are unknown. `src/home/events.*` contains perforated tickets and the mechanical aperture. Preserve direct navigation to `#photos` and the external album. |
| Explore the artwork | `src/home/archive.*` groups shared poster art by posterIndex. Only the centre poster exposes the drawing action. Side posters select, the centre opens the full image and the video loads on request. |
| Discover Only at Round 2 | `src/home/about.*` contains hand-designed SVG sleeves, sticky records and the closing section. Keep photos first, crowd-selected music second, the one-off ticket reward third and giveaways last. Keep the title clear of the stack. |
| Understand the business | `what-we-do.html` and `src/work/` cover the mascot, figures, sketch-to-poster sequence, video and scroll-driven matchbox. Keep the record shop on the homepage. Beyond Wednesday was retired. |
| Explore sponsorship | `offer.html`, `src/offer.*`, `src/placementArrows.js`. Show the matchbox, poster and photo together with one callout. Apply a logo locally to all three. Keep it outside the enquiry form. Preserve the Netlify form name, fields and honeypot. |

## Motion and interaction

- Give motion a physical reason. The aperture changes dates into photography, the tray slides inside the sleeve, and arrows grow towards the sponsor placements. Preserve natural vertical scrolling and direct links. Full-page transitions are deferred.
- Use `src/home/scroll.js` to limit scroll work to nearby elements and one update per frame. Use the latest intersection entry after fast jumps. Tune scroll distance independently from easing. The shutter uses 133svh of travel in addition to the pinned screen. Short screens and reduced motion use ordinary stacked sections.
- Use `src/headings.js` for the staggered SVG letter outline and solid ink sweep on selected single-line headings. Slide mixed or multiline headings in from the left. Retain readable HTML and show final states immediately for reduced motion.
- Use `src/buttons.css` and `data-icon` for primary ticket actions. Reserve a separate perforated stub for the symbol. Keep secondary links quiet. Preserve keyboard focus, touch targets of about 44px or larger, and tap feedback. Never depend on hover to reveal essential actions.
- `src/interactions.js` uses Motion for pointer gestures. React Bits Magnet and Tilted Card informed the design. Adapt useful techniques to the existing stack. Check licences and bundle impact when introducing code. Do not assume a registry connection exists.
- Homepage sections mount through `src/home/section.js` in separate shadow roots. Include shared styles explicitly. Query the appropriate root for elements, including during tests.
- Keep pupils masked to the eye openings and use one smoothed gaze direction. Load the 3D matchbox near the viewport, with a still for reduced motion, data saving or unavailable WebGL. Never let a failed enhancement hide the content.

## Verification and release

- Run `npm ci` in a fresh checkout, then `npm run dev`. Use the URL the server reports. Run `npm test` and `npm run size` for release checks. The latter builds production and checks transfer budgets. Use `npm run preview` to test that build.
- Compare 320px and 375–430px phones, short landscape, tablet and wide desktop. Test fast flicks, reverse scrolling, rotation, reduced motion and keyboard navigation. Check missing assets, horizontal overflow, clipped type and controls during animation. Report browser emulation accurately.
- Exercise affected journeys. Check calendar contents and photo deep links, centre-only playback and closing dialogs, record alignment, the scratch reveal, the matchbox fallback, and all three logo placements after upload, replacement and removal. Validate enquiries locally without contacting anyone.
- Check Git status, history and remote before a release. This workspace has previously contained a history-free copy alongside a separate release checkout. Preserve newer remote fixes and unrelated local work. Review the staged diff and test the exact release tree. Keep private originals, secrets, build output and unrelated studies out of the commit.
- Follow the current release request. For GitHub only with no Netlify publish, include `[skip netlify]` in the commit and check for other deployment workflows. For an authorised publish, verify the production site and deployed revision. Report the commit and any unverified checks. Never infer publishing permission from an earlier release.
