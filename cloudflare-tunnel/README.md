# Pasos para exponer una API Node.js con Cloudflare Tunnel

Prueba de concepto (PoC) con Cloudflare Tunnel para exponer tu API local en Node.js sin abrir puertos en tu router ni modificar el firewall.

### 1. Tener tu API en Node.js corriendo localmente

Por ejemplo, una API sencilla con Express:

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

Ejecuta:

```bash
node api.js

```

---

### 2. Instalar Cloudflare Tunnel (cloudflared)

Descarga e instala `cloudflared`:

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

Verificar instalación:

```bash
  cloudflared --version
```

---

### 3. Autenticarse con Cloudflare

Si ya tienes un dominio en Cloudflare:

```bash
    cloudflared tunnel login
```

##### Esto abrirá el navegador y pedirá elegir tu dominio registrado en Cloudflare.

---

### 4. Crear un túnel

Crea un túnel con nombre:

```bash
    cloudflared tunnel create mi-api-node
```

##### Esto generará un `UUID` para el túnel y lo guardará en `~/.cloudflared/`.

---

### 5. Configurar el túnel

Edita (o crea) el archivo `~/.cloudflared/config.yml`:

```bash
    tunnel: <UUID_DEL_TUNEL>
    credentials-file: /home/tu_usuario/.cloudflared/<UUID_DEL_TUNEL>.json

    ingress:
    - hostname: api.tudominio.com
        service: http://localhost:3000
    - service: http_status:404
```

##### Esto generará un `UUID` para el túnel y lo guardará en `~/.cloudflared/`.

---

### 6. Crear el CNAME en Cloudflare

Ve a tu panel de Cloudflare → DNS → agrega un `CNAME` para api.tudominio.com apuntando a:

```bash
    <UUID_DEL_TUNEL>.cfargotunnel.com
```

---

### 7. Levantar el túnel

Ejecuta:

```bash
    cloudflared tunnel run mi-api-node
```

Tu API local (`localhost:3000`) quedará expuesta en:

```arduino
    https://api.tudominio.com
```

---

### Alternativa rápida sin dominio (solo para pruebas)

Si no quieres usar un dominio de Cloudflare todavía, puedes usar el modo quick tunnel:

```bash
    cloudflared tunnel --url http://localhost:3000
```

Esto te generará una URL temporal tipo:

```arduino
    https://randomstring.trycloudflare.com
```

Con esto ya tienes una PoC lista: tu API en Node.js expuesta de manera segura por Cloudflare, sin abrir puertos.

---

## Documentación

- [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)
