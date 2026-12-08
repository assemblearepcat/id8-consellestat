# id8.consellestat.cat — redirecció emmascarada

`index.html` carrega `https://stasi.nodecat.ch/` dins d'un iframe a pantalla completa, de manera que la barra d'adreces continua mostrant `id8.consellestat.cat` i el contingut és el node.

## Desplegament

- GitHub Pages, branca `main`, arrel del repositori (`/`).
- `CNAME` = `id8.consellestat.cat`.
- DNS a dondominio: registre `CNAME`, nom `id8`, valor `assemblearepcat.github.io`.

## Notes

- `stasi.nodecat.ch` no envia `X-Frame-Options` ni `Content-Security-Policy: frame-ancestors`, per tant es pot incrustar.
- El magatzem local del portal dins de l'iframe queda particionat pel navegador: la sessió de la màscara és pròpia i aïllada de l'accés directe al node.
- Si algun dia el node envia `frame-ancestors`, la màscara deixarà de veure's i caldrà servir el portal directament en aquest domini.
