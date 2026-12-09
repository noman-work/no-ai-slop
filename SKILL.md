---
name: no-ai-slop
description: Audit and remove "AI slop" from web designs, landing pages, websites and UI (HTML/CSS/JS, WordPress/Kadence, React, any stack). Use when the user says "remove AI slop", "deslop", "make it not look AI-generated", "looks like a template", or asks to review or clean up a design, and before handing over any newly built page. Covers 21 visual patterns, 20 practical design rules, plus copy, palette and layout defaults, with a find-and-fix workflow.
---

# No AI Slop

The goal: a page that looks designed for this specific business, not one that looks generated. AI tends to build the same page every time. A single pattern from the list below is often harmless; several together make a page read as undesigned.

Source of the 21 patterns: Paralect, "Signs of AI slop in design" (https://www.paralect.com/blog/signs-of-ai-slop-in-design). The wording below is a working summary, not a copy of the article.

## Rules that override this skill

- The user's brief and the client's brand always win. If the brief explicitly asks for something on this list (for example, specific hero wording or a dark theme), keep it and adjust only the details around it.
- Never invent facts to replace slop: no made-up reviews, stats, logos, certifications, phone numbers or project history. If real material is missing, **leave the element out** and leave an HTML comment or README note. Don't put a placeholder on the page.
- Fixes must keep accessibility intact: contrast ≥ 4.5:1 for body text, visible focus, labels on fields, reduced motion respected.

## Workflow

1. **Read every page** that's in scope (HTML, CSS, JS, templates) and screenshot it at desktop and phone widths if a browser is available.
2. **Audit**: go through the 21 checks, 20 slop signs, 20 design rules, 6 UI principles and 9 motion and behaviour tips below, plus the palette, copy and structure checks. List each hit with file and line.
3. **Decide per hit**: remove it, replace it with real material, or keep it with a stated reason (it carries real information, or the brief asks for it).
4. **Fix**: when there are many hits, rewrite a section rather than patching it; scattered edits leave orphaned CSS.
5. **Verify**: run the grep sweep below, re-screenshot, check there's no horizontal overflow at 375px and 768px, test the forms and links, and check the console.
6. **Report**: what you removed, what you kept and why, and what real material the client still needs to supply.

## The 21 patterns and their fixes

| # | Pattern | Fix |
|---|---|---|
| 1 | Thick coloured stripe on one side of cards or panels | Use coloured edges only for real status: error, warning, action needed. |
| 2 | Borders around every block, often nested | Group with spacing and headings. Border only what must stand apart: form, selected item. |
| 3 | One word in a headline set in coloured italic or serif "for premium feel" | Emphasise at most one word per page, and only when the meaning needs it. |
| 4 | Small uppercase label ("eyebrow") above every heading | Delete. If it holds real information (date, filterable category), merge it into the heading. |
| 5 | Badges, pills, dots: "NEW", "LIVE", coloured dots with no legend | Use a badge only if it changes what the user does. Each colour gets 1 meaning site-wide. |
| 6 | Monospace for labels, tags, buttons, inputs (often CAPS_WITH_UNDERSCORES) | Use monospace only for code, tabular numbers and copyable strings. |
| 7 | Numbers written as words ("three steps") | Use digits: "3 steps". |
| 8 | Long, noun-heavy titles that describe a category | Use short titles that start with a verb, written for a specific reader. Move feature lists lower. |
| 9 | Emoji used as icons | Use one consistent icon set, or no icons. A plain list is fine. |
| 10 | Placeholders shipped: initials avatars, grey logo boxes, empty image frames | Every key page needs at least 1 real image. Remove empty frames and add a hidden TODO instead. |
| 11 | Overstuffed screens: chips, extra buttons, floating stats, banners, tips, "What's new" | For each element ask what the user does with it. If nothing, remove it. |
| 12 | Abstract diagrams that need labels to make sense | Show the real thing (photo, screenshot), or write one clear sentence. |
| 13 | "Demo" sections made of paragraphs and bullets | Show the product doing one real task (screenshot, short video). Keep text to a caption. |
| 14 | Glassmorphism / frosted cards over colour blobs | Use blur only for things that sit over content (menus, sheets). |
| 15 | Same radius and shadow on everything | Give buttons, cards, inputs and images different shapes. Most elements need no shadow. |
| 16 | Light grey body text on white | Body text needs ≥ 4.5:1 contrast. Use light grey only for skippable text. |
| 17 | Motion with nothing to say: pulsing dots, bouncing buttons, scrolling logo strips | Animate only what changes. Anything that moves by itself can be paused. |
| 18 | Fade / slide / unblur on every block as you scroll | Show content immediately. Use at most 1 meaningful animation, under 300ms, that respects reduced motion. |
| 19 | Proof nobody can check: round-number stats, generic logos, "Sarah K." testimonials | Use real names, roles and photos with a link to the source. No proof yet: drop the section. |
| 20 | Purple-to-blue gradients, gradient text | Choose colours that fit the product. Use solid colour for text. |
| 21 | Glows, neon edges and faint grid backgrounds on dark pages | Remove them. Keep one accent only where attention is needed. |

## 20 signs a design is AI slop

None of these is bad on its own; look for several together. Source: a reel by charles.unemployed on Instagram. "See" points to the fix elsewhere in this skill.

1. Arrows on every button (see extra checks)
2. Little dots between words
3. Overused eyebrows (see pattern 4)
4. Cream backgrounds (see default palettes)
5. One italic word in the headline (see pattern 3)
6. Sparkle icons
7. Everything in a card (see pattern 2)
8. The word "quiet" in page copy
9. Numbered sections (see decorative numbering)
10. Pulsing green dots (see pattern 17)
11. Blurry glows behind the hero (see patterns 14 and 21)
12. Instrument Serif
13. Coloured left borders (see pattern 1)
14. 3 icon cards in a row
15. Pills above the headline (see pattern 5)
16. The word "real" in page copy
17. Made-up stats (see pattern 19)
18. 2-word sentences
19. Sections fading in on scroll (see pattern 18)
20. Dithering

## 20 practical design rules

Apply these while building and check them in the audit. The brief and brand still win. Source: "20 Practical Design Tips", a reel by charles.unemployed on Instagram.

**Type**
- Left-align long text.
- Keep body text at regular weight.
- Use a tight line height on headlines.
- Use sentence case.
- Align neighbouring text on the baseline.
- Right-align numbers.

**Colour and depth**
- Tint greys blue.
- Tint text that sits on a coloured background.
- Use one hue per colour.
- Mute colours in dark mode.
- When something needs a shadow, layer it (see pattern 15: most elements need none).

**Spacing**
- Give more padding on the sides than top and bottom.
- Leave more space above a heading than below it.
- Set the gap to the height of the small text.

**Buttons, forms and states**
- Let the text fill about half the button.
- Keep Delete far from Save.
- Make buttons say what they do.
- Use labels, not placeholders, on fields.
- Add a call to action to empty states.
- Make landing page calls to action bigger (for example `.cta { font-size: 20px; }`).

## 6 UI principles

Names from a reel by bendoescareer on Instagram. The notes are added here, except the point of number 6, which is from the reel.

1. **Layout stability:** reserve space for images, embeds and late-loading content (`width`/`height` or `aspect-ratio`) so nothing jumps.
2. **Skeleton screens:** while content loads, show a shape that matches the final layout. This is a loading state, so it is not a shipped placeholder (pattern 10).
3. **Undo buttons:** for reversible actions, let the user undo instead of asking "are you sure?". Keep confirmation for actions that can't be undone.
4. **Von Restorff effect:** the item that differs gets remembered. Make the one main action stand out and keep the rest quiet.
5. **Labor illusion:** during a longer wait, show the steps being done. Show only steps that happen and add no fake delay.
6. **Peak-end rule:** people remember the high point and the end. Don't finish a task on a plain screen; make the last moment satisfying.

## 9 UI/UX motion and behaviour tips

Names from a reel by li.on.ai on Instagram (10 tips; the 10th is not shown). The notes are added here. Motion follows pattern 18: short, meaningful, respects reduced motion.

1. **Pulse to confirm:** 1 brief pulse after an action succeeds. Never a looping pulse (pattern 17).
2. **Expand the same element:** grow the clicked item into its detail view so the user sees where it came from.
3. **Crossfade icons with blur:** when an icon changes state (copy to check), fade between the 2 with a slight blur.
4. **Rubber band past the edge:** dragging past a limit resists, then springs back.
5. **Reveal with masks:** uncover content with a clip or mask where a reveal means something. Not on every section on scroll.
6. **Stage the focus:** quiet or dim the surroundings so attention lands on 1 thing.
7. **Fitts's law:** make frequent targets big and close to where the pointer or thumb already is.
8. **Hick's law:** more choices take longer to decide. Show fewer, or group them.
9. **Doherty threshold:** respond to input within 400ms, with a loading state if the result takes longer.

## Extra checks (common in AI output beyond the 21)

**Default palettes.** Generated designs cluster around 3 looks. Don't land on one unless the brief asks for it:
- warm cream background (around #F4F1EA) with a high-contrast serif and a terracotta or copper accent
- near-black background with a single acid-green, vermilion or amber accent
- broadsheet layout: hairline rules everywhere, zero radius, dense newspaper columns

Instead, take the colours from the client's world: the logo first, then the materials, tools and environment of the trade. Example: hi-vis yellow and galvanised grey for HVAC, or the blue and red of a refrigerant manifold gauge. Give each accent colour one job, for example "this colour means get a quote".

**Decorative numbering.** 01 / 02 / 03 is allowed only when order matters: real process steps, timelines.

**Gradient scrims on photos.** Prefer a solid panel next to the image, or below or overlapping it, rather than a dark-to-transparent overlay.

**Copy tells:**
- "Seamless", "elevate", "unlock", "empower", "cutting-edge", "in today's fast-paced world"
- "Not just X, it's Y"
- Groups of 3 adjectives
- Rhetorical questions as headings
- Em dashes everywhere
- Sentences that describe the page itself ("Four ways we help, ordered the way…")

Write plain verbs in sentence case. Make buttons say what happens ("Send enquiry", "Book a repair"). Error messages say what to fix, without apologising.

**Repetition.** The same claim (credentials, coverage, "trusted") repeated in a utility bar, the hero, a trust strip and the footer. Say it once well, plus once where it can be verified.

**Hover zoom on every image, and arrows on every link.** Pick one interaction language and use it sparingly.

**Prototype chrome.** Banners like "This is a prototype" and dotted "to be confirmed" underlines. Put these notes in HTML comments, the README or the footer, not across the design.

## Grep sweep (run after fixing; adjust paths)

```bash
# Labels, badges, placeholders, decoration
grep -rnE "eyebrow|kicker|overline|badge|pill|chip|placeholder__|skeleton|avatar|backdrop-filter|box-shadow|linear-gradient|radial-gradient|text-shadow|glow|animation:|@keyframes|border-left: ?[3-9]px" --include='*.html' --include='*.css' --include='*.scss' --include='*.jsx' --include='*.tsx' .

# Decorative numbering and numbers as words
grep -rnE ">0[1-9]<|counter\(|\b(Two|Three|Four|Five|Six) (steps|ways|reasons|things)" --include='*.html' --include='*.jsx' --include='*.tsx' .

# Copy tells
grep -rniE "seamless|elevate|unlock|empower|cutting-edge|game-?changer|fast-paced|world-class|best-in-class|not just .* it'?s" --include='*.html' --include='*.jsx' --include='*.tsx' --include='*.md' .

# Emoji
grep -rnP "[\x{1F300}-\x{1FAFF}\x{2600}-\x{27BF}]" --include='*.html' --include='*.jsx' --include='*.tsx' .
```

Each hit is a question, not an automatic deletion. A gradient used as a functional image scrim, or a counter on a real 3-step process, can stay if you state the reason.

## Before you call it done

- [ ] One memorable signature element, with everything around it quiet
- [ ] Palette comes from the brand and subject, not from one of the 3 default looks, and each accent has one job
- [ ] No eyebrows, decorative numbering, meaningless badges, stripes, glows or gradients
- [ ] No placeholders visible on the page; missing material is noted in comments or README
- [ ] Proof is real and checkable, or left out
- [ ] Copy is plain, specific, uses digits, and the buttons say what happens
- [ ] The 20 practical design rules are applied, or the exception is stated
- [ ] Contrast, focus states, reduced motion and mobile layout checked
- [ ] Screenshots reviewed at desktop and phone widths after the changes
