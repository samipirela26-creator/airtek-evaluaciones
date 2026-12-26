# Cómo contribuir

## Antes de escribir código

GESTO usa desarrollo guiado por especificaciones. Todo cambio de funcionalidad
empieza en `specs/`, no en el código:

1. Lee la [constitución](docs/constitution.md) y la [guía SDD](docs/sdd-guide.md).
2. Abre un issue que explique el problema.
3. Escribe `spec.md`, `plan.md` y `tasks.md`, y espera su aprobación.
4. Implementa una tarea a la vez, con las pruebas primero.

## Ramas y commits

Crea tu rama desde `master` y abre un pull request; no subas cambios directamente
a `master`, porque se publican de inmediato.

Los mensajes siguen [Conventional Commits](https://www.conventionalcommits.org/es/v1.0.0/),
en español:

```text
feat(inventario): exportar el reporte por zona
fix(login): mostrar el error cuando no hay conexión
```

Tipos habituales: `feat`, `fix`, `perf`, `docs`, `test` y `chore`.

## Antes de pedir revisión

- `npm test` pasa con Node.js 20, la versión que usa CI.
- `npm run test:rules` pasa, si tocaste `firestore.rules`.
- Regeneraste las copias con `bash preview/generar.sh`, si cambiaste el HTML de una página.
- Declaraste cualquier colección nueva en el respaldo y en el catálogo de nombres
  (ver [operación](docs/operacion.md)).
- Agregaste la entrada en `js/novedades.js` y en `CHANGELOG.md`, si el usuario nota el cambio.
- No incluiste datos personales ni credenciales. El repositorio es público.
