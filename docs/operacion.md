# Operación y mantenimiento

Cómo se comportan los módulos de GESTO y qué cuidar al modificarlos.

## Bitácora, métricas e inventarios

Además de las evaluaciones, la app registra la **actividad de campo** y el
**inventario de los técnicos** (ver `specs/002-metricas-e-inventarios/`).

- Los supervisores registran actividades en `bitacora.html`, indicando el día en
  que las hicieron. Las bitácoras anteriores a esa versión no traen fecha
  propia: se les muestra la de carga marcada con `~` porque es aproximada.
- El coordinador ve el **Tablero de Bitácora**, filtra por fecha, supervisor y
  zona, y exporta todo a un CSV que abre en Excel (lleva BOM UTF-8, por eso los
  acentos salen bien).
- El **inventario de herramientas** guarda, por técnico y herramienta, cuántas
  unidades hay en estado bueno, regular y malo. Con eso el
  **Requerimiento de Herramientas** responde cuántas unidades hay que reponer.
- El **material de uso diario** se registra como entregas con fecha, para ver el
  consumo en el tiempo.

Los catálogos (84 herramientas y 47 materiales) están en `js/inventario-data.js`
y salen de la planilla del cliente. Para cambiarlos hay que editar ese archivo.

En el inventario de herramientas, un **0 escrito** significa "se revisó y no
tiene", distinto de un campo en blanco, que significa "no se revisó". El reporte
del coordinador distingue las dos cosas.

## Jornadas que cruzan la medianoche

Una jornada de 22:00 a 02:00 se guarda con **la fecha en que comenzó** y sus 4
horas cuentan completas en ese día, como se cuenta un turno en nómina. No se
reparten entre los dos días.

Por eso el formulario pide "fecha en que **comenzó** la actividad", y si alguien
registra antes de las 6 de la mañana le ofrece el día anterior — que es cuando
más se confunde la gente. El tablero del coordinador avisa cuántas jornadas del
período cruzaron la medianoche, para que el cierre de mes se entienda.

> Al agregar las colecciones de inventario hay que **publicar de nuevo
> `firestore.rules`**, o las escrituras fallarán por permisos insuficientes.

## Corregir un nombre mal escrito

El coordinador corrige el nombre de un supervisor desde su ficha; el supervisor
corrige el de un técnico con el lápiz ✏️.

**No es un `updateDoc`.** El nombre está copiado dentro de siete colecciones
—cada evaluación, bitácora, técnico, enlace e inventario guarda su propia
copia— y los dos tableros **agrupan por nombre, no por identificador**. Si solo
se corrigiera el perfil, el coordinador vería dos supervisores: el mal escrito
con todo lo viejo y el corregido con lo nuevo.

Por eso [js/renombrar-data.js](../js/renombrar-data.js) lleva el catálogo de dónde
está copiado cada nombre, y [js/renombrar.js](../js/renombrar.js) lo propaga
buscando siempre **por identificador**, nunca por nombre, que es justo el dato
que está mal.

**Si agregas una colección que copie `supervisorNombre` o `tecnicoNombre`,
declárala en el catálogo.** Hay una prueba que lee el código y falla si te
olvidas, diciéndote cuál falta.

Dos cosas se quedan con el nombre viejo, a propósito:

- **La auditoría.** Es el registro de lo que pasó; reescribirlo sería mentir
  sobre el pasado.
- **Las evaluaciones que los técnicos hacen a su supervisor.** Su regla de
  Firestore es `allow update: if false`, y además ahí el nombre del supervisor
  nunca se muestra.

## Respaldo

El root tiene un botón **⬇️ Respaldo** que descarga un JSON con todas las
colecciones. Pregunta si incluir las fotos: con fotos el archivo queda completo
pero puede pesar decenas de megas; sin fotos es rápido y liviano.

**Si agregas una colección al sistema, agrégala también a
`COLECCIONES_RESPALDO` en [js/panel.js](../js/panel.js).** Esa lista se quedó atrás
una vez —se escribió antes de que existieran las bitácoras y los inventarios— y
durante meses el respaldo dio una falsa sensación de seguridad. Hay una prueba
que compara la lista contra las colecciones que el código realmente usa y falla
si falta alguna.

> No existe una función de restauración: el respaldo es el archivo JSON y
> recuperar sería a mano. Sirve para no perder los datos, no para volver atrás
> con un clic.

## Fotos de las bitácoras

Cada foto se comprime en el navegador a **WebP de 1024px** (con respaldo a JPEG
si el navegador no soporta WebP) y se guarda como **documento aparte** en
`bitacoras/{id}/fotos`. El documento de la bitácora solo lleva `numFotos`.

Se hace así por dos razones: un documento de Firestore no puede pasar de 1 MiB,
y el tablero del coordinador se descargaba las imágenes enteras solo para
graficar horas.

Las bitácoras anteriores a este cambio guardan las fotos en un campo `imagenes`
dentro del documento. Para moverlas:

```bash
# 1. Respaldo desde el panel del root (botón "⬇️ Respaldo")
# 2. Prueba en seco — no escribe nada:
GOOGLE_APPLICATION_CREDENTIALS=/ruta/clave.json \
  node scripts/migrar-fotos.mjs --proyecto airtek-evaluaciones
# 3. De verdad:
GOOGLE_APPLICATION_CREDENTIALS=/ruta/clave.json \
  node scripts/migrar-fotos.mjs --proyecto airtek-evaluaciones --aplicar
```

El script es idempotente: correrlo dos veces no duplica nada.

> **Hoy ninguna pantalla muestra las fotos**, solo las cuenta. Los supervisores
> están subiendo evidencia que nadie puede ver. Es un agujero funcional
> conocido, pendiente de decidir con el coordinador.

## Avisar a los usuarios qué cambió

Cuando alguien entra por primera vez después de una entrega, ve arriba del panel
una tarjeta con los cambios que le tocan **según su rol**. Se muestra una sola
vez por navegador y se cierra con "Entendido".

Para la próxima entrega, agrega una entrada arriba del arreglo `VERSIONES` en
[js/novedades.js](../js/novedades.js):

```javascript
{
  version: "2.1.0",
  fecha: "2026-10-20",
  titulo: "Lo que salió esta vez",
  cambios: {
    todos: ["Lo que le sirve a cualquiera"],
    supervisor: ["Lo que solo usa el supervisor"],
    coordinador: ["Lo que solo usa el coordinador"],
  },
}
```

Escríbelo en lenguaje de usuario: **qué puede hacer ahora que antes no podía**.
Nada de nombres de archivos ni de funciones — lo lee un supervisor en su
teléfono. Hay una prueba que falla si se cuela jerga técnica.

Lo de `todos` va en tercera persona, porque lo leen supervisores y coordinadores
por igual y no todos registran bitácoras.
