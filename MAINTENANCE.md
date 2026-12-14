# Estado del mantenimiento (`serverless-plugin-canary-deployments`)

## Estado actual

Este repositorio es la continuación mantenida de [`davidgf/serverless-plugin-canary-deployments`](https://github.com/davidgf/serverless-plugin-canary-deployments), manteniendo íntegro el historial de commits y etiquetas del proyecto original.

- **Última versión publicada en npm:** `0.8.0` ([ver paquete en npm](https://www.npmjs.com/package/serverless-plugin-canary-deployments))
- **Tracker activo de incidencias:** [GitHub Issues](https://github.com/jonny92384543/serverless-plugin-canary-deployments/issues)

## Qué se mantiene

- **Compatibilidad con Serverless Framework v4** (y retrocompatibilidad con configuraciones existentes de `deploymentSettings`).
- **Correcciones de errores y seguridad** en la generación de recursos de CloudFormation para AWS Lambda y AWS CodeDeploy.
- **Gestión de eventos y hooks existentes** (`preTrafficHook`, `postTrafficHook`, alarmas de CloudWatch y triggers de CodeDeploy).
- **Atención de incidencias y pull requests** de la comunidad en este repositorio.
- **Documentación** de uso, compatibilidad y migración.

## Qué no se mantiene

- **Proveedores distintos de AWS:** el plugin está centrado exclusivamente en AWS Lambda + AWS CodeDeploy.
- **Cambios incompatibles sin transición:** no se prevén cambios que rompan el esquema actual de configuración en `serverless.yml` sin una ruta clara de migración.
- **Nuevos tipos de eventos o integraciones experimentales** que no cuenten con pruebas verificables o casos de uso estables.
