# landing-pages — el conocimiento acumulado

Todo lo que hemos aprendido construyendo páginas de aterrizaje, **separado del
negocio que lo enseñó**, para que la siguiente landing —del rubro que sea— no
empiece de cero.

Nació el 26-ago-2026 destilando `parceros-web`, que llevaba meses acumulando
reglas, evidencia y errores caros dentro de su propio `AGENTS.md` y de su skill
`/landing`. El problema no era la calidad de ese material: era que estaba
amarrado a un restaurante.

## Cómo se usa

**Antes de maquetar la primera pantalla de cualquier landing:**

1. Llena [`FICHA-NEGOCIO.md`](FICHA-NEGOCIO.md) con el proyecto que toca. Es
   corta a propósito y **la pregunta 1 es la que bloquea**.
2. Lee [`FUNDAMENTOS.md`](FUNDAMENTOS.md). Son las reglas que no dependen del rubro.
3. Sigue [`PROCESO.md`](PROCESO.md): encargo → tres versiones → elección → aplicación.
4. Mide contra [`LISTON.md`](LISTON.md) antes de enseñar nada.
5. Cuando la pasada enseñe algo, escríbelo en [`APRENDIZAJES.md`](APRENDIZAJES.md).

## Los archivos

| Archivo | Qué es |
|---|---|
| [`FUNDAMENTOS.md`](FUNDAMENTOS.md) | Las reglas universales, con su evidencia y su motivo |
| [`PROCESO.md`](PROCESO.md) | El flujo de trabajo, de encargo a medición |
| [`LISTON.md`](LISTON.md) | El listón medible + el script que lo comprueba en el navegador |
| [`FICHA-NEGOCIO.md`](FICHA-NEGOCIO.md) | La plantilla que se llena por proyecto |
| [`APRENDIZAJES.md`](APRENDIZAJES.md) | Bitácora: qué enseñó cada proyecto, con fecha |
| `.claude/skills/landing/` | El skill invocable desde cualquier proyecto |

## Dos principios que ordenan todo lo demás

**1. Una regla es una decisión o es una consecuencia del soporte.** Antes de
heredar una regla de otro proyecto o de otro medio, pregunta qué problema
resolvía. Si ese problema no existe aquí, la regla tampoco. Esta lección salió
de copiar al menú web una superposición del menú impreso que solo existía porque
el papel mide 192 × 285 mm.

**2. La landing no controla lo que más pesa.** Lo que trae a la persona —el
anuncio, la reseña, el link-in-bio— es el factor de mayor peso en cualquier
modelo de conversión, y es el único que la página no puede cambiar. Por eso el
paso 0 no es opcional.

## Lo que este proyecto NO es

- ⛔ No es una plantilla de código. No hay componentes aquí; hay criterio.
- ⛔ No es una colección de "trucos de conversión". Ver la regla de **ninguna
  cifra que no se pueda abrir** en `FUNDAMENTOS.md` §7.
- ⛔ No decide por el dueño del negocio. Construye opciones, las enseña, espera.

## Proyectos que han alimentado esto

| Proyecto | Rubro | Qué aportó |
|---|---|---|
| `parceros-web` | Restaurante | Las 16 reglas base, el listón, las heurísticas y los errores caros |
| `fito-nanbal-alojamientos` | Hospedaje / turismo | Primer proyecto que consume el conocimiento en vez de generarlo |
