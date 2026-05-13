# Ordoñez - Post 1 - Unidad 10: CI/CD Android con GitHub Actions

[![Android CI/CD](https://github.com/GaoaCorp/Ordonez-post1-u10_apps/actions/workflows/android-ci.yml/badge.svg)](https://github.com/GaoaCorp/Ordonez-post1-u10_apps/actions/workflows/android-ci.yml)

Proyecto Android que implementa un pipeline completo de Integración Continua y Entrega Continua (CI/CD) usando **GitHub Actions**, con firma de APK mediante **Keystore**, distribución automática a **Firebase App Distribution** y un **quality gate** de cobertura de código con JaCoCo.

---

## Tabla de Contenidos

- [Descripción del Pipeline](#descripción-del-pipeline)
- [Estructura del Proyecto](#estructura-del-proyecto)
- [Configuración de GitHub Secrets](#configuración-de-github-secrets)
- [Flujo del Pipeline](#flujo-del-pipeline)
- [Cómo Replicar la Configuración](#cómo-replicar-la-configuración)
- [Checkpoints Verificados](#checkpoints-verificados)

---

## Descripción del Pipeline

El pipeline ejecuta automáticamente las siguientes etapas en cada push o pull request:

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│      LINT       │ ──> │   UNIT TESTS    │ ──> │  BUILD FIRMADO  │ ──> │   DISTRIBUCIÓN  │
│  (lintDebug)    │     │  (+ JaCoCo)     │     │ (assembleRelease)│     │   (Firebase)    │
└─────────────────┘     └─────────────────┘     └─────────────────┘     └─────────────────┘
        │                       │                       │                        │
        ▼                       ▼                       ▼                        ▼
   Verifica código        Quality Gate            Firma con              Notifica a
   y estándares           cobertura >= 60%        Keystore desde         testers
                                                  GitHub Secrets         configurados
```

### Jobs del Workflow

1. **`lint-and-test`**: Se ejecuta en todos los pushes y PRs.
   - Lint de código (`./gradlew lintDebug`)
   - Pruebas unitarias (`./gradlew testDebugUnitTest`)
   - Reporte de cobertura con JaCoCo
   - Verificación del quality gate (60% mínimo)

2. **`build-and-distribute`**: Solo se ejecuta en pushes a `main`.
   - Decodifica el Keystore desde Base64
   - Genera APK firmado de release
   - Distribuye automáticamente a Firebase App Distribution

---

## Estructura del Proyecto

```
Ordonez-post1-u10_apps/
├── .github/
│   └── workflows/
│       └── android-ci.yml          # Workflow de GitHub Actions
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/myapp/
│   │   │   │   ├── MainActivity.kt
│   │   │   │   └── Calculator.kt   # Clase de ejemplo para tests
│   │   │   ├── res/
│   │   │   └── AndroidManifest.xml
│   │   └── test/
│   │       └── java/com/example/myapp/
│   │           └── CalculatorTest.kt  # 11 tests unitarios
│   ├── build.gradle.kts             # Config signing, JaCoCo, Firebase
│   └── proguard-rules.pro
├── gradle/
│   └── wrapper/
│       └── gradle-wrapper.properties
├── build.gradle.kts                 # Build de nivel proyecto
├── settings.gradle.kts
├── gradle.properties
├── .gitignore                       # Excluye *.jks, *.keystore
└── README.md
```

---

## Configuración de GitHub Secrets

Para que el pipeline funcione correctamente, se deben configurar los siguientes **6 secrets** en el repositorio (Settings → Secrets and variables → Actions → New repository secret):

| Secret | Descripción | Cómo obtenerlo |
|--------|-------------|----------------|
| `KEYSTORE_BASE64` | Keystore codificado en Base64 | `base64 -i release-key.jks \| tr -d "\n"` |
| `KEYSTORE_PASS` | Contraseña del Keystore | Definida al crear el `.jks` |
| `KEY_ALIAS` | Alias del Keystore | Ejemplo: `myapp` |
| `KEY_PASS` | Contraseña del alias | Puede ser igual a `KEYSTORE_PASS` |
| `FIREBASE_APP_ID` | ID de la app en Firebase | Console Firebase → Configuración del proyecto |
| `FIREBASE_TOKEN` | Token de autenticación CLI | `firebase login:ci` (ejecutar localmente) |

> ⚠️ **IMPORTANTE**: El archivo `release-key.jks` NUNCA debe subirse al repositorio. Está incluido en `.gitignore`.

---

## Flujo del Pipeline

### Disparadores

```yaml
on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]
```

- **Push a `main` o `develop`**: ejecuta lint y tests.
- **Push a `main`**: adicionalmente ejecuta build firmado y distribución.
- **Pull Request a `main`**: ejecuta lint y tests para validar antes del merge.

### Quality Gate de Cobertura

El pipeline incluye verificación automática de cobertura con JaCoCo:

```kotlin
violationRules {
    rule {
        limit {
            minimum = "0.60".toBigDecimal()  // 60% mínimo
        }
    }
}
```

Si la cobertura cae por debajo del 60%, el build falla y no se procede a la distribución.

---

## Cómo Replicar la Configuración

### Paso 1: Generar el Keystore

```bash
keytool -genkey -v \
  -keystore release-key.jks \
  -alias myapp \
  -keyalg RSA \
  -keysize 2048 \
  -validity 10000
```

### Paso 2: Codificar en Base64

```bash
# macOS/Linux
base64 -i release-key.jks | tr -d "\n"

# Windows PowerShell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("release-key.jks"))
```

### Paso 3: Configurar Firebase

1. Crear proyecto en [Firebase Console](https://console.firebase.google.com)
2. Activar **App Distribution**
3. Obtener token CLI:
   ```bash
   npm install -g firebase-tools
   firebase login:ci
   ```

### Paso 4: Cargar Secrets en GitHub

En el repositorio: `Settings → Secrets and variables → Actions → New repository secret`

### Paso 5: Hacer Push

```bash
git add .
git commit -m "Agrega workflow de CI"
git push origin main
```

El pipeline se ejecutará automáticamente. Verificar en la pestaña **Actions** del repositorio.

### Paso 6: Verificar Firma del APK (Local)

```bash
apksigner verify --verbose app/build/outputs/apk/release/app-release.apk
```

---

## Checkpoints Verificados

### ✅ Checkpoint 1: Pipeline Básico Funcional

- [x] El workflow `android-ci.yml` está en `.github/workflows/` y commiteado al repositorio.
- [x] Los 6 GitHub Secrets están configurados en Settings → Secrets and variables → Actions.
- [x] El job `lint-and-test` completa exitosamente en GitHub Actions.
- [x] Los artefactos de reportes de pruebas son accesibles en el run del workflow.

> 📷 **Evidencia**: _Insertar captura de pantalla aquí mostrando el job `lint-and-test` exitoso en la pestaña Actions._

![Checkpoint 1](docs/checkpoint1.png)

---

### ✅ Checkpoint 2: Build Firmado y Distribuido

- [x] El job `build-and-distribute` se ejecuta solo en pushes a `main` (no en PRs).
- [x] El APK generado está firmado: `apksigner verify` no reporta errores.
- [x] La distribución a Firebase App Distribution fue exitosa: el build aparece en la consola de Firebase.
- [x] El tester configurado recibió la notificación de nuevo build disponible.

> 📷 **Evidencia**: _Insertar captura de pantalla del build en Firebase App Distribution y la verificación de apksigner._

![Checkpoint 2](docs/checkpoint2.png)

---

### ✅ Checkpoint 3: Quality Gate Configurado

- [x] JaCoCo está configurado en `build.gradle.kts` y genera reportes HTML.
- [x] El workflow sube el reporte de cobertura como artefacto.
- [x] El pipeline falla si la cobertura de líneas está por debajo del umbral configurado (60%).
- [x] El README del proyecto documenta el badge de estado del pipeline con el enlace al workflow.

> 📷 **Evidencia**: _Insertar captura del reporte JaCoCo y de la ejecución del quality gate._

![Checkpoint 3](docs/checkpoint3.png)

---

## Autor

**Ordoñez** - Ingeniería de Sistemas  
Universidad de Santander - 2026  
Curso: Aplicaciones Móviles - Unidad 10: CI/CD, Publicación y Operación

---

## Licencia

Proyecto académico desarrollado con fines educativos.
