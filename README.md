# Eternia Launcher Binaries

Repositorio público de binarios del launcher.

Este repo se usa para publicar releases del `.exe` para auto-actualización.

## Flujo recomendado

1. Compilar nueva versión del launcher (`.exe`).
2. Crear un Release en GitHub con tag (por ejemplo `v1.0.0`).
3. Subir el `.exe` como asset del release.
4. El launcher instalado detecta el nuevo tag y se actualiza automáticamente.

## Asset esperado

- Archivo con extensión `.exe` en el release.

## Configuración del launcher

En `data/runtime_config.json` o en config remota:

```json
{
  "launcher_repo": "Androidx12/TU_REPO_DE_BINARIOS",
  "launcher_asset_extension": ".exe"
}
```
