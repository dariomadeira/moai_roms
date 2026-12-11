# Core ScummVM de Moai — procedencia (GPL-2.0-or-later)

Desde `moai-1` el core lo compila Moai (antes era el nightly del buildbot de libretro).

- **Fuente:** https://github.com/libretro/scummvm, commit `9ca9983545`, más `moai-reload-fixes.patch` (esta carpeta).
- **Qué arregla el parche:** abrir un segundo juego en el mismo proceso. Antes la segunda carga sumaba otro target a la línea de comando (`exit(1)` por "Stray argument") y el gestor de audio de CD quedaba apuntando al mezclador borrado (crash con música de CD).
- **Build:** NDK r28.2.13676358, desde `backends/platform/libretro/jni`:
  `ndk-build -j10 APP_ABI=<abi> LITE=1 NO_WIP=1` (un ABI por vez: ndk-build borra los otros de `libs/`).
  `LITE=1` incluye solo los motores de `lite_engines.list` (SCUMM, Sky, Drascula, Lure, Queen, Sword1/2…).
- **Binarios:** Release `scummvm-moai-1`; los sha256 están en `manifest.json` (`plugins.scummvm.sha256`).
