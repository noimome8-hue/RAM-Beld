# CYBER BEE setup (Android, Chrome, free)

## 1. Supabase
1. supabase.com > New project.
2. SQL Editor > paste all of `supabase/schema.sql` > Run (once).
3. Edge Functions > Deploy a new function > Via editor. Name it exactly `verify-upload-code`, replace the code with `index.ts`, Deploy.
4. In that function's settings, turn OFF "Verify JWT" and save.
5. No access code or secret to add.
   (The project URL and secret key are provided to the function automatically.)
6. Copy the Project URL and the **publishable** key (Project Settings > API Keys).

## 2. GitHub
1. github.com (Desktop site on) > New repository `cyber-bee` > Public.
2. Add file > Upload files > choose `index.html`, `style.css`, `script.js`, `config.js`, `README.md` > Commit.
3. Add file > Create new file > name `supabase/schema.sql` > paste > Commit.
   Repeat with `supabase/functions/verify-upload-code/index.ts`.
4. Open `config.js` > pencil > paste your URL and publishable key > Commit.

## 3. Publish
Settings > Pages > Deploy from a branch > `main`, `/ (root)` > Save. Wait a few minutes.
Site: `https://YOUR-USERNAME.github.io/cyber-bee/`

## 4. Test
- The site opens directly; anyone can upload.
- Upload one of each type. Newest is at the top, also after refresh.
- Open the link on another phone: same posts, no code needed to view.
- No edit or delete buttons.

## Problems
- 404: `index.html` must be in the repository root (not inside a folder).
- "Not connected": fix `config.js`.
- Upload fails: check the function name and that Verify JWT is off.
- Old page showing: hard refresh after a few minutes.

## Limits
- 50 MB per file; free plan storage and bandwidth are limited.
- "Permanent" means through the website. You, as project owner, can still remove content in Supabase
  (files in Storage; for posts, first run `alter table posts disable trigger permanent;`, then re-enable).
