# Deploying Polaroid Wall

A walkthrough for one Linux server with Node.js 20 or newer, Caddy in front for HTTPS, and systemd keeping the app running. The [README](../README.md) covers running it locally first; every environment variable is listed in [reference.md](reference.md#environment-variables).

Run these from a checkout of the repository on the server.

## 1. Create a system user

```bash
useradd --system --no-create-home --shell /usr/sbin/nologin polaroid-wall
```

## 2. Create directories and set permissions

```bash
mkdir -p /opt/polaroid-wall/data
mkdir -p /var/www/polaroid-wall/uploads/thumbs
chown -R polaroid-wall:polaroid-wall /opt/polaroid-wall /var/www/polaroid-wall
```

## 3. Deploy the app

```bash
# Copy server files
cp -r server/* /opt/polaroid-wall/
cd /opt/polaroid-wall && npm install --omit=dev

# Copy frontend files
cp index.html /var/www/polaroid-wall/
cp -r tv /var/www/polaroid-wall/
# Static pages and hero image
cp admin.html robots.txt /var/www/polaroid-wall/
cp -r js img /var/www/polaroid-wall/
```

## 4. Install and start the systemd service

```bash
# Edit the service file to set your passwords first
cp server/polaroid-wall.service /etc/systemd/system/
systemctl daemon-reload
systemctl enable --now polaroid-wall
```

## 5. Configure Caddy

```
your-domain.com {
    root * /var/www/polaroid-wall

    # The app checks the viewing session before serving any photo
    reverse_proxy /api/* 127.0.0.1:3300
    reverse_proxy /uploads/* 127.0.0.1:3300
    file_server

    header {
        Content-Security-Policy "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; font-src https://fonts.gstatic.com; img-src 'self' data: blob:; connect-src 'self'; object-src 'none'; base-uri 'none'; form-action 'self'; frame-ancestors 'none'"
        X-Content-Type-Options nosniff
        Referrer-Policy same-origin
        Permissions-Policy "geolocation=(), microphone=(), camera=(), payment=()"
        Strict-Transport-Security "max-age=31536000"
        X-Robots-Tag "noindex, nofollow"
        -Server
    }
}
```

Upgrading from an earlier version? Caddy used to serve `/uploads` straight from disk. Route it to the app as above, or photos stay public.

```bash
systemctl reload caddy
```

## 6. Set up hourly backups (optional)

```bash
chmod +x /opt/polaroid-wall/backup.sh
echo "0 * * * * root /opt/polaroid-wall/backup.sh >> /var/log/polaroid-wall-backup.log 2>&1" \
  > /etc/cron.d/polaroid-wall-backup
```

