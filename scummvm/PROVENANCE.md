# Core ScummVM de Moai — procedencia (GPL-2.0-or-later)

Desde `moai-1` el core lo compila Moai. Versión actual: `moai-2` (antes era el nightly del buildbot de libretro).

- **Fuente:** https://github.com/libretro/scummvm, commit `9ca9983545`, más `moai-patches.patch` (esta carpeta; incluye el de `moai-1`).
- **Qué arregla el parche:** abrir un segundo juego en el mismo proceso. Antes la segunda carga sumaba otro target a la línea de comando (`exit(1)` por "Stray argument") y el gestor de audio de CD quedaba apuntando al mezclador borrado (crash con música de CD).
- **Qué suma `moai-2`:** guarda la partida automática al salir; `resume_autosave=true` en el ini carga esa partida al abrir (cada motor sabe su slot); `gui_hide_return_to_launcher=true` oculta "Return to Launcher" en el menú de ScummVM.
- **Build:** NDK r28.2.13676358, desde `backends/platform/libretro/jni`:
  `ndk-build -j10 APP_ABI=<abi> LITE=1 NO_WIP=1` (un ABI por vez: ndk-build borra los otros de `libs/`).
  `LITE=1` incluye solo los motores de `lite_engines.list` (SCUMM, Sky, Drascula, Lure, Queen, Sword1/2…).
- **Binarios:** Release `scummvm-moai-2`; los sha256 están en `manifest.json` (`plugins.scummvm.sha256`).
