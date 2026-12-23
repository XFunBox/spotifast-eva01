# Validación

La ventana principal en Ubuntu/KDE cargó la paleta EVA-01 y su caché RGBA real; se comprobó la biblioteca en español y el visualizador. La skin tiene 17 hojas BMP con dimensiones idénticas a las del skin integrado de Spotifast, ZIP íntegro y 24 colores de visualizador.

Las pruebas automatizadas Linux cubren conservación de ajustes ajenos, restauración sin deshacer cambios posteriores, reinstalación y cambio de tema, ausencia de escrituras en simulación, rechazo de ajustes inválidos, descarga con hash incorrecto sin cambiar el perfil, copias de recursos homónimos y rutas XDG/con espacios.

La CI ejecuta pruebas en Ubuntu 24.04 y Windows PowerShell 5.1. También instala con descarga real verificada en perfiles temporales y ejecuta `spotifast --version`. El resultado y logs se consultan en la pestaña Actions del repositorio.

Las pruebas no inician sesión en Spotify ni reproducen audio. La reproducción completa y el render del modo compacto en una sesión autenticada Windows no se han comprobado. No se ha compilado el código Rust vendorizado, pues no se ha modificado y el despliegue utiliza los binarios oficiales.

Verificación inicial del instalador Linux (0.13.0): ocho regresiones aprobadas y despliegue real aislado con descarga oficial, hash correcto y acceso validado por `desktop-file-validate`. Windows se verifica en el runner de Actions.

Actualización del 16/10/2026: binario oficial 0.13.3 verificado por SHA256 e instalado en EVA-01 Audio y en el motor extraído de Nightshift. Ambos informan `spotifast 0.13.3`; la configuración permanece idéntica durante la sustitución y se conserva copia de la versión anterior. La consulta local del reproductor funciona después del reinicio. Los 333 archivos del snapshot coinciden con el árbol Git oficial del commit registrado en `eva/release-lock.json`.

Las 15 regresiones locales pasan: ocho del instalador Linux y siete de Nightshift, incluyendo protocolo de estado, comandos serializados, cierre y sliders con teclado. La CI incorpora estas últimas con Qt en modo offscreen. Nightshift se ha abierto en la sesión KDE real; no se automatizan órdenes de reproducción sobre la cuenta personal.


## Actualización 0.14.2 — 28/10/2026

El snapshot de 353 archivos coincide con los blobs y modos del árbol Git oficial `3bc6bb48e2f83e63780e2b0f10b40bda17c5eed5` (v0.14.2). Los cuatro hashes de Linux y Windows x86_64/ARM64 en release-lock.json coinciden con checksums.txt y los digests de la release oficial. Los recursos EVA, los instaladores y el código de Nightshift se conservan.

Ocho regresiones del instalador Linux y siete de Nightshift correctas; Bash y revisión de espacios correctos. La CI verifica Windows PowerShell 5.1 y el binario Windows x86_64 además de Linux. Consultar Actions para el resultado del commit publicado. No se recompila ni modifica el motor Rust oficial incluido.

En KDE real, AppImage y runtime Nightshift 0.14.2 comprobados, con arranque real del reproductor, CLI local y MPRIS. Preferencias y recursos anteriores conservados, sin reproducir música durante la prueba. No se ha probado audio autenticado Windows ni hardware ARM64.

La primera comprobación de 0.14.2 en CI detectó que faltaba libpipewire en el runner Linux, nueva dependencia oficial desde 0.14.0. Se añadió `libpipewire-0.3-0t64` a la preparación de CI y a los requisitos Ubuntu del README; se mantiene la comprobación real de arranque. Windows completó instalación y comprobación de versión.


## Actualización 0.17.1 — 04/11/2026

Snapshot de 438 archivos contrastado por blobs y modos con el commit oficial `d22e8185e0baadbbd4d0262023f74d30b493c6e4`. Los cuatro hashes del manifiesto Linux/Windows coinciden con checksums.txt y los digests de GitHub. Skin EVA regenerada desde la base actual: 17 hojas BMP, incluidas gen.bmp y genex.bmp para las ventanas genéricas. Paletas, iconos y vista previa conservados.

Las ocho regresiones Linux y siete de Nightshift verifican preferencias, restauración, recursos, dimensiones de sprites y protocolo. La CI instala y comprueba la versión oficial en Linux y Windows; el resultado del commit se consulta en Actions. No se recompila el motor Rust ni se prueba audio autenticado Windows o hardware ARM.

En KDE, AppImage y runtime Nightshift responden 0.17.1; arranque real, MPRIS y lectura de estado con el parser Nightshift comprobados. Preferencias previas sin cambios y reproducción recuperada tras el reinicio. Instalación Linux aislada con el AppImage verificado y acceso desktop válidos. `git diff --check` solo señala dos espacios finales ya presentes en documentación upstream; el snapshot se conserva idéntico al oficial.


## Actualización 0.17.2 — 18/11/2026

Snapshot oficial completo de 444 archivos, contrastado por blobs y modos, del commit `aae7452b55a739a88f58b26e149bec8f3e52c556`, sin cambios al motor. Los cuatro hashes del manifiesto Linux/Windows se contrastan con checksums.txt y los digests de GitHub. Temas, skin de 17 hojas, iconos, instaladores y código Nightshift conservados.

Las ocho regresiones Linux y siete de Nightshift pasan. La instalación Linux aislada con ruta con espacios confirma `spotifast 0.17.2` y acceso desktop válido. La CI comprueba instalación y versión Linux/Windows; su resultado del commit se consulta en Actions. Sin compilación del motor Rust, audio autenticado Windows ni hardware ARM64.

En KDE se comprobó 0.17.2 en AppImage y runtime, arranque, MPRIS y parser Nightshift; reproducción recuperada y recursos EVA idénticos. Se conservó la preferencia de actualizaciones automáticas desactivadas tras la migración del campo, que Spotifast activa por defecto.


## Actualización 0.17.3 — 02/12/2026

Los 449 archivos y modos de `upstream/` coinciden con el árbol oficial `4510aef66627952600a66d7f80cf434c5ec329a8`. Las cuatro descargas Linux/Windows se fijaron con los SHA-256 de GitHub, cotejados con checksums.txt.

En KDE se comprobó la actualización del AppImage y del runtime de Nightshift. La pista avanzó por MPRIS con salida de audio en PipeWire, el parser de Nightshift leyó la pista en curso y Coucou volvió a seleccionar Spotifast. Se conservaron temas, skin y preferencias. La CI verifica la instalación y versión en Linux y Windows x86_64.

## Actualización 0.18.0 — 23/12/2026

Los 465 archivos y modos de `upstream/` coinciden con el árbol oficial `fbda30df6d7420b8bb07d1541c69455cc2005bdd`. El manifiesto fija las cuatro descargas Linux y Windows con sumas cotejadas entre `checksums.txt` y la API de GitHub.

Pasaron las 15 pruebas locales de instalación, restauración y Nightshift. Un perfil Linux aislado con espacios en la ruta confirmó la instalación del tema y la skin, la validez del acceso de escritorio y el arranque del binario oficial x86_64 con `--version`.
