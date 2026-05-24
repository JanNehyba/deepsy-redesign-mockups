# DeePsy redesign prototype — ARCHIVED (do not use)

> **This repository is archived and no longer maintained.**
> The HTML mockups here were a **wrong path**. They generated a parallel
> stack (Tailwind CDN, static HTML) that did not reflect the real DeePsy
> application — which is built on CodeIgniter 4 + Bootstrap 4.5 + jQuery.

## Why this is archived

These mockups suffered from typical AI-generated SaaS template problems:
- ignored real DeePsy palette and visual identity
- invented SOAP therapy note format (DeePsy actually has 8 sections defined
  in `app/Config/TherapyNote/structure.php`)
- generated fake dashboard metrics that don't exist in the real app
- assumed wrong information architecture (collapsed episodes into clients)
- delivered a parallel "AI-looking" landing page instead of the real
  research-project DeePsy

## What replaced this

The real redesign now lives directly in the private DeePsy / Monitor
repository as a **conservative visual refinement** of the existing
SCSS / PHP / Bootstrap 4 stack, following the rule:

> _"Senior designer cleanup, not AI redesign."_

The new approach:
1. Visual audit of every existing element (preserve / modernize / move / hide / remove)
2. Design tokens layer in `_sass/screen.scss` (semantic aliases over current
   colors, no new framework)
3. Typography / spacing / focus / button cohesion improvements
4. No new framework, no parallel mockups, no fake content

## Files in this archived repo

The HTML / CSS files below were the wrong artifacts. They are kept only
for git history. **Do not use them as a source of truth.**

```
dashboard.html, clients.html, client.html, episode.html, session.html,
landing.html, index.html, styles.css, IA.md
```

---

Archived 2026-05-24.
