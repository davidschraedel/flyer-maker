# Flyer Maker

A browser-based flyer and invite maker for events that should look like a person made them, not an AI chatbot.

Most generated invites share the same tells: neon palettes, confetti, clip-art icons on every line, every inch filled, and copy that announces the vibe instead of showing it. Flyer Maker is built to avoid those. It gives the user real design constraints, plenty of control, and a little controlled randomness, so the user can fix a typo or move one word without regenerating the whole thing or opening a full design suite.

## Principles

- **Commit to a style.** Each style is a real rule set (palette logic, type pairing, texture, layout, procedural ornaments), not a skin.
- **Hierarchy first.** One thing is clearly biggest, and the rest steps down.
- **Whitespace on purpose.** Empty space is a design tool.
- **Show, don't tell.** The example copy models specific details over adjectives ("Chili on the stove. Dessert around nine.").
- **Answer the hidden questions.** Parking, plus-ones, kids, when it ends, and an easy next step.
- **The user stays in control.** Styles set defaults, but every color, font, weight, tilt, and position can be overridden.

## Features

### Content & Typography
- **41 Document Formats**: Categorized format picker (`Freeform`, `Note Passed in Class`, `Museum Wall Label`, `Production Call Sheet`, `Classifieds`, reusable `Opening Crawl`, `Billing Block`, and `Held Sign / Phone`, plus 33 signature real-world document formats including `Tear-off Tabs`, `Redacted Case File`, `Library Checkout Card`, `Race Bib`, `Official Street-Closure Notice`, `Garment Care Tag`, `Prix Fixe Menu`, `Terminal / Man Page`, `Sign-up Sheet`, `Mundane Notice`, `Almanac / Tide Table`, `Listing`, `Band Farewell-Tour Poster`, `Judge's Scorecard & Ballot`, `Entry Form with Stub`, `Name Tag`, `Buy-in Receipt`, `Scantron Sheet`, `Fight Card`, `Song Request Slip`, `Channel Selector`, `Lanyard Badge`, `Change-of-Address Card`, `Family Tree / Yearbook Page`, `Route Grade Card`, `Trail Sign`, `Ticket Stub / Film Slate`, `Paint-by-Numbers`, `Produce Crate Label`, `Hang Tag`, `Order Ticket`, `Appointment Card`, and `Work Order`), each with tailored field labels, hints, and keyed example copy pools.
- **Structured event copy**: Editable title, host, crew/roles (for call sheets), date and time, venue, address, selling line, things to bring/details, perks, hidden-question notes (with quick-add chips), and next step/RSVP.
- **14 Design Styles**:
  - *Core*: Riso two-ink, Swiss grid, 2020 minimalist, Clip-art Deluxe, Old printer, and Zine collage.
  - *Print & Editorial*: Quiet editorial, Mid-century print, Painted & photocopied, and Bauhaus.
  - *High-Concept*: Cinematic / Movie poster (with Late-70s Space Opera, 90s Thriller, and Early-2000s Blockbuster variants), Stick-figure sign holder (with sign/flyer/phone prop, scale, position, tilt dice, and head cutout shapes), Rave '95, and 90s internet cat.
- **Type pairings & per-element typography**: 12 curated pairings (including Bricolage Grotesque, Fraunces, Space Grotesk, Space Mono, Archivo, Syne, Bodoni Moda, Jost, Cinzel, Oswald, and Anton) with adjustable title weight (300–900), body weight (300–700), title size scale (20%–160%), body text size scale (50%–150%), and per-element font, casing, letter-spacing, and line-height overrides.
- **Curated color palettes**: 32 high-contrast palettes + procedural harmonic color generation, with manual color pickers for paper and inks.
- **Tactile textures**: Riso grain, Halftone dots, Angled scanlines, Swiss grid, Photocopy Xerox, Dot screen, Pulp paper, or None (Clean).

### Precision Placement & Spacing
- **Direct canvas manipulation**: Click and drag title, info, copy, or photo right on the flyer preview with touch support for phones.
- **Visual element selection**: Interactive bounding box indicators with corner grips and badge. Click empty flyer space, the stage background, toggle a tab, or press `Escape` to unselect.
- **Granular sliders**: Dedicated X and Y coordinate sliders with quick-zero resets.
- **Tilt & angle control**: Tilt any element from -20° to +20° to give layouts hand-pasted character.
- **D-Pad nudging**: Step buttons (↑, ↓, ←, →) with 4px fine and 16px coarse increments.
- **Alignment controls**: Quick Left, Center, or Right alignment per element or across the flyer.
- **Vertical rhythm & density**: Block gap multiplier, global layout density slider, and a 1-click **Auto-Fit & Space** tool to naturally distribute content.
- **Layer ordering**: Reorder text blocks, photos, decorations, and QR code layers.

### Controlled Randomness
- **Dice & per-control locks**: Randomize layout, scatter & tilt, background decor (with editable/copyable seed), color palette, font pairing, texture, and example copy—with individual lock buttons to protect any setting from shuffling.

### Photos, Decorations & QR Codes
- **Multi-photo & decoration slots**: Upload multiple photos or custom/procedural decorations (tape, stamps, deckle edges, shapes), and reposition, scale, and tilt them directly on the flyer.
- **Style-aware blend modes**: Switch between translucent **Riso Ink Blend** (multiply pass overlapping background inks) and solid **Opaque Cutout** when working in the Riso style.
- **Built-in QR code slot**: Toggleable, crisp nearest-neighbor QR code block for RSVP links or event pages.

### Canvas Sizes, Safety & Export
- **Canvas sizes**: Poster (4:5), Square (1:1), Story (9:16), Print: Letter, and Print: 5×7", with an optional Story safe-zone guide and 1-Ink B&W photocopy preview.
- **Readability guard & copy lint**: Live WCAG contrast checks and canvas overflow alerts that guide without blocking.
- **Undo, redo & autosave**: Full history with `Cmd/Ctrl+Z` shortcuts and automatic local storage persistence.
- **High-resolution export**: Instant PNG export at web sizes (1080px, 1600px) and print-ready 300 DPI matching the active preset (1500px for 5×7", 2400px for Poster/Square, 2550px for Letter).
- **Recipe files**: Save complete flyer recipes (`.json`) to recreate a design exactly, or load "look only" to apply a saved visual style to new event words.
- **Theme support**: Dark and light modes with system preference auto-detection.

## Privacy

Everything runs locally in the browser. Text, photos, and recipes stay on device and are never transmitted to an external server. Web fonts load from Google Fonts.