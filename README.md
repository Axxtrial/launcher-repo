# Kirklands — RPG Edition (Repositorio de Actualizaciones del Launcher)

Este repositorio ligero (< 1 MB) sirve como fuente de actualizaciones automáticas para **KirklandsLauncher.exe**.

- `pack-index.json`: índice oficial de versión, NeoForge (`21.1.268`), los 118 mods descargados directamente desde el CDN de Modrinth (verificados por SHA-1/SHA-256), `kirklands_core-1.0.0.jar` y archivos de configuración (`overrides`).
- `files/mods/`: contiene únicamente el mod propio `kirklands_core-1.0.0.jar`.
- `files/overrides/`: contiene `servers.dat` y configuraciones base del cliente.

## Cómo publicarlo en GitHub (una sola vez)
1. Crea un repositorio **público** en GitHub (por ejemplo `kirklands-launcher-repo`).
2. Dentro de esta carpeta `launcher-repo/`, ejecuta:
   ```powershell
   git init
   git branch -M main
   git add .
   git commit -m "Kirklands RPG Edition 1.0.0"
   git remote add origin https://github.com/<TU_USUARIO>/<TU_REPO>.git
   git push -u origin main
   ```
3. Tu URL de índice quedará en:
   `https://raw.githubusercontent.com/<TU_USUARIO>/<TU_REPO>/main/pack-index.json`
4. Configura esa URL por defecto dentro de `KirklandsLauncher.exe` (y recompila el `.exe`) ejecutando desde la raíz del proyecto:
   ```powershell
   python modpack\publish_launcher_repo.py --repo-url https://raw.githubusercontent.com/<TU_USUARIO>/<TU_REPO>/main/pack-index.json --sync-embedded --build-exe
   ```
