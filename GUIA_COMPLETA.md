# 📱 GUÍA COMPLETA PARA EJECUTAR VISIONLINGO

## 🎯 REQUISITOS PREVIOS

Antes de comenzar, asegúrate de tener instalado:

✅ Flutter SDK (versión 3.0 o superior)
✅ Android Studio
✅ Visual Studio Code (opcional pero recomendado)
✅ Python 3.10 (que ya tienes)
✅ Git

---

## 📥 PASO 1: CONFIGURAR FLUTTER

### 1.1 Verificar instalación de Flutter

Abre una terminal (CMD o PowerShell en Windows) y ejecuta:

```bash
flutter doctor
```

Deberías ver algo como:
```
[✓] Flutter (Channel stable, 3.x.x)
[✓] Android toolchain - develop for Android devices
[✓] Android Studio
[✓] VS Code
[✓] Connected device
```

### 1.2 Si Flutter no está en el PATH

Si dice "flutter no reconocido", necesitas agregarlo al PATH:

**Windows:**
1. Busca "Variables de entorno" en el menú inicio
2. Haz clic en "Variables de entorno"
3. En "Variables del sistema", busca "Path" y haz clic en "Editar"
4. Haz clic en "Nuevo" y agrega la ruta donde instalaste Flutter, por ejemplo:
   ```
   C:\src\flutter\bin
   ```
5. Haz clic en "Aceptar" y cierra todas las ventanas
6. **Reinicia la terminal** y vuelve a ejecutar `flutter doctor`

---

## 🔧 PASO 2: CONFIGURAR ANDROID STUDIO

### 2.1 Instalar Android SDK

1. Abre Android Studio
2. Ve a: **File → Settings → Appearance & Behavior → System Settings → Android SDK**
3. En la pestaña **SDK Platforms**, marca:
   - Android 13.0 (Tiramisu) - API Level 33
   - Android 12.0 (S) - API Level 31
4. En la pestaña **SDK Tools**, marca:
   - Android SDK Build-Tools
   - Android SDK Platform-Tools
   - Android SDK Command-line Tools
   - Android Emulator
5. Haz clic en **Apply** y espera a que se descargue todo

### 2.2 Crear un Emulador Android

1. En Android Studio, ve a: **Tools → Device Manager**
2. Haz clic en **Create Device**
3. Selecciona un teléfono (recomendado: Pixel 5)
4. Selecciona una imagen del sistema (recomendado: API 33 - Android 13.0)
5. Dale un nombre y haz clic en **Finish**
6. Inicia el emulador haciendo clic en el botón ▶️

### 2.3 Verificar dispositivos disponibles

```bash
flutter devices
```

Deberías ver tu emulador listado. Si no, asegúrate de que esté ejecutándose.

---

## 📦 PASO 3: CREAR TU PROYECTO FLUTTER

### 3.1 Abrir una terminal en la carpeta donde quieres el proyecto

```bash
# Ejemplo: crear en Documentos
cd Documents
```

### 3.2 Crear el proyecto

```bash
flutter create vision_lingo
cd vision_lingo
```

### 3.3 Copiar los archivos del proyecto

Ahora necesitas copiar todos los archivos que te proporcioné:

**Estructura de carpetas:**
```
vision_lingo/
├── lib/
│   ├── main.dart
│   ├── database/
│   │   └── database_helper.dart
│   ├── models/
│   │   ├── capture.dart
│   │   └── phrase.dart
│   └── screens/
│       ├── login_screen.dart
│       ├── dashboard_screen.dart
│       ├── camera_screen.dart
│       ├── phrases_screen.dart
│       ├── history_screen.dart
│       └── flashcards_screen.dart
├── android/
│   └── app/
│       └── src/
│           └── main/
│               └── AndroidManifest.xml
├── assets/
│   ├── models/
│   └── images/
└── pubspec.yaml
```

**IMPORTANTE:** Reemplaza el contenido de los archivos con el código que te proporcioné.

---

## 🔌 PASO 4: INSTALAR DEPENDENCIAS

### 4.1 Editar pubspec.yaml

Abre `pubspec.yaml` y reemplaza su contenido con el que te proporcioné.

### 4.2 Instalar paquetes

Ejecuta en la terminal:

```bash
flutter pub get
```

Espera a que se descarguen todas las dependencias. Esto puede tardar unos minutos.

### 4.3 Si hay errores

Si aparece algún error de versión, ejecuta:

```bash
flutter clean
flutter pub get
```

---

## ▶️ PASO 5: EJECUTAR LA APLICACIÓN

### 5.1 Verificar que el emulador esté corriendo

```bash
flutter devices
```

Deberías ver algo como:
```
Android SDK built for x86 (mobile) • emulator-5554 • android-x86 • Android 13 (API 33)
```

### 5.2 Ejecutar en modo debug

```bash
flutter run
```

O si tienes múltiples dispositivos:

```bash
flutter run -d emulator-5554
```

### 5.3 Esperar a que compile

La primera vez tardará varios minutos. Verás mensajes como:
```
Launching lib/main.dart on Android SDK built for x86 in debug mode...
Running Gradle task 'assembleDebug'...
```

**¡SÉ PACIENTE!** La primera compilación puede tardar 5-10 minutos.

---

## 🎨 PASO 6: USO DE LA APLICACIÓN

### 6.1 Pantalla de Login
1. Ingresa tu nombre y correo
2. Presiona "Comenzar"

### 6.2 Dashboard
- Verás tus estadísticas (inicialmente en 0)
- Presiona "Escanear Objeto" para capturar

### 6.3 Cámara
- Apunta a un objeto
- Presiona el botón circular blanco para capturar
- La app detectará el objeto (actualmente simulado)

### 6.4 Ver Frases
- Ve a "Frases Generadas" desde el dashboard
- Verás todas las frases asociadas a tus capturas

### 6.5 Historial
- Consulta todas tus capturas
- Marca favoritos con el ícono ❤️
- Busca por nombre de objeto

### 6.6 Flashcards
- Sistema de repaso tipo tarjetas
- Voltea las tarjetas para ver la respuesta
- Marca si la recordaste correctamente

---

## 🐛 SOLUCIÓN DE PROBLEMAS COMUNES

### Error: "Camera permission denied"
- En el emulador, ve a Settings → Apps → VisionLingo → Permissions
- Activa "Camera"

### Error: "Gradle build failed"
1. Ejecuta:
   ```bash
   cd android
   ./gradlew clean
   cd ..
   flutter clean
   flutter pub get
   ```

### Error: "Unable to load asset"
- Verifica que la carpeta `assets/` exista
- Ejecuta: `flutter clean && flutter pub get`

### La app no se ve bien en el emulador
- Asegúrate de que el emulador tenga al menos API 30
- Reinicia el emulador

### Error con plugins nativos
```bash
flutter clean
cd android
./gradlew clean
cd ..
flutter pub get
flutter run
```

---

## 📱 PASO 7: EJECUTAR EN DISPOSITIVO FÍSICO (Opcional)

### 7.1 Activar modo desarrollador en tu teléfono Android

1. Ve a **Ajustes → Acerca del teléfono**
2. Toca 7 veces en "Número de compilación"
3. Regresa y ve a **Opciones de desarrollador**
4. Activa **Depuración USB**

### 7.2 Conectar el teléfono

1. Conecta tu teléfono con un cable USB
2. Acepta la autorización de depuración USB
3. Ejecuta: `flutter devices`
4. Deberías ver tu teléfono listado
5. Ejecuta: `flutter run`

---

## 🚀 COMANDOS ÚTILES

```bash
# Ver dispositivos disponibles
flutter devices

# Ejecutar en modo debug
flutter run

# Ejecutar en modo release (más rápido)
flutter run --release

# Ver logs en tiempo real
flutter logs

# Limpiar caché
flutter clean

# Actualizar dependencias
flutter pub upgrade

# Ver versión de Flutter
flutter --version

# Reparar Flutter
flutter doctor --android-licenses
```

---

## 📝 NOTAS IMPORTANTES

### Funcionalidades Simuladas (para desarrollo):

1. **Detección de objetos:** Actualmente retorna "Libro" con 87% de confianza
   - En producción se integraría YOLOv8-Nano con TFLite
   
2. **Generación de frases:** Retorna 3 frases predefinidas
   - En producción se usaría un SLM (Small Language Model) como Phi-3.5 o Gemma 2B

3. **Traducción:** Usa un diccionario simple
   - En producción se integraría un modelo de traducción offline

### Próximos pasos para producción:

1. Integrar modelo YOLOv8 real
2. Agregar MediaPipe para inferencia de SLM
3. Implementar sistema de usuarios con SQLite cifrado
4. Añadir más idiomas
5. Optimizar rendimiento con aceleración GPU

---

## 🎯 ESTRUCTURA DEL PROYECTO

```
VisionLingo/
│
├── Login (Pantalla 1)
│   └── Autenticación simple con SharedPreferences
│
├── Dashboard (Pantalla 2)
│   ├── Estadísticas del usuario
│   └── Navegación a otras pantallas
│
├── Cámara (Pantalla 3)
│   ├── Captura en tiempo real
│   └── Detección de objetos
│
├── Frases (Pantalla 4)
│   ├── Visualización de frases generadas
│   └── Agrupadas por captura
│
├── Historial (Pantalla 5)
│   ├── Todas las capturas
│   ├── Búsqueda y filtros
│   └── Favoritos
│
└── Flashcards (Pantalla 6)
    ├── Sistema de repaso
    ├── Animaciones de volteo
    └── Seguimiento de progreso
```

---

## ✅ CHECKLIST ANTES DE EJECUTAR

- [ ] Flutter instalado y en el PATH
- [ ] Android Studio configurado
- [ ] Emulador Android creado y ejecutándose
- [ ] Proyecto Flutter creado
- [ ] Archivos copiados correctamente
- [ ] `flutter pub get` ejecutado sin errores
- [ ] `flutter doctor` sin errores críticos

---

## 💡 CONSEJOS FINALES

1. **Hot Reload:** Presiona `r` en la terminal mientras la app corre para recargar cambios
2. **Hot Restart:** Presiona `R` para reiniciar completamente
3. **Quit:** Presiona `q` para salir

4. **Usando VS Code:**
   - Instala la extensión "Flutter"
   - Presiona F5 para ejecutar con debugging
   - Usa el botón de "Hot Reload" ⚡

5. **Logs útiles:**
   - Los `print()` aparecen en la consola
   - Los errores muestran stack traces completos

---

¡Listo! Ahora tienes todo lo necesario para ejecutar VisionLingo. Si encuentras algún error específico, revisa la sección de "Solución de Problemas" o consulta la documentación oficial de Flutter: https://flutter.dev/docs

**¡Buena suerte con tu proyecto! 🚀📱**
