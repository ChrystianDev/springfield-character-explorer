# Changelog

Todos los cambios relevantes de **Springfield Character Explorer** se documentan en este fichero.

El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y el proyecto usa [Versionado Semántico](https://semver.org/lang/es/).

> **Nota de publicación:** la ficha de Google Play usa el paquete `com.mobilitydevai.sce.dev.release`,
> por lo que las versiones de tienda se generan con la variante **`devRelease`**.
> El `versionCode` nunca debe bajar (ver comentario en `app/build.gradle.kts` sobre Remote Config).

## [Unreleased]

## [1.2.0] - 2026-12-06

`versionCode` 11 · `versionName` 1.2.0-demo

### Añadido
- Lista de temporadas y capítulos en la pantalla de episodios; al elegir una temporada se carga en el carrusel y se anima hasta el capítulo seleccionado.
- Bottom sheet **"Leer más"** con la sinopsis completa del episodio.
- Actualización forzada mediante Firebase Remote Config (`min_version_code`) y Google Play In-App Updates.
- Persistencia local de los "me gusta".
- Interceptor de logs de OkHttp para las peticiones HTTP en builds de debug.
- Imagen de donut en los huecos vacíos del carrusel.

### Cambiado
- Carga automática de personajes en el carrusel.
- Altura fija para los personajes del carrusel.
- README ampliado con instrucciones y documentación del proyecto.

### Eliminado
- Inicio de sesión de usuarios (Firebase Auth en la interfaz).
- Botón "no me gusta".
- Implementación de notificaciones push FCM, que no se usaba.

### Corregido
- El carrusel de episodios se centra en el capítulo seleccionado al pulsar su chip.
- Crash `IndexOutOfBounds` al tomar el placeholder de carga como elemento seleccionado del carrusel.
- Centrado del elemento seleccionado en el carrusel.
- La app ya no se cierra al pulsar "atrás" en la pantalla de inicio.
- Edge-to-edge en la pantalla principal.

### Notas internas
- Los bundles 6–10 (1.2.0-demo) se subieron a Play sin commitear el cambio de versión; por eso el `versionCode` pasa de 5 a 11.

## [1.1.0] - 2025-12-02

`versionCode` 4 y 5 · `versionName` 1.1.0-demo · primera subida a **producción**

### Añadido
- Pantalla de **Episodios** (OkHttp) con carga incremental al llegar al final de la lista.
- Firebase: Firestore, Auth, Analytics y Crashlytics.
- Notificaciones push (FCM) y guía de depuración `FCM_DEBUG_GUIDE.md`.
- Botones para simular errores y crashes (pruebas de Crashlytics).

### Cambiado
- Orden de las páginas del `HorizontalPager`: Inicio, Ubicaciones, Episodios, Favoritos.
- Diseño de las tarjetas de episodio (título, temporada, fecha y colores).

### Corregido
- Solo se puede marcar "me gusta" o "no me gusta" en una imagen, no ambos.
- Centrado del elemento al desplazarse por la lista de episodios.

## [1.0.0] - 2025-11-04

Versiones de **prueba cerrada** (`versionCode` 1–3).

### Añadido
- Carrusel de personajes, pantalla de detalle de personaje y navegación.
- Pantalla de Ubicaciones con "me gusta" y carga de más elementos al hacer scroll.
- Favoritos con base de datos local Room, Snackbar al añadir/quitar y animación al borrar.
- Modo oscuro y tema para la barra de estado.
- Text-to-speech para el carrusel y las frases de los personajes.
- Icono de la app y orientación solo vertical.
- Flavors `dev`, `qa`, `prod` y build types `debug`, `release`, `staging`.
- Tests unitarios (MockK) de use cases y ViewModels, y cobertura con JaCoCo.
- Traducciones de la pantalla de detalle.

### Cambiado
- Nombre de la app de *SimpsonsInfo* a *Springfield CE* y paquete a `com.mobilitydevai.sce`.
- Eliminadas librerías sin uso (MediaPlayer, entre otras).

### Corregido
- Crash al navegar de la pantalla de personajes a Favoritos.
- Retrasos añadidos para evitar fallos durante la carga.

[Unreleased]: https://gitlab.com/android-apps9344722/springfield-character-explorer/-/compare/v1.2.0...main
[1.2.0]: https://gitlab.com/android-apps9344722/springfield-character-explorer/-/compare/5603118...v1.2.0
[1.1.0]: https://gitlab.com/android-apps9344722/springfield-character-explorer/-/commits/main
[1.0.0]: https://gitlab.com/android-apps9344722/springfield-character-explorer/-/commits/main
