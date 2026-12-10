# AJ MOTION

Static GitHub Pages frontend with existing Supabase CMS.

1. Create a public GitHub repository named `aj-motion`.
2. Upload the contents of this folder (including assets and .nojekyll) to main.
3. Settings > Pages > Deploy from a branch > main > / (root) > Save.
4. Open the published URL shown by GitHub; append admin.html for CMS.

For local testing run `python -m http.server 8000` in this folder.

Favicon: Admin > General > Favicon settings > upload PNG/JPG/WebP > Save changes. Uploads become 32x32 PNG; 512x512 source recommended. URL input is not resized. Refresh the public page.

Existing Supabase project and data are retained. Public publishable keys are intended for browser use; never commit service-role keys, passwords or Instagram tokens. Verify RLS and storage policies before publishing. GitHub Pages is static; Supabase provides authentication, storage and database. External CDN dependencies and hosted media require internet.
