# NFC Automation

App de Android que ejecuta automatizaciones al tocar una etiqueta NFC y lleva la cuenta de la asistencia a clase. Más detalle en `README.md`.

## Estructura

- `app/src/main/java/com/example/nfcautomation/`: interfaz en Kotlin y Jetpack Compose, servicios y widgets.
- `app/src/main/python/`: lógica en Python, integrada con Chaquopy. `bridge.py` la conecta con Kotlin.
  - `mobile/actions/`: una acción por archivo.
- `app/src/main/assets/config/`: configuración en JSON (etiquetas, automatizaciones, calendario y horarios).
- `app/src/main/python/mobile/config/`: tiene archivos con los mismos nombres que la anterior. Antes de cambiar uno, comprueba cuál se usa.
- `gradle/libs.versions.toml`: versiones de las dependencias y del SDK.

## Comandos

- Compilar: `./gradlew assembleDebug`
- Pruebas unitarias: `./gradlew testDebugUnitTest`
- Análisis estático: `./gradlew lintDebug`

`local.properties` guarda la ruta del SDK de cada ordenador y no se sube a Git.
El NFC, los permisos y los widgets solo se comprueban en un móvil: si un cambio los afecta, dime qué debo probar.

## Identidad de Git

1. Nunca configures Claude como autor o committer, ni cambies `git config user.name` o `git config user.email`.
2. No crees commits. El propietario del repositorio crea y sube todos los commits.
3. No modifiques autores existentes ni reescribas el historial.
4. Nunca trabajes en la rama `main`: tiene que funcionar siempre.
5. Antes de empezar un cambio, crea una rama nueva desde `main` con el prefijo que corresponda: `docs/`, `feat/`, `fix/`, `refactor/` o `chore/`. Nombre en minúsculas y con guiones (`feat/nueva-accion`).
6. Una rama por tarea, y ramas cortas.
7. Si hay cambios sin commitear antes de cambiar de rama, avisa y espera mi decisión. No hagas `stash` ni descartes cambios por tu cuenta.
8. La integración en `main` se hace siempre por Pull Request, que abro y apruebo yo. No hagas merge ni push a `main`.

## Datos personales y secretos

1. Nunca escribas datos personales ni credenciales reales en ningún archivo del repositorio, incluidos pruebas, datos de ejemplo, documentación y mensajes.
2. Usa datos inventados ("Jane Doe", "user@example.com", "fake-api-key-123").
3. Los secretos se leen de variables de entorno o de archivos ignorados por Git.
4. Si un archivo ya contiene datos reales o credenciales, no los copies: avisa.
5. Los archivos JSON de configuración pueden contener horarios, asistencia e identificadores de etiquetas reales. No los copies en pruebas ni en documentación.

## Forma de trabajo

- No uses subagentes salvo que el propietario lo pida.
- Una tarea por sesión, salvo que yo pida otra cosa. Lee solo los archivos que la tarea necesita.
- Actualiza los archivos `.md` de la raíz solo cuando yo lo pida.
