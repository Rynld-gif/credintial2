# Credential Request Portal
HTML + CSS only. Supabase is the backend, Vercel is the host. No JavaScript, no Python, no server files.

## How it works
Form (HTML) -> Vercel (vercel.json forwards it) -> Supabase (function saves it and returns a page)

## Files
| File | What it does |
|---|---|
| public/index.html | Home page |
| public/requirements.html | Requirements per applicant type |
| public/request.html | Request form |
| public/track.html | Status tracking form |
| public/css/style.css | Design |
| public/manifest.webmanifest, public/icons/ | Makes it installable as a web app |
| supabase/schema.sql | Backend and database (SQL, the language of Supabase) |
| vercel.json | Connects the forms to Supabase |

## Setup
1. Supabase: create a project, open SQL Editor, paste supabase/schema.sql, click Run.
2. Supabase: copy your Project URL, and in Settings > API Keys copy the PUBLISHABLE key (sb_publishable_...).
3. vercel.json: replace YOUR-PROJECT-REF (2 places) and YOUR-PUBLISHABLE-KEY (2 places).
4. GitHub: upload the folder contents to a new repository.
5. Vercel: Add New Project, import the repository, Deploy.

Use only the publishable key. NEVER put the secret key (sb_secret_...) in any file here.

## Test after deploying
Submit one request, copy the reference number, then check it on the Track page.

## Update a status (staff)
Supabase > Table Editor > requests > edit `status`:
Pending, Processing, Ready for Pickup, Released, Rejected.

## Install as a web app
Android Chrome: menu > Add to Home screen. iPhone Safari: Share > Add to Home Screen.
Needs internet.

## Before real use
Use official requirements, add a privacy notice and protection against spam.
