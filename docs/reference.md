# Polaroid Wall reference

The server's settings and the admin API. For a full server setup, see [deploy.md](deploy.md).

## Environment variables

| Variable | Default | Description |
|---|---|---|
| `UPLOAD_PASSWORD` | `changeme` | Shared password guests use to upload |
| `ADMIN_PASSWORD` | same as upload | Password for admin endpoints |
| `SESSION_SECRET` | random per start | Signs viewing sessions. Set it (`openssl rand -hex 32`) so guests stay signed in across restarts |
| `PRIVATE_WALL` | `1` | `1` requires the event password to see the wall and photos. `0` makes viewing public; uploads still need the password |
| `PORT` | `3300` | Port the server listens on |
| `SERVE_STATIC` | unset | Set to `1` (or a directory path) to serve the static site from Node — dev/demo only |
| `APP_DIR` | `/opt/polaroid-wall` | App directory (SQLite DB lives here) |
| `WEB_ROOT` | `/var/www/polaroid-wall` | Web root (uploaded photos served from here) |

Set these in your systemd unit or `.env` file — **never hardcode passwords in source**.


## Admin API

Open `/admin.html` and sign in with `ADMIN_PASSWORD` (or the upload password if no admin password is set). The password is kept in `sessionStorage` only. The page lets you browse every photo, edit a guest's name or note, delete a photo, and download everything as a ZIP. It isn't linked from the guest pages, so bookmark it. It uses the `X-Admin-Password` header against these endpoints, and wrong passwords count toward the same lockout as the guest password:

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/admin/check` | Verify admin password |
| `GET` | `/api/photos` | List photos (needs a viewing session or the admin header when the wall is private) |
| `DELETE` | `/api/photos/:id` | Delete a photo and its files |
| `PATCH` | `/api/admin/photos/:id` | Edit guest name or note |
| `GET` | `/api/admin/download-all` | Download all photos as a ZIP |
