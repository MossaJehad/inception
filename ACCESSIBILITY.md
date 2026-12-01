# Accessibility Statement

We are committed to making **Inception**—including its static portfolio site, hosted WordPress entry points, CLI lifecycle tooling, and documentation—accessible to everyone, including people using keyboards, screen readers, high-contrast modes, or reduced-motion settings.

---

## Conformance Standard & Status

- **Target Standard:** [WCAG 2.1 Level AA](https://www.w3.org/TR/WCAG21/) for custom web interfaces authored in this repository, plus accessible terminal output practices (`NO_COLOR`) for CLI tooling.
- **Current Status:** **Partially conformant** with WCAG 2.1 Level AA. Core semantics, high-contrast color tokens, focus styling, reduced-motion handling, and plain-text CLI fallbacks are in place, while specific gaps are tracked under [Known Limitations](#known-limitations).

---

## Scope

| Surface | Location / URL | Ownership |
| :--- | :--- | :--- |
| **Static Portfolio (Bonus)** | `srcs/requirements/bonus/static_site/site/` (`/portfolio/`) | Authored and maintained in this repository |
| **CLI & Lifecycle Tooling** | `Makefile`, `srcs/requirements/tools/` | Authored and maintained in this repository |
| **Project Documentation** | `README.md`, `USER_DOC.md`, `DEV_DOC.md`, `docs/` | Authored and maintained in this repository |
| **WordPress & Admin Panel** | `https://mhasoneh.42.fr/`, `/wp-admin/` | Upstream WordPress 7.1.3 core & default theme |

---

## Implemented Accessibility Measures

### Static Portfolio (`/portfolio/`)
- **Semantic Structure:** Declares `<html lang="en">`, UTF-8 charset, and responsive viewport metadata; organizes content with `<header>`, `<nav aria-label="Main navigation">`, `<main>`, `<section>`, `<article>`, and `<footer>`, plus a logical heading hierarchy (`<h1>`–`<h3>`).
- **High-Contrast Dark Palette:** Declares `color-scheme: dark` with contrast ratios exceeding WCAG 2.1 AAA (7:1) across text surfaces:
  - Primary text (`#edf3ed` on `#101513`): **16.37:1**
  - Secondary text (`#a5b3a8` on `#101513` / `#141b17` / `#1b2920`): **8.44:1** / **8.02:1** / **6.94:1**
  - Accent (`#b8e994` on `#101513`): **13.28:1**; button text (`#182211` on `#b8e994`): **11.85:1**
- **Keyboard & Focus Visibility:** Native anchor navigation with visible focus outlines (`a:focus-visible { outline: 2px solid var(--accent); outline-offset: 6px; }`).
- **Assistive Technology & Progressive Enhancement:** Marks decorative elements (`aria-hidden="true"` on cursor, status dot, nav/button arrows, window dots, skill icons, and decorative index number), labels the home link (`aria-label="Portfolio home"`), works without JavaScript (`script.js` only updates the footer year), and uses zero external font or framework CDNs.
- **Responsive & Reduced Motion:** Adapts cleanly across desktop and mobile (`<= 950px`, `<= 720px`) and disables smooth scrolling under `@media (prefers-reduced-motion: reduce)`.

### CLI & Lifecycle Tooling (`Makefile` & `srcs/requirements/tools/`)
- **Color Independence:** `Makefile` honors the [`NO_COLOR`](https://no-color.org/) environment variable, provides `COLOR=auto|always|never`, and automatically strips ANSI escape sequences for non-interactive streams or `TERM=dumb`.
- **Explicit Text Labels:** Lifecycle status lines pair color with bracketed text prefixes (`[SETUP]`, `[CHECK]`, `[BUILD]`, `[START]`, `[READY]`, `[DONE]`, `[PASS]`, `[ERASE]`), so meaning never relies on color alone.

### Documentation
- Written in plain, structured Markdown readable in terminals, editors, and screen readers; Mermaid architecture diagrams in `README.md` are paired with equivalent Markdown tables.

---

## Known Limitations

We are aware of the following accessibility gaps and track them for improvement:

1. **No Skip-to-Main-Content Link (`srcs/requirements/bonus/static_site/site/index.html`):** Keyboard users must tab through header navigation links to reach `<main>`.
2. **Generic Container `aria-label` (`srcs/requirements/bonus/static_site/site/index.html`):** `.terminal` applies `aria-label="Inception architecture diagram"` on a generic `<div>` without a landmark/widget role (such as `role="region"` or `<figure>`/`<figcaption>`), which some screen readers ignore.
3. **Unmarked Decorative Symbols (`srcs/requirements/bonus/static_site/site/index.html`):** Arrows (`↗`, `↑`) in `View source ↗`, `Open WordPress ↗`, `Read the source ↗`, and `Back to top ↑`, as well as terminal checkmarks (`✓`), are not yet wrapped in `aria-hidden="true"`.
4. **Non-Underlined Inline Links (`srcs/requirements/bonus/static_site/site/style.css`):** `a { text-decoration: none; }` removes underlines on `.text-link`, `.project-links a`, and footer links, reducing visual distinction from surrounding text without hover.
5. **CLI ASCII Banner (`Makefile`):** `make banner` outputs an ASCII art header that can be noisy for terminal screen readers (plain `make ps` / `make logs` / `NO_COLOR=1` avoid ANSI styling, though the banner still prints on `setup`/`help`).
6. **Upstream WordPress Accessibility:** Accessibility of `/` and `/wp-admin/` depends on upstream WordPress 7.1.3 core and its active theme rather than custom code in this repository.
7. **Manual Verification Only:** No hosted CI accessibility audit (such as axe-core or Lighthouse) is configured; checks are currently manual.

---

## Accessibility Guidelines for Contributors

When modifying `srcs/requirements/bonus/static_site/`, CLI output, or documentation:

- Keep native HTML semantics, landmarks, and ordered headings; avoid clickable `<div>`/`<span>` controls.
- Maintain visible `:focus-visible` outlines, WCAG AA contrast (`>= 4.5:1` for body text, `>= 3:1` for large text/UI components), and `@media (prefers-reduced-motion: reduce)` support.
- Hide purely decorative symbols and icons with `aria-hidden="true"` and avoid relying on color alone.
- Keep `Makefile` and shell scripts compatible with `NO_COLOR=1`, `COLOR=never`, and non-TTY pipes.
- Pair visual diagrams in Markdown docs with concise text or tables.

---

## Testing & Verification

To verify accessibility locally after starting the stack (`make`):

1. **Keyboard navigation:** Tab through `https://mhasoneh.42.fr/portfolio/` (or `:8443` in rootless mode) and confirm focus order and visible outlines on every link.
2. **Zoom & reflow:** Check the portfolio at **200% browser zoom** and narrow mobile widths (`375px`) for clipping or horizontal overflow.
3. **Reduced motion & no-JS:** Verify `prefers-reduced-motion: reduce` and JavaScript-disabled rendering keep all content and navigation intact.
4. **CLI plain output:** Run `NO_COLOR=1 make help` and `COLOR=never make ps` to confirm output stays readable without ANSI codes.

---

## Feedback & Reporting Accessibility Barriers

If you encounter an accessibility barrier in this project or its documentation:

- **Public issue:** Open an issue at [github.com/MossaJehad/inception/issues](https://github.com/MossaJehad/inception/issues) using the **Accessibility issue** template (applies the `accessibility` label).
- **Private contact:** Follow the contact guidance in [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) if you need to reach the maintainer (`mhasoneh`) privately. Do not include secrets, credentials, or private logs in public reports.

Include the affected page, command, or file, reproduction steps, your browser/OS/assistive technology, and the expected versus observed behavior. As this is a personal 42 educational project, no guaranteed response SLA is promised, but verified accessibility barriers are welcome and reviewed alongside functional fixes.
