# Guía: Subir a GitHub y activar GitHub Pages

## PASO 1: Renombrar el archivo HTML
Renombra `wms-intelligence.html` a `index.html` (GitHub Pages necesita este nombre para servir la página automáticamente)

## PASO 2: Inicializar Git en tu proyecto
Abre PowerShell en la carpeta del proyecto y ejecuta:

```powershell
cd "c:\Workspaces\VSCode\WMSIntelligence\v1"
git init
git add .
git commit -m "Initial commit: WMS Intelligence project"
```

## PASO 3: Crear un repositorio en GitHub

1. Ve a https://github.com/new
2. Nombre del repositorio: `wms-intelligence` (o el que prefieras)
3. Descripción (opcional): "WMS Intelligence — Competitive Landscape"
4. Elige públic (necesario para GitHub Pages)
5. NO inicialices con README, .gitignore ni licencia (ya los tenemos)
6. Clic en "Create repository"

## PASO 4: Conectar tu repositorio local con GitHub

En PowerShell, en la carpeta del proyecto, ejecuta:

```powershell
git remote add origin https://github.com/TU_USUARIO/wms-intelligence.git
git branch -M main
git push -u origin main
```

Reemplaza `TU_USUARIO` con tu nombre de usuario de GitHub.

## PASO 5: Activar GitHub Pages

1. En GitHub, ve a tu repositorio
2. Abre Settings (Configuración)
3. En el menú izquierdo, ve a Pages
4. En "Build and deployment":
   - Source: Selecciona "Deploy from a branch"
   - Branch: Selecciona "main" y "/ (root)"
5. Haz clic en Save

## PASO 6: ¡Listo!

Tu sitio estará disponible en: `https://TU_USUARIO.github.io/wms-intelligence`

Puede tardar 1-2 minutos en estar disponible.

---

## Alternativa: Usar GitHub CLI (si tienes instalado)

Si tienes GitHub CLI instalado, puedes hacerlo todo así:

```powershell
# Acomódate en la carpeta
cd "c:\Workspaces\VSCode\WMSIntelligence\v1"

# Crear el repo directamente en GitHub
gh repo create wms-intelligence --public --source=. --remote=origin --push

# Habilitar Pages (rama main, carpeta root)
gh repo edit --enable-issues --enable-projects --enable-wiki
```

## Archivos a ignorar

Ya tenemos un `.gitignore` configurado que excluye:
- Archivos ZIP y comprimidos
- Carpetas .vscode
- Archivos de entorno

Así que los `.zip` que ves en la carpeta no se subirán a GitHub. ✓
