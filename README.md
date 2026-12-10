# Núcleo VANTS — App Nativa Android (`com.vants.app`)

Aplicación **100 % Android nativa** en **Kotlin + Jetpack Compose + Material 3**, sin código ni dependencias de escritorio/PC.

<!-- ecosistema-vants:inicio -->
## Ecosistema VANTS

Estás en **`feispla/VANTSmobile`** (en rojo en el diagrama). Todos los productos se llaman **VANTS** o **VANTS GAMES**.

```mermaid
flowchart LR
  jug(["Jugadores"])
  subgraph PC["En el PC o el móvil"]
    desktop["VANTS PC · Windows<br/>VANTS-desktop"]
    clipper["VANTS Clipper<br/>VANTS-Clipper"]
    mobile["VANTS Android<br/>VANTSmobile"]
  end
  subgraph NUBE["Cloudflare"]
    web["vants.cc + int.vants.cc<br/>VANTSGames-web"]
    core["ai.vants.cc · gateway<br/>vantscore"]
    bot["Bot Discord · bot.vants.cc<br/>VANTS-Bus"]
    cloud["clips.vants.cc<br/>VANTScloud"]
    faceit["Webhook FACEIT<br/>VANTS-faceit-webhook"]
    bus[("vants-bus<br/>bus de eventos")]
    d1[("D1 vants-db")]
  end
  subgraph APARTE["Proyectos aparte"]
    studio["servicios.vants.cc<br/>VANTSstudio"]
    track["VANTS Track<br/>VANTStrack"]
  end
  releases["Descargas<br/>Vants-Releases"]
  store["Microsoft Store"]
  discord["Discord"]
  fit["FACEIT"]

  jug --> desktop & web & mobile & discord
  clipper -.->|va dentro del instalador| desktop
  desktop -->|tag vX.Y.Z| releases
  clipper -->|tag clipper-vX.Y.Z| releases
  releases -->|descarga y auto-actualización| desktop
  desktop -.->|paquete MSIX| store
  desktop -->|login, Shield, perfiles| web
  desktop & clipper -->|subir clips| cloud
  cloud --> web
  mobile --> web
  web --> d1
  web -->|consola IA| core
  core <--> bus
  bot <--> bus
  bot <--> discord
  fit --> faceit --> bus
  faceit --> d1

  classDef actual fill:#dc2626,stroke:#fff,color:#fff,stroke-width:2px
  class mobile actual
```

| Repositorio | Qué es | Dónde corre | Cómo se publica |
| --- | --- | --- | --- |
| [`VANTSGAMES/VANTSGames-web`](https://github.com/VANTSGAMES/VANTSGames-web) | Web oficial y API: torneos, perfiles, clips, VANTS Control | vants.cc · int.vants.cc (Workers `vants` y `vants-integraciones`) | Push a `main` → despliega vants.cc |
| [`VANTSGAMES/VANTS-desktop`](https://github.com/VANTSGAMES/VANTS-desktop) | VANTS PC: app de escritorio para Windows (Electron), incluye VANTS Clipper y VANTS Shield | PC del jugador (`VANTS.exe`) | Tag `vX.Y.Z` → instalador en Vants-Releases · MSIX a mano en Partner Center |
| [`VANTSGAMES/VANTS-Clipper`](https://github.com/VANTSGAMES/VANTS-Clipper) | VANTS Clipper: Instant Replay F8, clips y Shorts (Python) | PC del jugador, dentro de VANTS PC | Tag `vX.Y.Z` → `clipper-vX.Y.Z` en Vants-Releases |
| [`feispla/Vants-Releases`](https://github.com/feispla/Vants-Releases) | Descargas públicas: instaladores, `latest.yml` y checksums | GitHub Releases | Lo rellenan los workflows de VANTS-desktop y VANTS-Clipper |
| [`feispla/vantscore`](https://github.com/feispla/vantscore) | VANTS AI: consola multiagente y AI Gateway | ai.vants.cc · gateway.vants.cc | Push a `main` → despliega ai.vants.cc |
| [`VANTSGAMES/VANTS-Bus`](https://github.com/VANTSGAMES/VANTS-Bus) | Bot de Discord `vantsbot` conectado al bus de eventos | bot.vants.cc | Push a `main` → Cloudflare Workers Builds |
| [`feispla/VANTScloud`](https://github.com/feispla/VANTScloud) | Almacén de clips de VANTS PC y Clipper | clips.vants.cc (`vants-clipper-cloud`) | Push a `main` que toque `src/` → despliega |
| [`VANTSGAMES/VANTS-faceit-webhook`](https://github.com/VANTSGAMES/VANTS-faceit-webhook) | Recibe los webhooks de FACEIT y los pasa al bus | vants.cc/api/webhooks/faceit | Push a `main` → despliega |
| **[`feispla/VANTSmobile`](https://github.com/feispla/VANTSmobile)** | VANTS Android nativa (Kotlin + Compose) | Móvil Android (`com.vants.app`) | CI de GitHub genera el APK |
| [`feispla/VANTSstudio`](https://github.com/feispla/VANTSstudio) | Web de servicios (creación web, soporte, asistente 24/7) | servicios.vants.cc (`vants-servicios`) | `npm run deploy` a mano |
| [`feispla/VANTStrack`](https://github.com/feispla/VANTStrack) | VANTS Track: prototipo de tracker y perfil del jugador | Local (`node server.js`) | Sin despliegue automático |

**Nombres antiguos.** GitHub redirige los nombres viejos, pero usa siempre el actual:

| Antes | Ahora |
| --- | --- |
| `VANTSGAMES/banter`, «Banter» | `VANTSGAMES/VANTS-desktop` · **VANTS PC** |
| `VANTSGAMES/VANTSbot-cf`, `VANTSGAMES/vants-bus` | `VANTSGAMES/VANTS-Bus` (Worker `vantsbot`) |
| `feispla/App-Android` | `feispla/VANTSmobile` |
| `feispla/Clipper-Releases` | `feispla/VANTScloud` (los instaladores de Clipper están en `feispla/Vants-Releases`) |
| `feispla/VANTS-servicios` | `feispla/VANTSstudio` |
| WinGet `VANTSGAMES.Banter` | WinGet `VANTSGAMES.VANTS` |
<!-- ecosistema-vants:fin -->

## Arquitectura y seguridad (Firebase + `firestore.rules`)

- **Proyecto Firebase:** `semiotic-ion-508913-r1` (`app/google-services.json`).
- **Base de datos Firestore nombrada:** `ai-studio-firebaseailogics-1453d4f7-0169-4df0-9180-4064e23d2005` con caché offline persistente de 50 MB.
- **Firebase App Check:** `PlayIntegrityAppCheckProviderFactory` en `release` y `DebugAppCheckProviderFactory` en `debug`. Cero llaves privadas en el APK.
- **Reglas estrictas (`firestore.rules` del proyecto Firebase `semiotic-ion-508913-r1`):**
  - Verificación de correo obligatoria (`isVerifiedUser()`) con recarga y refresco de token JWT desde la app.
  - Perfil `/users/{uid}` con `platform = "android"`.
  - Toda tarea `/ai_tasks/{taskId}` inicia en `pending_approval` (`engineMode = "firebase_ai_logic"`) y usa bloqueo terminal HITL (`approved` / `rejected` modificando únicamente `['status', 'updatedAt']`).
  - Creación atómica por `WriteBatch` de `/ai_tasks/{taskId}` + `/scouting_reports/{reportId}` para cumplir `existsAfter(...)`.

## Plan por Fases (Solo Android)

### Fase 1 — Base Nativa, Auth, Orquestador IA y Cola HITL (Completada)
- Estructura Gradle/Kotlin/Compose Material 3 (tema oscuro esports `#09090B` / `#DC2626`).
- Autenticación con **Google Credential Manager** y correo verificado.
- Orquestador nativo con **Firebase AI Logic** (`GenerativeBackend.googleAI()`) + respaldo determinista offline para los 6 agentes (`ScoutAgent`, `TacticsAgent`, `SponsorAgent`, `CommunityAgent`, `PlatformOpsAgent`, `IntelAgent`).
- 4 pestañas móviles: **Consola**, **Cola HITL**, **Scouting** y **Android**.
- Suite JUnit (`VantsFirestoreValidatorTest`) validando contratos exactos de `firestore.rules`.

### Fase 2 — Operación en Torneos Móviles y Biometría (Completada, salvo FCM)
- **Torneos (`/match_events`)**: pestaña *Torneos*; cada evento se crea junto a una tarea de `IntelAgent` en `pending_approval` mediante un único `WriteBatch` (cumple `existsAfter(...)`) y pasa de `ingested` a `processed` tocando solo `status`/`updatedAt`.
- **Ranking (`/leaderboard`)**: pestaña *Ranking*; publicación opt-in con `visibility = "public"` y consulta `whereEqualTo("visibility", "public")` exigida por las reglas.
- **Biometría (`androidx.biometric`)**: confirmación por huella/rostro o credencial del dispositivo antes de sellar decisiones HITL con `priority >= 4` y reportes de scouting.
- **Pendiente — Notificaciones push (FCM)**: requiere un backend (Cloud Function que escuche `ai_tasks` y envíe el push), por lo que se aborda aparte.

### Fase 3 — Firma de Release, Play Integrity y Distribución Android
- Firma `release` (keystore fuera de Git) y generación de `.apk` / `.aab` optimizado con R8.
- Registro de huellas SHA-256 en Firebase Console y activación de Enforcement de **Play Integrity App Check**.
- Workflow de CI/CD en GitHub Actions para compilar pruebas unitarias y artefactos Android automáticamente.

## Compilación local

```bash
# desde la raíz del repositorio
./gradlew testDebugUnitTest assembleDebug
```

El APK de depuración se genera en `app/build/outputs/apk/debug/app-debug.apk`.
