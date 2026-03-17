# 🚀 VisionLingo — Guía para Compilar el APK

## ✅ Correcciones aplicadas en esta versión

| Problema | Solución |
|---|---|
| `AndroidManifest.xml` vacío | Escrito completo con permisos, cámara y ML Kit meta-data |
| `phrase.dart` vacío | Modelo Phrase completo |
| `pubspec.yaml` faltante | Creado con todas las dependencias necesarias |
| Pantallas faltantes | Creadas: Login, Home, Cámara, Tiempo Real, Historial, Flashcards |
| AGP 8.9.1 inestable | Bajado a AGP 8.2.2 + Gradle 8.4 (versiones estables) |
| Kotlin incompatible | Actualizado a Kotlin 1.9.22 + JVM target 17 |
| `enableJetifier=false` | Cambiado a `true` (requerido por ML Kit) |
| ML Kit sin implementación | Servicio completo con `ImageLabeler` |
| Sin pantalla tiempo real | **Nueva**: `RealtimeScreen` con detección cada 700ms |
| Sin corrección de etiqueta | **Nueva**: botón "Corregir" en resultados con alternativas del modelo |

---

## 📦 Requisitos previos

- Flutter 3.19+ instalado y en el PATH
- Android SDK (API 34)
- Android Studio o `sdkmanager` con NDK 25.1.8937393
- Java 17 (recomendado OpenJDK 17)

---

## 🔨 Pasos para compilar

### 1. Verificar entorno
```bash
flutter doctor -v
```
Asegúrate de que Android toolchain y SDK estén en ✅.

### 2. Entrar al proyecto
```bash
cd vision_lingo_mediapipe
```

### 3. Obtener dependencias
```bash
flutter pub get
```

### 4. Compilar APK de debug (para testear)
```bash
flutter build apk --debug
```
El APK estará en: `build/app/outputs/flutter-apk/app-debug.apk`

### 5. Compilar APK de release
```bash
flutter build apk --release
```

### 6. Instalar directamente en dispositivo conectado
```bash
flutter run --release
```

---

## 📱 Funcionalidades de la app

### Pantallas principales:
1. **Login** — Ingresa tu nombre, se guarda localmente
2. **Inicio** — Dashboard con acceso a todos los modos
3. **Capturar** — Toma foto → ML Kit detecta objeto → genera 3 frases en inglés
4. **⭐ Tiempo Real** *(nuevo)* — Cámara en vivo con etiquetas superpuestas cada 700ms
5. **Historial** — Todas las capturas con sus frases, eliminar, favoritos
6. **Flashcards** — Repaso con tus imágenes reales, flip card para ver frases

### Función de corrección *(nueva)*:
- En los resultados de captura, pulsa **"Corregir"**
- Aparecen las otras detecciones del modelo como chips seleccionables
- O escribe manualmente el nombre correcto en inglés
- Las frases se regeneran automáticamente con el nombre corregido
- Se actualiza en la base de datos

---

## 🔧 Dependencias clave

| Paquete | Versión | Uso |
|---|---|---|
| `google_mlkit_image_labeling` | ^0.11.0 | Detección de objetos offline |
| `camera` | ^0.10.5+9 | Vista de cámara y captura |
| `sqflite` | ^2.3.2 | Base de datos SQLite local |
| `permission_handler` | ^11.3.1 | Permisos de cámara/almacenamiento |
| `path_provider` | ^2.1.3 | Rutas de directorio del dispositivo |
| `shared_preferences` | ^2.3.1 | Nombre de usuario guardado |

---

## ⚠️ Notas importantes

- **Primer uso**: ML Kit descarga el modelo de etiquetado (~10MB) en la primera ejecución. Necesita internet solo esa vez.
- **minSdkVersion**: 26 (Android 8.0+). Requerido por ML Kit.
- **Permisos**: La app pedirá permiso de cámara al abrirla por primera vez.
- **Almacenamiento**: Las fotos se guardan en el directorio privado de la app, no en la galería.

---

## 🐛 Solución de problemas comunes

**Error: "Gradle sync failed"**
→ Verifica que tienes Java 17: `java -version`
→ Limpia y recompila: `flutter clean && flutter pub get && flutter build apk`

**Error: "NDK version not found"**
→ En Android Studio: SDK Manager → SDK Tools → NDK → instala versión 25.1.8937393

**Error: "minSdkVersion too low"**
→ Ya configurado en 26. Si sigue saliendo, ejecuta `flutter clean`

**La cámara no abre**
→ Verifica que el dispositivo/emulador tiene cámara disponible
→ En emulador: Extended Controls → Camera → configurar Virtual Scene
