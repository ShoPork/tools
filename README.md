# tools

Small public web tools that run entirely in the browser (no server, no upload).

Live site: https://shopork.github.io/tools/

## Tools

- **[crop-pdf](crop-pdf/)** — upload a photo, crop a circle, rectangle or free-form shape, set the width in cm (for a circle: the diameter), and get an A4 PDF with the crop centered at that exact size. Print at "Actual size / 100%".
- **[cookie-cutter](cookie-cutter/)** — Customold: design a cookie cutter from 3,795 icons, set size / wall / depth / grip lip, see it in live 3D and download the STL. This folder is the web build of [ShoPork/customold](https://github.com/ShoPork/customold); to update it, in that repo set `"experiments": { "baseUrl": "/tools/cookie-cutter" }` in `app.json`, run `npx expo export -p web`, and replace this folder with `dist/`.
- **[pdf-helper](pdf-helper/)** — PDF Helper: finds a circle or rectangle in photos, straightens angled shots, and lays the crops out on PDF pages (1–2 per page, padding, A4/Letter). Web build of [ShoPork/PDF-helper](https://github.com/ShoPork/PDF-helper); to update it, run `npm run build` there and replace this folder with `dist/`.
