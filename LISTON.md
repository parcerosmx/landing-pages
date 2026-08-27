# El listón — se mide, no se opina

Ninguna versión se enseña sin pasar esto. Se mide **a 375 px**, que es donde está
la mayoría del tráfico de cualquier negocio local.

| # | Criterio | Cómo se comprueba |
|---|---|---|
| L1 | `scrollWidth` = ancho del viewport a **375 px y 320 px** | `document.documentElement.scrollWidth` |
| L2 | Ningún objetivo tocable < **24 × 24 px** (WCAG 2.2 SC 2.5.8); el CTA principal > 44 px | `getBoundingClientRect()` sobre `a, button, summary, input` |
| L2-bis | ⚠️ Excepción: el «Saltar al contenido» mide 1 × 1 oculto y 175 × 44 al enfocarse. **Es el patrón correcto** — si L2 devuelve exactamente un objetivo pequeño, comprueba que sea ese antes de tocar nada | Mirar su `textContent` |
| L3 | Ningún texto por debajo de **12 px** | `getComputedStyle().fontSize` |
| L4 | El **CTA principal arranca por encima de ~420 px** — o el desvío se declara por escrito | `getBoundingClientRect().top` |
| L5 | axe-core sin violaciones **auditando en móvil** | ⚠️ A 1280 px la barra inferior está oculta y sus fallos no salen |
| L6 | Si es landing de campaña: emite `noindex` y **no emite JSON-LD** | Contar `script[type="application/ld+json"]` |
| L7 | Cada acción de valor manda su evento **con su `origen`** | Catálogo de eventos del proyecto |
| L8 | Toda imagen optimizada lleva `sizes` | Sin él el `srcset` se arma con el ancho del archivo |
| L9 | **A 1280 px**: sin desbordamiento, retículas correctas y las demás páginas intactas | Estilos computados, no captura |
| L10 | Contraste ≥ 4.5:1 en texto normal y ≥ 3:1 en texto grande, **medido sobre la foto real** donde haya texto encima | Muestreo del píxel, no el token de color |

⚠️ **L5 solo sirve auditando en móvil.** Es una lección pagada.

⚠️ **L6 no es un detalle.** Marcar con datos estructurados una página que declara
`noindex` son dos señales que se contradicen, y un `FAQPage` en una landing
duplicaría el de la home con las mismas preguntas.

📌 **L9 se comprueba por estilos computados, no por captura.** El panel del
navegador no captura de forma fiable tras hacer scroll.

---

## El script

Pegar en la consola del navegador con el viewport ya en 375 px.

```js
(() => {
  const vw = document.documentElement.clientWidth;
  const r = { viewport: vw, L1_scrollWidth: document.documentElement.scrollWidth, desborda: document.documentElement.scrollWidth > vw };

  r.L2_objetivos_pequenos = [...document.querySelectorAll('a,button,summary,input,select,[role="button"]')]
    .map(e => ({ e, b: e.getBoundingClientRect() }))
    .filter(({ b }) => b.width > 0 && (b.width < 24 || b.height < 24))
    .map(({ e, b }) => `${e.tagName} "${(e.textContent || '').trim().slice(0, 30)}" ${Math.round(b.width)}x${Math.round(b.height)}`);

  r.L3_texto_pequeno = [...document.querySelectorAll('body *')]
    .filter(e => e.children.length === 0 && (e.textContent || '').trim())
    .map(e => ({ e, px: parseFloat(getComputedStyle(e).fontSize) }))
    .filter(({ px }) => px < 12)
    .map(({ e, px }) => `${px}px — "${(e.textContent || '').trim().slice(0, 30)}"`);

  const cta = document.querySelector('[data-cta="principal"]');
  r.L4_cta_top = cta ? Math.round(cta.getBoundingClientRect().top + scrollY) : 'sin [data-cta="principal"]';

  r.L6_jsonld = document.querySelectorAll('script[type="application/ld+json"]').length;
  r.L6_noindex = document.querySelector('meta[name="robots"]')?.content ?? 'sin meta robots';

  r.L8_img_sin_sizes = [...document.querySelectorAll('img[srcset]')].filter(i => !i.sizes).length;

  console.table(r);
  return r;
})();
```

📌 **Marca el CTA principal con `data-cta="principal"`** en cualquier proyecto que
consuma este listón. Es una línea de HTML y hace que L4 sea automático en vez de
una inspección a ojo.

---

## Lo que el script NO comprueba

Estas se miran a mano, y son las que más caro salen:

- **L5 (axe)** — se corre con la extensión o con `@axe-core/playwright`.
- **L10 (contraste sobre foto)** — el token de color no dice nada si el texto va
  encima de una imagen. Se muestrea el píxel real en la zona más clara de la foto.
- **Que la foto sea del sitio actual.**
- **Que cada bloque se gane su scroll.** Si un bloque solo reformula algo que ya
  se dijo, ningún script lo va a marcar.
