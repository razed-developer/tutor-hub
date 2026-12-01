# RazedAnimator integration in Tutor Hub

RazedAnimator is a student-friendly drawing and animation editor bundled as a standalone client-side application.

- **Hub category:** Tools
- **URL:** `https://tutor-razed-hub.pages.dev/apps/razedanimator/`
- **Package:** `public/apps/razedanimator/`
- **Source:** https://github.com/razed-developer/razedanimator
- **Source version:** working-tree snapshot from December 1, 2026, **not yet committed to the source repo**. The packaged artifact is reproducible only from that local state; create a source release for subsequent updates.
- **Build:** React/Vite compiled static output; index references rewritten from root paths to `/apps/razedanimator/`.
- **Catalogue:** one Tools card is injected as a fixed bundled item in the Hub public React view. This works with or without D1 catalogue service and avoids duplicates when D1 has the same URL. Existing Hub Games and Tools items are untouched.
- **Data:** the editor saves projects in the student browser (local storage/IndexedDB on the Hub origin). The Hub does **not** upload drawings; browser storage clearing or switching devices does not carry projects over. Encourage portable project exports and check privacy and student data guidance.
- **Access:** no additional API permissions or Cloudflare D1 changes; all editing is client-side. Tutor Hub admin endpoints must still be restricted under Cloudflare Access.
- **Smoke tests before production:** host path, asset 200s, Tools card, Draw/Animate, clip timing ±1, grouping, local persistence after refresh, exports, Help pop-out and docking (popup blockers), mobile/keyboard.
- **Release:** verify GitHub branch and Cloudflare Pages production deployment SHA match before claiming live availability.
