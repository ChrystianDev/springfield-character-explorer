# Springfield Character Explorer

App Android (Jetpack Compose) para explorar personajes, ubicaciones y episodios de Los Simpson,
con datos de [The Simpsons API](https://thesimpsonsapi.com).

| | |
|---|---|
| Versión | `1.2.0-demo` (`psVersionCode = 11`, `psVersionName = "1.2.0"` en `app/build.gradle.kts`) |
| SDK | minSdk 24 · targetSdk 36 · compileSdk 36 |
| Package base | `com.mobilitydevai.sce` |
| Package en Google Play | `com.mobilitydevai.sce.dev.release` (variante **`devRelease`**, ver [Publicar una versión](#publicar-una-versión)) |
| Historial de cambios | [`CHANGELOG.md`](CHANGELOG.md) |

---

## Funcionalidades

### Navegación

- `MainPager`: `HorizontalPager` con 4 pestañas (Personajes, Ubicaciones, Episodios, Favoritos)
  y una barra de botones inferior (`IOSStyleSegmentedControl`).
- Pantalla edge-to-edge.
- El botón atrás (botón o gesto) **nunca cierra la app**: en otra pestaña vuelve a Personajes;
  en Personajes no hace nada.

### Personajes (`view/simpsons`)

- Carrusel de personajes con **carga automática** de la siguiente página al llegar al final.
- El ítem seleccionado queda **centrado**.
- Los huecos de los extremos del carrusel muestran una dona (`Modifier.carouselEdgeDonuts`,
  `drawable/simpsons_donut.png`).
- Al desplazarse, cada personaje reproduce una de sus frases con **Text-to-Speech**
  (`view/core/components/RememberTextToSpeech.kt`); botón para silenciar/activar el sonido.
- Cambio de tema claro/oscuro.
- Detalle del personaje (`view/detail/CharacterScreen.kt`): lectura en voz alta (Text-to-Speech)
  y añadir/quitar de favoritos.

### Ubicaciones (`view/location`)

- Lista paginada de ubicaciones con un botón **"Me gusta"** y el contador total compartido por
  todos los usuarios, guardado en Firestore (ver [Firestore: modelo de datos](#firestore-modelo-de-datos)).
- Desde la 1.2.0 ya no existe el botón "No me gusta".

### Episodios (`view/episode`)

- Carrusel con los episodios de la **temporada seleccionada**. Cada card muestra imagen, sinopsis
  recortada, `Chapter n / Season n` y fecha de emisión; el título del episodio centrado aparece arriba.
- **Read more** en cada card abre un `ModalBottomSheet` con la **sinopsis completa** del episodio.
- Debajo, dos filas (`LazyRow`) con chips `OutlinedLabel`:
  - **Temporadas**: `Season 01` … `Season 35`.
  - **Capítulos** de la temporada seleccionada: `Chapter 01` … `Chapter n`.
  - El chip seleccionado es sólido (fondo `YellowDarkDev`, texto `DarkBackground`); el resto, solo borde.
- Pulsar una **temporada**: se muestra el loading de la app (`CustomHomerLoading`) sobre el carrusel
  y se carga desde su primer capítulo. El loading es un retardo de `SEASON_LOADING_MILLIS` (600 ms):
  los episodios ya están en memoria.
- Pulsar un **capítulo**: el carrusel se desliza desde el ítem actual hasta ese capítulo
  (`animateScrollBy` con `tween`, 300 ms + 120 ms por ítem, máximo 1,5 s).
- Mover el carrusel a mano cambia el capítulo seleccionado, y la fila de capítulos se desplaza
  lo justo para que el chip seleccionado **siempre quede a la vista**.

### Favoritos (`view/favorite`)

- Personajes guardados en local con **Room** (`FavouriteCharacter.db`).

### Actualización forzada

- Pantalla de bloqueo si la versión instalada es menor que la mínima configurada en Remote Config
  (ver [Remote Config: actualización forzada](#remote-config-actualización-forzada)).

---

## The Simpsons API

`BASE_URL` = `https://thesimpsonsapi.com/api/` (prod y dev).
Imágenes: `https://cdn.thesimpsonsapi.com/500` y `/200` (`config/Constants.kt`).

| Endpoint | Cliente | Paginación |
|---|---|---|
| `characters` | Retrofit (`SimpsonsClient`) | 20 por página, 60 páginas |
| `locations` | Retrofit (`SimpsonsClient`) | Paginado |
| `episodes` | OkHttp + Gson (`EpisodesOkHttpClient`) | 20 por página, 39 páginas (768 episodios) |

### Episodios y temporadas

- La API **no tiene endpoint de temporadas ni filtro por temporada** (`?season=` se ignora).
- `EpisodesRepositoryImpl.fetchSeasons()` pide la página 1, lee `pages` y descarga el resto
  **en paralelo**; después agrupa los episodios por `season` (`SeasonEntity(number, episodes)`).
- Si falla **cualquier** página devuelve `null` y no se muestran temporadas (unos conteos
  incompletos serían incorrectos).
- `episode_number` es **global** (no se reinicia en cada temporada): el número de capítulo que
  muestra la app es la posición del episodio dentro de su temporada (`index + 1`).

---

## Arquitectura

```
com.mobilitydevai.sce
├── view/        Pantallas Compose + ViewModels (MVVM, StateFlow)
├── domain/      entity/, repository/ (interfaces), usecase/
├── data/        network/, response/ (DTO + toDomain), repository/ (local Room, remote Firebase), di/
├── update/      Actualización forzada (Remote Config + In-App Updates)
├── analytics/, config/, ui/theme/
```

- Inyección de dependencias con **Hilt** (`data/di/DataModule.kt`).
- Flujo: `Screen` → `ViewModel` → `UseCase` → `Repository` (interfaz en `domain`, implementación en `data`).

### Stack

| Área | Librerías |
|---|---|
| UI | Jetpack Compose (BOM), Navigation Compose, Coil 3, Lottie, Accompanist SystemUiController |
| DI | Hilt |
| Red | Retrofit + Gson, OkHttp (+ `HttpLoggingInterceptor` solo en builds de debug) |
| Persistencia | Room, DataStore Preferences |
| Firebase | Auth (anónima), Firestore, Remote Config, Crashlytics, Analytics |
| Google Play | In-App Updates |
| Tests | JUnit, MockK, kotlinx-coroutines-test, Espresso, JaCoCo (cobertura) |
| Build | AGP 8.13, Gradle 8.13, Kotlin 2.2, Compose BOM 2025.09 |

---

## Compilar y ejecutar

**Requisito: JDK 17–21.** Gradle 8.13 falla con JDK 25 (error que solo muestra `25.0.1`).
En Android Studio: *Settings → Build Tools → Gradle → Gradle JDK* = JBR 21 (o pulsar "Use JVM 21"
si aparece el aviso al sincronizar). Desde terminal, usar el JBR de Android Studio:

```bash
export JAVA_HOME="/Applications/Android Studio.app/Contents/jbr/Contents/Home"
```

### Flavors y build types

| Flavor | `applicationIdSuffix` | `versionNameSuffix` | `BASE_URL` |
|---|---|---|---|
| `prod` | — | `-demo.prod` | `https://thesimpsonsapi.com/api/` |
| `qa` | `.qa` | `-demo.qa` | `https://qa.thesimpsonsapi.com/api/` |
| `dev` | `.dev` | `-demo` | `https://thesimpsonsapi.com/api/` |

| Build type | `applicationIdSuffix` | Notas |
|---|---|---|
| `debug` | `.debug` | Depurable, cobertura de tests activada |
| `release` | `.release` | R8/minify activado, subida del mapping a Crashlytics desactivada |
| `staging` | `.debugStaging` | Copia de `debug` |

Ejemplos: `devDebug` → `com.mobilitydevai.sce.dev.debug` · `devRelease` → `com.mobilitydevai.sce.dev.release`.

```bash
./gradlew :app:installDevDebug          # instalar en el dispositivo/emulador
./gradlew :app:compileDevDebugKotlin    # solo compilar
./gradlew :app:testDevDebugUnitTest     # tests unitarios
./gradlew :app:coverage                 # tests + informe JaCoCo (app/build/reports/coverage/…)
```

---

## Publicar una versión

> ⚠️ La ficha de Google Play se creó con el paquete **`com.mobilitydevai.sce.dev.release`**, así que
> el bundle que se sube a Play es siempre la variante **`devRelease`**. `prodRelease` genera
> `com.mobilitydevai.sce.release` y Play lo rechaza. El paquete de una ficha no se puede cambiar.

### Ramas y versiones

- `main` y `develop` están **protegidas**: todo entra por Merge Request en GitLab.
- Versionado semántico en `psVersionName`; `psVersionCode` sube en **cada** bundle que se sube a Play
  (también los de pruebas). Último publicado: **11** (1.2.0). Ver [directivas](#directivas-al-cambiar-versioncode).
- Cada versión se documenta en [`CHANGELOG.md`](CHANGELOG.md) (formato Keep a Changelog).

### Pasos

1. Rama `release/X.Y.Z` desde `main`: subir `psVersionCode`/`psVersionName` y añadir la sección en `CHANGELOG.md`.
2. Probar en emulador (`devDebug`) y generar el bundle firmado:
   *Build → Generate Signed App Bundle → `devRelease`* → `app/dev/release/app-dev-release.aab`
   (`app/dev/` no se versiona).
3. MR `release/X.Y.Z` → `main` y MR `release/X.Y.Z` → `develop`, **sin squash**.
4. Tag anotado `vX.Y.Z` sobre el merge en `main`, con los cambios en el mensaje.
5. Play Console → **Prueba interna** → subir el `.aab`, notas en `en-US` y `es-ES` → publicar y probar
   desde Play con una cuenta de tester.
6. **Promocionar** a Producción → *Resumen de publicación* → enviar a revisión
   (la publicación gestionada está activada: tras la aprobación hay que pulsar **Publicar**).
7. Si la versión antigua deja de ser compatible, subir `min_version_code` en Remote Config
   cuando Play ya la haya distribuido.

### Ficha de Play Store

- Idiomas: `en-US` (predeterminado) y `es-ES`.
- Capturas de teléfono (versión 1.2.0) en `play-store/screenshots/1.2.0/`. Play exige proporción
  **9:16** (lado largo ≤ 2× el corto): las capturas del emulador (1280×2856) se rellenan a 1606×2856;
  los originales están en `raw/`.
- **Seguridad de los datos** (declarado en la 1.2.0): se recogen interacciones con la app, registros de
  fallos, diagnóstico e IDs de dispositivo (Firebase Analytics, Crashlytics, Auth anónima, ID de
  publicidad); no se comparten; cifrado en tránsito; sin cuentas de usuario. Si se añade o quita
  un SDK que recoja datos, actualizar el formulario.
- El manifest declara `com.google.android.gms.permission.AD_ID` (Firebase Analytics); la declaración
  de ID de publicidad de la consola debe seguir indicando que se usa.

---

## Firebase

| | |
|---|---|
| Proyecto | `springfield-character-explorer` |
| Apps registradas | `com.mobilitydevai.sce` (prod), `com.mobilitydevai.sce.dev.debug`, `com.mobilitydevai.sce.dev.release` |
| Configuración en el repo | `firebase.json`, `.firebaserc`, `firestore.rules` |
| Autenticación | **Anónima** (Authentication → Método de inicio de sesión → Anónimo debe estar **habilitado**) |

La app no tiene login: al dar like se crea en silencio una sesión anónima de Firebase
(`UserRepository.getOrCreateAnonymousUid()`), que las reglas de Firestore exigen para escribir.

---

## Remote Config: actualización forzada

La app compara su `versionCode` con el parámetro **`min_version_code`** de Remote Config.
Si `versionCode < min_version_code`, muestra una pantalla de bloqueo (`ForceUpdateScreen`) y
el usuario solo puede pulsar **Actualizar** (Google Play In-App Updates o, si no está disponible,
la ficha de Play Store).

### Parámetro

| Campo | Valor |
|---|---|
| Plantilla | **Cliente** (⚠️ no "Servidor": los parámetros de Servidor nunca llegan a la app) |
| Nombre | `min_version_code` |
| Tipo | Number |
| Valor | `versionCode` mínimo permitido (p. ej. `11`) |
| Valor por defecto en la app | `0` (no bloquea nada si no hay configuración) |

### Cuándo se comprueba

- Solo al **abrir la app** (no en tiempo real ni al volver de segundo plano).
- **Debug**: sin caché, el cambio se aplica en el siguiente arranque.
- **Release**: caché de **1 hora** (`ForceUpdateRepository`).
- Sin conexión se usa el último valor descargado.

Código: `update/ForceUpdateRepository.kt`, `update/ForceUpdateViewModel.kt`, `update/ForceUpdateScreen.kt`, `MainActivity.kt`.

### Directivas al cambiar `versionCode`

El `versionCode` (`psVersionCode` en `app/build.gradle.kts`) está ligado a `min_version_code`:

1. **Nunca bajar** `psVersionCode`: si queda por debajo de `min_version_code`, la app se bloquea.
2. Subir `psVersionCode` en cada versión que se publique en Play.
3. Subir `min_version_code` en la consola **solo cuando Play ya haya distribuido** la nueva versión
   (el despliegue puede tardar horas). Si se sube antes, se bloquea a usuarios que todavía no pueden actualizar.
4. Solo subir `min_version_code` cuando la versión antigua sea **incompatible** (cambio de modelo de datos,
   reglas, API...). Para cambios menores no hace falta forzar.
5. Tras cada cambio en la consola: **Publicar cambios**.

### Verificación

Logcat, tag `ForceUpdate`:

```
I  fetchAndActivate ok, new values activated = true
I  raw value = '11', source = REMOTE
I  min_version_code = 11
```

| `source` | Significado |
|---|---|
| `REMOTE` | Valor descargado de la consola ✅ |
| `DEFAULT (in-app)` | La consola no envía el parámetro: revisar que esté en **Cliente**, publicado y sin condiciones que excluyan la app |
| `STATIC (not found)` | No existe ni en remoto ni como valor por defecto |

### Probar el bloqueo

1. Poner `min_version_code` mayor que el `versionCode` instalado y publicar.
2. Cerrar la app por completo y volver a abrirla → aparece la pantalla de bloqueo.
3. Restaurar el valor, publicar y reabrir.

> El flujo nativo de Google Play (In-App Updates) solo funciona con builds instalados desde Play
> (Internal app sharing / pruebas internas). En el emulador el botón abre la ficha de Play Store.

---

## Firestore: modelo de datos

Un **único documento** con un contador por imagen:

```
likes (colección)
└── locations (documento)
      ├── img001: 12
      ├── img002: 3
      ├── img017: 45
      ├── ...
      └── lastImageId: "img017"
```

| Campo | Tipo | Descripción |
|---|---|---|
| `imgXXX` | int | Número de likes de la ubicación con id `XXX` (rellenado a 3 dígitos: `1` → `img001`) |
| `lastImageId` | string | Último contador modificado. Lo necesitan las reglas para validar la escritura; la app lo ignora al leer |

- El documento y cada contador se crean solos con el primer like (`set` + `merge`).
- Un contador que no existe equivale a `0`.
- **Qué imágenes ha marcado el usuario se guarda solo en el dispositivo** (DataStore `likes`,
  clave `liked_location_ids`). Si se desinstala la app o se borran sus datos, se pierde ese estado
  (los likes ya sumados en Firestore se mantienen).

### Operaciones y coste

| Acción | Peticiones |
|---|---|
| Abrir Locations (todas las páginas) | **1 lectura** |
| Like / quitar like | **1 escritura** (`FieldValue.increment(±1)` + `lastImageId`) |

Código: `data/repository/remote/LikesRepositoryImpl.kt`, `view/location/LocationViewModel.kt`.

### Límites

- Tamaño máximo de documento: 1 MiB (miles de contadores).
- Recomendado ~1 escritura/segundo sostenida por documento. Si hubiera mucho tráfico simultáneo,
  migrar a *sharded counters*.

### Colecciones antiguas (sin uso)

`images-sce`, `images-vote` (modelo anterior like/unlike por usuario, versiones ≤ 1.1.0 /
`versionCode` ≤ 5) y `users` (login con Google, eliminado). Están cerradas en las reglas y se
pueden borrar desde la consola.

> Consecuencia: en la 1.1.0 (versionCode 5) los likes ya no se pueden leer ni guardar. Es el motivo
> para subir `min_version_code` a **11** una vez distribuida la 1.2.0.

---

## Firestore: reglas de seguridad

Las reglas viven en **`firestore.rules`** y se despliegan desde el repo. No editarlas en la consola
(el siguiente despliegue las sobrescribiría).

### Qué permiten

| Ruta | Lectura | Escritura |
|---|---|---|
| `likes/locations` | Cualquiera | Con sesión de Firebase (anónima incluida), validada (abajo) |
| Todo lo demás | ❌ | ❌ |

Validaciones de escritura en `likes/locations`:

- **Crear**: un único contador `imgXXX` con valor `1` + `lastImageId` apuntando a él.
- **Actualizar**: solo cambia el contador indicado en `lastImageId` (y `lastImageId`), en **+1 o −1**, valor entero.
- **Borrar**: no permitido.

### Desplegar

Requiere Firebase CLI con sesión iniciada (`firebase login`) y acceso al proyecto.

```bash
# Comprobar que compilan (no despliega nada)
firebase deploy --only firestore:rules --dry-run

# Desplegar a producción
firebase deploy --only firestore:rules
```

- El despliegue afecta **inmediatamente** a todas las versiones de la app en producción.
- Rollback: Firebase Console → Firestore → Reglas → historial de versiones, o revertir
  `firestore.rules` en git y volver a desplegar.

### Directivas al cambiar el modelo o las reglas

1. Cambiar `firestore.rules` y el código en el mismo commit.
2. Comprobar con `--dry-run` antes de desplegar.
3. Si el cambio rompe versiones antiguas de la app, publicar primero la nueva versión y
   después subir `min_version_code` en Remote Config (ver arriba).
4. Actualizar la sección **Modelo de datos** de este README.
