# 📦 Subir Pokeballs a Wallapop — Guía paso a paso

Ahora todo el proceso está automatizado y conectado directamente con **Google Drive**. No necesitas descargar ninguna carpeta a tu ordenador a mano.

---

## ⚡ Flujo Rápido (Recomendado)

Con las credenciales configuradas, todo se reduce a:

```bash
cd /Users/josematez/Desktop/oli3d_web

# 1. Asegúrate de tener la sesión de Wallapop activa (si estás logueado en Chrome):
python3 local/extract_chrome_session.py --pokeballs

# 2. ¡Todo en uno! Sincroniza desde Google Drive y sube las nuevas/vendidas a Wallapop:
python3 local/upload_wallapop.py --pokeballs
```

El script automáticamente:
1. ☁️ **Sincroniza con Google Drive**: Descarga fotos nuevas y lee los `metadata.yaml` actualizando `db/products.json`.
2. 🔍 **Comprueba tu catálogo publicado de Wallapop**: Detecta tanto pokeballs nuevas como las que se hayan **vendido** para volver a subirlas.
3. 🚀 **Sube a Wallapop** únicamente las que no tengan anuncio activo.

---

## 📁 Estructura de la carpeta en Google Drive

En tu Google Drive, la carpeta (por defecto `Pokeballs` o `Pokeballs 4`) debe seguir esta estructura:

```
Pokeballs/
├── 0001 - Bulbasaur/          ← Pokeball individual (NNNN - Nombre)
│   ├── foto1.jpg
│   ├── foto2.jpg
│   └── metadata.yaml          ← Precio de esta pokeball
├── 0025 - Pikachu/
│   ├── foto1.jpg
│   └── metadata.yaml
├── 0016 - Pidgey/             ← Pokeball NUEVA
│   ├── foto1.jpg
│   └── metadata.yaml
├── Masterball/                ← Pokeballs especiales (sin número de Pokédex)
│   ├── foto1.jpg
│   └── metadata.yaml
└── 0000 - Packs/              ← Carpeta de packs
    ├── Eevee/
    │   ├── foto_pack.jpg
    │   └── metadata.yaml
    ├── Mew y Mewtwo/
    │   ├── foto_pack.jpg
    │   └── metadata.yaml
    └── Pidgey, Pidgeotto y Pidgeot/
        ├── foto_pack.jpg
        └── metadata.yaml
```

---

## ✨ El archivo `metadata.yaml`

Cada subcarpeta en Google Drive debe tener un `metadata.yaml` con el precio:

```yaml
# metadata.yaml
price: 8.5
```

- **Si falta `metadata.yaml`**: se usará el precio por defecto (8.5€ para individuales, 17€ para packs).
- **Packs automáticos**: Los nombres de los Pokémon se extraen automáticamente del nombre de la carpeta (ej. `Mew y Mewtwo` o `Pidgey, Pidgeotto y Pidgeot`).
- **Packs especiales**: Si la carpeta no lista los nombres en su título (ej: `Eevee`), especifícalos en el `metadata.yaml`:
  ```yaml
  price: 70.0
  names: Eevee, Vaporeon, Jolteon, Flareon, Espeon, Umbreon, Leafeon, Glaceon, Sylveon
  description: "Pack de 9 pokeballs: todas las evoluciones de Eevee."
  highlighted: true
  ```

---

## 🛠️ Comandos y Opciones Útiles

### 1. Solo sincronizar desde Google Drive (sin subir)
Si solo quieres actualizar la web o el catálogo local sin subir nada a Wallapop:

```bash
python3 local/import_pokeballs_gdrive.py
# O especificando una carpeta concreta:
python3 local/import_pokeballs_gdrive.py --folder "Pokeballs 4"
```

### 2. Subir a Wallapop sin re-sincronizar desde Drive
Si acabas de sincronizar y quieres saltarte el paso de Drive:

```bash
python3 local/upload_wallapop.py --pokeballs --no-import
```

### 3. Modo visual (ver el navegador en acción)
```bash
python3 local/upload_wallapop.py --pokeballs --headed
```

### 4. Saltar comprobación de links (subir directamente las que no tengan link)
```bash
python3 local/upload_wallapop.py --pokeballs --skip-check
```

### 5. Subir una pokeball o pack específico
```bash
python3 local/upload_wallapop.py --id pokeball_0151_mew --headed
```

---

## 🔑 Gestión de Sesiones

### Sesión de Wallapop caducada
Si la sesión de Wallapop caduca:
```bash
# Opción A (rápida si estás logueado en Chrome):
python3 local/extract_chrome_session.py --pokeballs

# Opción B (login manual en ventana de navegador):
python3 local/upload_wallapop.py --login --pokeballs --profile
```

### Sesión de Google Drive
- Las credenciales se configuran una sola vez en `local/credentials.json`.
- El token de sesión se guarda automáticamente en `local/sessions/gdrive_token.json`.

---

## 📂 Archivos clave

| Archivo | Qué hace |
|---------|----------|
| `local/upload_wallapop.py` | Script principal: auto-sincroniza con Drive y sube a Wallapop |
| `local/import_pokeballs_gdrive.py` | Conexión con Google Drive API para importar productos e imágenes |
| `local/import_pokeballs.py` | Importador alternativo desde carpeta descargada localmente |
| `local/extract_chrome_session.py` | Extrae cookies de Wallapop desde Chrome |
| `db/products.json` | Base de datos principal de todos los productos |
| `local/sessions/` | Sesiones guardadas de Wallapop y Google Drive (gitignored) |
