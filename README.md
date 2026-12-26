<div align="center">

<img src="icons/icon-192.png" alt="Ícono de GESTO" width="88">

# GESTO

**Evaluación de técnicos, bitácora de campo e inventario de herramientas en una sola aplicación web.**

[![CI](https://github.com/samipirela26-creator/airtek-evaluaciones/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/samipirela26-creator/airtek-evaluaciones/actions/workflows/ci.yml)

[Abrir la aplicación](https://samipirela26-creator.github.io/airtek-evaluaciones/) ·
[Documentación](#documentación) ·
[Cambios](CHANGELOG.md)

</div>

![Panel del coordinador](docs/img/panel.webp)

GESTO ayuda a las empresas de fibra óptica a supervisar sus cuadrillas. Los
supervisores evalúan a sus técnicos y registran el trabajo del día desde el
teléfono; los coordinadores ven los resultados reunidos en métricas y reportes.

## Funciones

- **Evaluaciones:** formularios configurables, firma en pantalla, puntaje sobre 10 y exportación a PDF.
- **Bitácora de campo:** actividades con fecha, horas, zona y fotos, con tablero y exportación a CSV.
- **Inventario:** estado de las herramientas y entregas de material por técnico, con reporte de reposición.
- **Métricas:** promedios por supervisor de los últimos 12 meses, para detectar posibles sesgos al evaluar.
- **Administración:** altas por invitación, auditoría, respaldo en JSON y modo "ver como" de solo lectura.

| Métricas del coordinador | Panel del supervisor en el teléfono |
| :---: | :---: |
| <img src="docs/img/metricas.webp" alt="Métricas de gestión de personal" width="560"> | <img src="docs/img/movil.webp" alt="Panel del supervisor en un teléfono" width="200"> |

<sub>Capturas con datos de ejemplo.</sub>

## Roles

| Rol | Qué hace |
| --- | --- |
| **Root** | Administra coordinadores, consulta la auditoría y descarga respaldos. |
| **Coordinador** | Gestiona a sus supervisores, edita los formularios y consulta métricas y reportes. |
| **Supervisor** | Evalúa a sus técnicos, registra la bitácora y lleva el inventario. |
| **Técnico** | Firma su evaluación y puede evaluar a su supervisor mediante un enlace. No necesita cuenta. |

## Tecnología

HTML, CSS y JavaScript (ES Modules) sin paso de compilación. Firebase
Authentication y Firestore como backend, y GitHub Pages como alojamiento.
Los permisos se aplican en [`firestore.rules`](firestore.rules), que tiene sus
propias pruebas contra el emulador.

## Desarrollo

Necesitas **Node.js 20** y Python 3. Las pruebas de reglas requieren además Java 21.

```bash
git clone https://github.com/samipirela26-creator/airtek-evaluaciones.git
```

```bash
cd airtek-evaluaciones && npm ci
```

Para recorrer la app con datos de ejemplo, sin cuenta y sin tocar la base real:

```bash
bash preview/servir.sh
```

Luego abre <http://localhost:5510/preview/index.html>.

| Comando | Para qué sirve |
| --- | --- |
| `npm test` | Pruebas unitarias y de humo, sin red ni Firebase |
| `npm run test:rules` | Pruebas de las reglas de Firestore en el emulador |
| `npm run serve` | Sirve el sitio en `localhost:8080`, conectado al Firebase real |
| `npm run emu` | Deja el emulador de Firestore corriendo |

### Estructura

```text
*.html          Una página por pantalla
js/             Lógica de la aplicación; js/ui/ tiene los componentes compartidos
css/            Estilos, numerados en orden de carga
preview/        Modo de previsualización con datos de ejemplo
tests/          Pruebas unitarias y de humo
tests-reglas/   Pruebas de las reglas de Firestore
specs/          Especificación, plan y tareas de cada funcionalidad
docs/           Documentación del proyecto
```

## Documentación

- [Instalación](docs/instalacion.md): levantar una instancia propia.
- [Operación y mantenimiento](docs/operacion.md): bitácora, inventario, respaldos, fotos y avisos de versión.
- [Reemplazar a un usuario](docs/reemplazar-usuario.md) sin perder su historial.
- [Sistema de diseño](DESIGN.md)
- [Constitución del proyecto](docs/constitution.md) y [guía de desarrollo por especificaciones](docs/sdd-guide.md)
- [Cómo contribuir](CONTRIBUTING.md) y [política de seguridad](SECURITY.md)

## Autor

Creado por **Samuel Pirela**.
