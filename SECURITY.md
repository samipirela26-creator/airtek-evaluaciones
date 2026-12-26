# Política de seguridad

## Versiones con soporte

Solo recibe correcciones la versión publicada, que corresponde a la rama `master`.

## Reportar una vulnerabilidad

**No publiques los detalles en un issue.** Usa
[Report a vulnerability](https://github.com/samipirela26-creator/airtek-evaluaciones/security/advisories/new),
que los envía en privado al responsable del proyecto. Si esa opción no está
disponible, abre un issue que solo pida un canal de contacto privado.

Incluye los pasos para reproducir el problema, su impacto y el rol con el que lo
encontraste. No accedas a datos de otras personas ni los modifiques: prueba con el
[modo de previsualización](preview/README.md) o con el emulador de Firestore.

## Qué no es una vulnerabilidad

La configuración de Firebase en `js/firebase.js` es pública por diseño. El control
de acceso está en `firestore.rules`; sí nos interesa cualquier forma de eludirlo.
