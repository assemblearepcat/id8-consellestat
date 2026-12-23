# Capçaleres de seguretat d'id8.consellestat.cat

GitHub Pages no permet configurar capçaleres HTTP de resposta. Només admet
les etiquetes `<meta>` que ja hi ha a `index.html` (Content-Security-Policy,
Referrer-Policy i X-Content-Type-Options).

Per tenir totes les capçaleres que demana securityheaders.com cal posar un
proxy al davant (Cloudflare, pla gratuït):

1. Passar el DNS de `consellestat.cat` a Cloudflare (canviar els nameservers
   al registrador, dondominio).
2. A Cloudflare, crear el registre CNAME `id8` cap a `assemblearepcat.github.io`
   amb el núvol taronja activat (proxied).
3. A Rules > Transform Rules > Modify Response Header, afegir aquestes
   capçaleres a `https://id8.consellestat.cat/*`:

```
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Frame-Options: SAMEORIGIN
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: accelerometer=(), autoplay=(self "https://stasi.nodecat.ch"), camera=(), clipboard-write=(self "https://stasi.nodecat.ch"), encrypted-media=(self "https://stasi.nodecat.ch"), fullscreen=(self "https://stasi.nodecat.ch"), geolocation=(), gyroscope=(), magnetometer=(), microphone=(), midi=(), payment=(), picture-in-picture=(self "https://stasi.nodecat.ch"), usb=()
Content-Security-Policy: default-src 'none'; frame-src https://stasi.nodecat.ch; img-src https://stasi.nodecat.ch data:; style-src 'unsafe-inline'; base-uri 'none'; form-action 'none'; frame-ancestors 'self'
```

4. A SSL/TLS > Edge Certificates, activar HSTS (o deixar-lo a la regla de
   dalt).

Notes:
- `includeSubDomains` afecta tots els subdominis de `consellestat.cat`.
- `frame-ancestors` no funciona dins de `<meta>`; només com a capçalera.
- La CSP de la màscara només permet enmarcar `https://stasi.nodecat.ch`.
