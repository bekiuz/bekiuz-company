# BEKIUZ Company — launch and UI/UX completion plan

This checklist describes the current single-page studio website and the work required before calling it production-ready. It deliberately separates implemented behavior from planned work.

## Current implementation observed in `index.html`

- Single-page sections: services, concept cards, approach, process, about, contact, footer.
- Responsive navigation with Escape-to-close behavior.
- Concept-card category filters with pressed-state accessibility.
- Contact form validates required fields and prepares a Telegram or email message for the visitor to send.
- Contact form does **not** submit to a server or persist leads.
- Project cards are explicitly described as concepts, not completed client work.
- Optional AI widget is loaded from `agent-widget.js`; its availability and behavior require a separate runtime test.

## Release blockers

- [ ] Confirm the canonical public URL and verify every metadata, sitemap, and social-preview URL against it.
- [ ] Test the page at 360px, 390px, 768px, 1024px, and wide desktop widths.
- [ ] Test navigation, Escape handling, filter buttons, form validation, clipboard fallback, and Telegram hand-off on mobile and desktop.
- [ ] Verify `agent-widget.js` loads safely when the AI service is unavailable; provide a clear fallback.
- [ ] Add a real lead endpoint only after its hosting, privacy notice, spam protection, and data-retention policy are agreed.
- [ ] Replace concept cards with verified portfolio entries only; never present concepts as delivered client projects.
- [ ] Check contrast, visible keyboard focus, reduced-motion behavior, semantic headings, and form labels.
- [ ] Run HTML validation, link checks, Lighthouse/accessibility checks, and a production build where applicable.
- [ ] Review contact destinations and public business details before release.

## UI/UX design direction

- Keep the existing editorial studio identity: restrained neutral surfaces, strong typography, and violet accent.
- Use a consistent spacing scale (4, 8, 12, 16, 24, 32, 48, 64px) and a small set of type sizes.
- Make primary actions visually distinct and use consistent hover, focus, disabled, and success/error states.
- Keep navigation compact on mobile; ensure tap targets are comfortable and content does not overflow.
- Use real project screenshots and concise outcomes when verified assets become available.
- Avoid decorative motion that delays reading; honor `prefers-reduced-motion`.

## Safe release sequence

1. Work on a feature branch.
2. Review the diff and run available checks.
3. Open a pull request for review.
4. Merge and deploy only after explicit approval.
5. Verify the live URL and record the deployed commit.

## Scope boundaries

Do not add secrets to the repository. Do not claim a bot, backend, AI service, or Minecraft world is live until it has been launched and tested in its actual runtime.
