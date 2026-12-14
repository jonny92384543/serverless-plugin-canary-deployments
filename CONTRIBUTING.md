# Guía de contribución (`CONTRIBUTING.md`)

¡Gracias por colaborar con el mantenimiento de `serverless-plugin-canary-deployments`!

## Cómo proponer cambios

1. Para errores o propuestas, abre primero un issue en [este tracker](https://github.com/jonny92384543/serverless-plugin-canary-deployments/issues) para coordinar el alcance.
2. Haz un fork del repositorio, crea una rama desde `master` y abre un Pull Request contra `master`.

## Reglas básicas

- **Sin cambio de nombre ni scope:** No cambies el nombre del paquete (`serverless-plugin-canary-deployments`) ni añadas un scope en `package.json`; se debe conservar la compatibilidad directa de imports.
- **Pruebas obligatorias:** Todo Pull Request con cambios de código debe incluir tests que cubran la corrección o el comportamiento esperado y pasar `npm test`.
- **Mensajes de commit:** Sigue el formato **Conventional Commits** (por ejemplo: `fix: ...`, `docs: ...`, `test: ...`, `chore: ...`).
