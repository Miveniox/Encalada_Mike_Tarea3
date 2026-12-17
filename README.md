# Semana 2 — Tarea: Pipeline de integración y entrega continua verificable

## Aplicación web Python y variable `MAINTENANCE_MODE`

### Tabla de respuestas HTTP de `/salud`

| Configuración `MAINTENANCE_MODE` | Código HTTP | Estado JSON (`estado`) |
| --- | --- | --- |
| `false` | `200` | `activo` |
| No definida | `200` | `activo` |
| `true` | `503` | `mantenimiento` |



## Pipeline CI/CD en GitHub Actions (`.github/workflows/ci.yml`)

Además de la validación de infraestructura Bicep (`validar_iac`) y el consolidado final (`preparar_artefacto`), el workflow incorpora un disparador `workflow_dispatch` con el parámetro `maintenance_mode` (`false` / `true`) y dos jobs específicos para la aplicación Python:

1. **Job 1 — `tests_y_artefacto` (Tests y artefacto)**:
   - Descarga el repositorio y configura Python 3.12.
   - Instala dependencias si existe `requirements.txt`.
   - Verifica la sintaxis (`compileall`) y ejecuta la suite completa de pruebas (`unittest`).
   - Empaqueta la aplicación comprobada (`app/main.py`, `app/__init__.py`) en `portal-pedidos.tgz` junto con `commit.txt` y `SHA256SUMS`, publicando el artefacto `aplicacion-validada`.
2. **Job 2 — `entrega` (Entrega)**:
   - Depende de `tests_y_artefacto` y descarga exactamente el artefacto `aplicacion-validada` sin volver a compilar ni reempaquetar la aplicación.
   - Verifica la integridad (`SHA256SUMS`), extrae `portal-pedidos.tgz` y levanta el servidor usando el valor seleccionado en `inputs.maintenance_mode`.
   - Consulta `GET /salud`: aprueba únicamente si recibe HTTP `200` con `"estado": "activo"` y falla explícitamente si recibe HTTP `503` o `"estado": "mantenimiento"`.

## ¿Por qué las pruebas unitarias pasan mientras la comprobación de entrega falla?

Las pruebas unitarias aíslan y configuran independientemente `MAINTENANCE_MODE` en cada caso (false, no definida y true), validando que la aplicación se comporte correctamente en los tres escenarios. Por eso el Job 1 (`tests_y_artefacto`) pasa siempre, sin importar el parámetro elegido en `workflow_dispatch`.

En cambio, el Job 2 (`entrega`) simula la verificación de disponibilidad previa a una entrega real aplicando el `MAINTENANCE_MODE` seleccionado en el despliegue. Si se ejecuta con `maintenance_mode=true`, la aplicación responde correctamente según su lógica (`503` / `mantenimiento`), pero falla en la validación del despliegue porque el servicio no está operativo, solo se valida correctamente cuando el servicio está operativo (`200` / `activo`).

## Evidencias de ejecución en GitHub Actions

- **Ejecución 1 (`maintenance_mode = false`, pipeline exitoso):** `https://github.com/Miveniox/Encalada_Mike_Tarea2/actions/runs/49708697443`
- **Ejecución 2 (`maintenance_mode = true`, pruebas unitarias exitosas y entrega fallida):** `https://github.com/Miveniox/Encalada_Mike_Tarea2/actions/runs/49709121153`

