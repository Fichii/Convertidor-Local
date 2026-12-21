<p align="center">
  <img src="assets/logo.png" alt="FluxConvert Logo" width="108" />
</p>

<h1 align="center">FluxConvert</h1>

<p align="center">
  <strong>Universal offline converter for Windows &amp; macOS — Documents, PDF, OCR, Video, Audio, Photos &amp; Vectors.</strong><br/>
  100% local · Zero cloud uploads · Hardware accelerated · Dark Studio UI
</p>

<p align="center">
  <a href="https://github.com/Fichii/Convertidor-Local/releases/latest"><strong>⬇️ Descargar Última Versión (Windows &amp; macOS)</strong></a>
</p>

---

## ⬇️ Descarga directa

> **Importante:** No utilices el botón verde `Code → Download ZIP` (eso solo descarga archivos del repositorio).  
> Descargá el paquete listo para usar desde **Releases → Assets**:

### 👉 [Descargar FluxConvert (Releases)](https://github.com/Fichii/Convertidor-Local/releases/latest)

* **🪟 Windows (10 / 11 64-bit):** `FluxConvert_Windows_vX.X.X.zip` — portable, incluye todos los motores (`FFmpeg` + `ImageMagick` + `FluxConvert.exe`).
* **🍎 macOS (Apple Silicon M1/M2/M3/M4 e Intel):** `FluxConvert_macOS_vX.X.X.zip` — incluye `FluxConvert.app` y el instalador nativo automático.

---

## 🛠️ Formatos y herramientas incluidas

| Categoría | Formatos de entrada | Formatos de salida |
|---|---|---|
| **📄 PDF y OCR** | `.pdf`, `.jpg`, `.png`, `.heic`, `.webp`, `.tiff` | **JPG / PNG** (por página), **Word editable (`.docx`)**, **`.txt`** |
| **📊 Office** | `.xlsx`, `.xls`, `.csv`, `.docx`, `.doc`, `.rtf`, `.pptx`, `.ppt` | **PDF**, **JPG**, **PNG** |
| **📑 Imágenes a Documentos** | `.jpg`, `.png`, `.heic`, `.heif`, `.avif`, `.webp`, `.svg` | **PDF** (unido o individual), **Word A4 (`.docx`)** |
| **🎬 Video** | `.m2ts`, `.mts`, `.ts`, `.mkv`, `.avi`, `.mov`, `.webm`, `.wmv`, `.flv`, `.gif` | **MP4** (Remux sin pérdida, GPU o CPU), **GIF**, **MP3 / WAV** |
| **🎵 Audio (y `.mp4`)** | `.m4a`, `.mp4`, `.ogg`, `.opus`, `.wav`, `.flac`, `.aac`, `.wma`, `.mp3` | **MP3** (320k / V0 / 192k), **WAV**, **FLAC**, **M4A**, **OGG** |
| **🖼️ Fotos y Vectores** | `.heic`, `.heif`, `.avif`, `.webp`, `.svg`, `.png`, `.jpg`, `.ico`, `.bmp`, `.tiff`, `.psd`, RAW (`.dng`, `.cr2`, `.nef`, `.arw`) | **JPG**, **PNG**, **WEBP**, **AVIF**, **ICO**, **BMP**, **PDF** |
| **🧩 Presets JSON** | Extensible vía `herramientas.json` (Video WhatsApp, WAV directo, Quitar Audio, Fotos 1080p, OGG) | Cualquier receta FFmpeg / ImageMagick sin recompilar |

---

## 🚀 Instalación rápida

### 🪟 Windows (10 / 11 64-bit)
1. Descargá `FluxConvert_Windows_vX.X.X.zip` desde **Releases** y descomprimilo.
2. Ejecutá **`FluxConvert.exe`** *(también podés arrastrar archivos directamente sobre el ícono del `.exe`)*.
3. *(Opcional)* Ejecutá **`Crear_Accesos_En_Escritorio.bat`** para crear el acceso directo en tu Escritorio.

### 🍎 macOS (Apple Silicon M1/M2/M3/M4 e Intel)
1. Descargá `FluxConvert_macOS_vX.X.X.zip` desde **Releases** y descomprimilo.
2. **Primera configuración (1 sola vez):**
   * Hacé **Clic derecho → Abrir** sobre **`Instalar_en_Mac.command`**.
   * *(Si macOS muestra el aviso de Gatekeeper, entrá en **Configuración del Sistema → Privacidad y Seguridad → Abrir de todas formas**, o ejecutá en Terminal: `xattr -cr ~/Downloads/FluxConvert-macOS`)*.
   * Detecta automáticamente si tu Mac es **Apple Silicon (`arm64`)** o **Intel (`x86_64`)**, instala `ffmpeg` e `ImageMagick` nativos con Homebrew (y opcionalmente LibreOffice para Excel/Word/PPT) y compila el motor nativo **Apple Vision OCR + PDFKit**.
3. **Uso diario:** Doble clic en **`FluxConvert.app`** *(o `Abrir_FluxConvert.command`)*.

---

## ⚡ Optimización de hardware (Windows y macOS)

### 🪟 Windows
* **Remux instantáneo sin pérdida (0% CPU):** En `.m2ts`, `.mkv` y `.mov` con pista H.264/H.265, copia el video intacto y solo convierte el audio a AAC en segundos.
* **Aceleración GPU Nvidia (`NVENC`):** En equipos con GeForce GTX/RTX, activá **`MP4 GPU Nvidia (NVENC)`** para codificar video por hardware dedicado.
* **WinRT PDF & OCR nativos:** Renderiza PDFs y extrae texto en español (`es-ES`) usando las APIs nativas de Windows sin instalar Ghostscript.
* **Microsoft Office local:** Exporta planillas Excel, documentos Word y PowerPoint conservando tablas, fórmulas y tipografías exactas.

### 🍎 macOS (Apple Silicon e Intel)
* **Arquitectura 100% nativa (sin Rosetta):** Detecta `/opt/homebrew` (`arm64` en M1/M2/M3/M4) vs `/usr/local` (`x86_64` en Intel) para ejecutar siempre binarios nativos.
* **Apple VideoToolbox GPU:** En **Apple Silicon** aprovecha el **Media Engine** dedicado para codificar MP4 hasta 10x más rápido y en silencio; en **Mac Intel** utiliza **Intel Quick Sync Video**.
* **Apple Vision OCR (Neural Engine) + Apple PDFKit:** `mac_native.swift` se compila con `swiftc -O` nativo para tu chip, aprovechando el **Neural Engine** en Apple Silicon para escanear fotos y PDFs en español e inglés.
* **Modo Turbo Multi-núcleo:** Detecta núcleos de rendimiento (`hw.perflevel0.physicalcpu`) vía `sysctl` para procesar lotes grandes en paralelo.
* **Selector directo de Finder:** Al agregar videos pesados con **📂 Finder**, convierte directamente desde el disco sin duplicar archivos temporales.

---

## 🔄 Auto-Updater y Presets sin compilar (`herramientas.json`)

* **Nuevos formatos sin compilar:** Editá `herramientas.json` desde el botón **`🔄 vX.X.X`** de la barra superior y tocá **`↻ Recargar recetas ahora`**.
* **Actualizaciones automáticas:** Al publicar un nuevo Release en GitHub:
  * Solo `herramientas.json` → actualiza todas las PCs y Macs en caliente sin reiniciar.
  * `FluxConvert.exe` / `FluxConvert_macOS_vX.X.X.zip` → descarga y aplica la actualización automáticamente.
