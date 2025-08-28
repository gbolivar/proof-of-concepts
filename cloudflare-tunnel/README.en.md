# Steps to Expose a Node.js API with Cloudflare Tunnel

Proof of concept (PoC) using Cloudflare Tunnel to expose your local Node.js API without opening ports on your router or modifying the firewall..

### 1. Have Your Node.js API Running Locally

Have Your Node.js API Running Locally:

```javascript
// api.js
import express from "express";

const app = express();
const PORT = 3000;

app.get("/", (req, res) => {
  res.json({ message: "API funcionando con Cloudflare Tunnel 🚀" });
});

app.listen(PORT, () => {
  console.log(`API escuchando en http://localhost:${PORT}`);
});
```

Run:

```bash
node api.js

```

---

### 2. Install Cloudflare Tunnel (cloudflared)

Download and install `cloudflared`:

#### Debian/Ubuntu

```bash
  sudo apt update && sudo apt install cloudflared -y
```

#### Mac (Homebrew)

```bash
  brew install cloudflare/cloudflare/cloudflared
```

#### Windows (choco)

```bash
  choco install cloudflared
```

Verify installation:

```bash
  cloudflared --version
```

---

### 3. Authenticate with Cloudflare

If you already have a domain in Cloudflare:

```bash
    cloudflared tunnel login
```

##### This will open the browser and prompt you to choose your domain registered with Cloudflare.

---

### 4. Create a Tunnel

Create a named tunnel:

```bash
    cloudflared tunnel create mi-api-node
```

##### This will generate a `UUID` for the tunnel and save it in `~/.cloudflared/`.

---

### 5. Configure the Tunnel

Edit (or create) the file `~/.cloudflared/config.yml`:

```bash
    tunnel: <UUID_DEL_TUNEL>
    credentials-file: /home/tu_usuario/.cloudflared/<UUID_DEL_TUNEL>.json

    ingress:
    - hostname: api.tudominio.com
        service: http://localhost:3000
    - service: http_status:404
```

##### This will generate a`UUID` for the tunnel and save it in `~/.cloudflared/`.

---

### 6. Create the CNAME in Cloudflare

Go to your Cloudflare dashboard → DNS → add a `CNAME` for api.yourdomain.com pointing to:

```bash
    <UUID_DEL_TUNEL>.cfargotunnel.com
```

---

### 7. Start the Tunnel

Run:

```bash
    cloudflared tunnel run mi-api-node
```

Your local API(`localhost:3000`) will be exposed at:

```arduino
    https://api.tudominio.com
```

---

### Quick Alternative Without a Domain (For Testing Only)

If you don’t want to use a Cloudflare domain yet, you can use the quick tunnel mode:
```bash
    cloudflared tunnel --url http://localhost:3000
```

This will generate a temporary URL like:

```arduino
    https://randomstring.trycloudflare.com
```

With this, you have a PoC ready: your Node.js API exposed securely via Cloudflare, without opening ports.

---

## Documentation

- [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)
