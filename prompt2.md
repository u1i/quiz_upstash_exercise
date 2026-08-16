The quiz app works now. Next I want to split it into two separate, deployable folders, because the admin page and the player page are deployed to different places and the player page must never carry the read-write token.

Produce two standalone static folders:

- `dist-player/` contains only the player page: its `index.html` plus its CSS and JS. It uses only the **read-only** token. The read-write token must not appear anywhere in this folder.
- `dist-admin/` contains only the admin page: its `index.html` plus its CSS and JS. It uses the **read-write** token.

Each folder must be a complete, standalone static site with its own `index.html`, so either folder can be opened or uploaded on its own with no other files. Do not put both pages in one folder, and do not include any development server or portal in these folders, just the plain static files.

Keep the config block at the top of the JavaScript in each folder so the URL and the token can still be filled in. `dist-player/` gets the URL and the read-only token only. `dist-admin/` gets the URL and the read-write token.
