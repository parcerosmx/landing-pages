# El proceso — de encargo a medición

La regla de oro: **el humano confirma, la IA no publica sola.**

---

## 0 · El encargo — 🔴 la parada obligatoria

**Nunca se maqueta sin saber qué acaba de ver la persona que llega.**

Las cinco preguntas viven en [`FICHA-NEGOCIO.md`](FICHA-NEGOCIO.md). La primera
**bloquea**: si no hay respuesta, se pregunta y se espera, o se dice
explícitamente que se está diseñando a ciegas.

---

## 1 · El material — antes de escribir, mirar qué hay

Tres comprobaciones, siempre en este orden:

1. **¿La foto es del sitio actual?** Por dato (GPS del EXIF, fecha), no por el
   nombre del archivo — por el nombre se elige justo al revés.
2. **¿Quién sale y de quién es la foto?** Son dos preguntas distintas: la primera
   es editorial, la segunda es de derechos.
3. **¿Los datos salen de su fuente?** ⛔ Ni un precio ni un horario tecleados.

📌 **El archivo fotográfico se indexa, no se recuerda.** Sin un índice con
`sede`, `personas`, `uso` y el motivo al lado, cada sesión vuelve a mirar las
mismas 500 miniaturas para volver a elegir lo mismo.

⚠️ Si el negocio no tiene fotos propias utilizables, **eso es un bloqueo que se
declara**, no un hueco que se rellena con banco de imágenes. Mientras llegan, un
panel tipográfico con la identidad de la marca se lee como una decisión; un
placeholder gris se lee como una página rota.

---

## 2 · Las tres versiones

**No son tres paletas: son tres teorías de por qué esta persona va a actuar.**

🔴 **El fallo ya cometido:** tres variantes que compartían el 80 % de la página y
se diferenciaban en un bloque. El dueño lo resolvió en una frase —*«se me hacen
iguales casi todas»*— y con razón: si las tres se parecen, la elección no informa.

**La prueba antes de enseñarlas:** describe cada versión en una frase que empiece
por «Se compra…». Si las tres frases se parecen, no son tres versiones.

| Versión | «Se compra…» | Primer bloque tras el hero |
|---|---|---|
| **La escena** | …la experiencia | Qué se siente estando ahí |
| **El detalle** | …el antojo, con palabras | Lo concreto, en lenguaje asociable |
| **Las pruebas** | …la certeza | Números y testimonios |

**Varía**: el orden del argumento, la densidad, cuántas fotos y de qué tamaño,
dónde cae la prueba social, cuánto pesa el bloque de acento.

**No varía nunca**: el CTA y su copy, la paleta, las tipografías, los datos, y el
listón de [`LISTON.md`](LISTON.md).

---

## 3 · Enseñarlas

Se miran **a 375 px** y se enseñan con captura, no con descripción.

1. Levantar el servidor y abrir la variante.
2. Viewport a 375 × 812.
3. **Pasar el listón antes de capturar.** Una versión que desborda a 320 px no se
   enseña: se arregla o se descarta.
4. Capturar el primer viewport y el bloque de cierre.

⚠️ **El panel del navegador no captura de forma fiable tras hacer scroll**, y en
una página larga las imágenes en `lazy` salen en blanco. Para lo de abajo: subir
la altura del viewport y capturar de una, o verificar por **estilos computados**
(`gridTemplateColumns`, `getBoundingClientRect()`), que no mienten.

Al presentarlas se dice, de cada una: **la apuesta, dónde cae el CTA medido en
píxeles, y el riesgo**. No se recomienda una en abstracto: se recomienda una
**para el tráfico que dijo el encargo**, y se dice por qué.

Entonces se pregunta cuál se aplica. **Aquí se para.**

---

## 4 · Aplicar la elegida

1. La ganadora pasa a su ruta definitiva.
2. ⛔ **Borrar las tres variantes**, incluida la ganadora en su ubicación de prueba.
3. Las piezas compartidas se mueven **dentro de la página**; solo entonces se
   decide si alguna merece ascender a un componente reutilizable.
4. Comprobar que cada acción de valor emite su evento **con su origen**.

---

## 5 · Verificar de verdad

El listón completo está en [`LISTON.md`](LISTON.md). Se mide **a 375 px, a 320 px
y a 1280 px**, y **se enseña la prueba**: captura o cifras. Nunca «ya quedó».

---

## 6 · Registrar

- **`APRENDIZAJES.md` de este repo** — si la pasada enseñó algo reutilizable.
  Es lo que evita que la próxima repita el error.
- **La bitácora del proyecto** — qué se eligió, **qué se descartó y por qué**.
  Las versiones que no ganaron son la mitad del valor de la pasada.
- **`FUNDAMENTOS.md`** — solo si la pasada **cambia una regla**. Lo derogado se
  reescribe con su motivo, no se borra.

---

## Lo que el proceso NO hace

- ⛔ **No aprueba copy.** Lo que escriba queda pendiente de aprobación, y se dice
  al entregar.
- ⛔ **No inventa un incentivo, un dato ni un testimonio.**
- ⛔ **No rediseña de paso** algo que nadie pidió, y menos una campaña viva.
- ⛔ **No decide.** Construye, enseña, espera.
