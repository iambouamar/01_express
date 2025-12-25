# Express.js Deployment & Production (PM2)

Once your application is tested and secured, it's time to deploy. In production, you don't use `nodemon` or `node app.js`. You use a **Process Manager**.

## 1. Preparing for Production

### Environment Variables
Ensure your `NODE_ENV` is set to `production`. Express optimizes itself (caches views, less verbose errors) when this is set.

```bash
# In your server/hosting environment
export NODE_ENV=production
```

### Clean Dependencies
You don't need `jest` or `nodemon` in production.

```bash
# Installs only "dependencies", ignores "devDependencies"
npm install --production
```

---

## 2. Process Management with PM2

PM2 is the standard production process manager for Node.js. It keeps your app alive forever, reloads it without downtime, and helps with logging.

### Installation
```bash
npm install pm2 -g
```

### Basic Usage
Start your application:
```bash
# Instead of 'node app.js'
pm2 start app.js --name "my-api"
```

### Useful Commands
```bash
pm2 list                # Show running processes
pm2 stop "my-api"       # Stop specific app
pm2 restart "my-api"    # Restart app
pm2 delete "my-api"     # Remove app from list
pm2 logs                # View streaming logs
pm2 monit               # Visual monitor (CPU/Memory)
```

---

## 3. Cluster Mode (Scaling)

Node.js is single-threaded. By default, it uses only 1 CPU core. If your server has 4 cores, 3 are sitting idle. **Cluster mode** allows you to run multiple instances of your app (one per core).

```bash
# Start as many instances as there are CPU cores
pm2 start app.js -i max
```
*PM2 automatically load-balances traffic between these instances.*

---

## 4. Persistence (Startup Hook)

If your server reboots, you want your app to start automatically.

1.  Generate startup script:
    ```bash
    pm2 startup
    ```
    *(Copy/paste the command it outputs)*

2.  Freeze the current process list:
    ```bash
    pm2 save
    ```

---

## 5. Reverse Proxy (Nginx Concept)

In a professional setup, you typically don't expose Node.js (port 3000) directly to the internet. You put a web server like **Nginx** or **Apache** in front of it.

**Flow:**
`User (HTTPS/443)` -> `Nginx` -> `Express (localhost:3000)`

**Why?**
*   SSL/HTTPS termination.
*   Serving static files faster.
*   Better load balancing.
*   Security layer.

## 6. Summary Checklist
- [ ] `NODE_ENV=production` set.
- [ ] Code committed and pulled to server.
- [ ] `npm install --production` run.
- [ ] `.env` file created on server with secrets.
- [ ] App started with PM2 (`pm2 start app.js`).
- [ ] Firewall configured to allow traffic.
