# ⚡ COMANDOS RÁPIDOS DE FLUTTER

## 📱 EJECUTAR LA APP

### Ejecutar en modo debug
```bash
flutter run
```

### Ejecutar en modo release (más rápido, sin hot reload)
```bash
flutter run --release
```

### Ejecutar en un dispositivo específico
```bash
# Primero ver dispositivos disponibles
flutter devices

# Luego ejecutar en uno específico
flutter run -d <device-id>
# Ejemplo: flutter run -d emulator-5554
```

---

## 🔍 DIAGNÓSTICO

### Ver estado de Flutter
```bash
flutter doctor
```

### Ver estado detallado
```bash
flutter doctor -v
```

### Aceptar licencias de Android
```bash
flutter doctor --android-licenses
```

---

## 🧹 LIMPIEZA

### Limpiar caché del proyecto
```bash
flutter clean
```

### Limpiar y reinstalar dependencias
```bash
flutter clean
flutter pub get
```

### Limpiar Gradle (Android)
```bash
cd android
./gradlew clean    # Linux/Mac
gradlew.bat clean  # Windows
cd ..
```

---

## 📦 GESTIÓN DE DEPENDENCIAS

### Instalar dependencias del pubspec.yaml
```bash
flutter pub get
```

### Actualizar dependencias
```bash
flutter pub upgrade
```

### Ver dependencias obsoletas
```bash
flutter pub outdated
```

---

## 🐛 DEBUGGING

### Ver logs en tiempo real
```bash
flutter logs
```

### Modo verbose (más información)
```bash
flutter run -v
```

### Analizar rendimiento
```bash
flutter run --profile
```

---

## 🔧 HOT RELOAD (con la app corriendo)

### Hot Reload (mantiene el estado)
Presiona `r` en la terminal

### Hot Restart (reinicia completamente)
Presiona `R` en la terminal

### Salir de la app
Presiona `q` en la terminal

---

## 📊 ANÁLISIS DE CÓDIGO

### Analizar código
```bash
flutter analyze
```

### Formatear código automáticamente
```bash
dart format lib/
```

### Formatear un archivo específico
```bash
dart format lib/main.dart
```

---

## 🏗️ BUILD

### Generar APK de debug
```bash
flutter build apk --debug
```

### Generar APK de release
```bash
flutter build apk --release
```

### Generar App Bundle (para Play Store)
```bash
flutter build appbundle --release
```

### Ver dónde se guardan los builds
```bash
# APK debug: build/app/outputs/flutter-apk/app-debug.apk
# APK release: build/app/outputs/flutter-apk/app-release.apk
# App Bundle: build/app/outputs/bundle/release/app-release.aab
```

---

## 📱 EMULADORES

### Listar emuladores disponibles
```bash
flutter emulators
```

### Crear nuevo emulador
```bash
flutter emulators --create --name <nombre>
```

### Iniciar emulador
```bash
flutter emulators --launch <nombre>
```

---

## 🔄 ACTUALIZACIÓN DE FLUTTER

### Ver versión actual
```bash
flutter --version
```

### Actualizar Flutter
```bash
flutter upgrade
```

### Cambiar de canal (stable/beta/dev)
```bash
flutter channel stable
flutter upgrade
```

---

## 📸 CAPTURAS DE PANTALLA

### Tomar screenshot (con la app corriendo)
Presiona `s` en la terminal

### Los screenshots se guardan en la raíz del proyecto

---

## 🎯 ATAJOS DE VS CODE (con extensión Flutter)

- `F5` - Ejecutar con debugging
- `Ctrl + F5` - Ejecutar sin debugging
- `Shift + F5` - Detener debugging
- `Ctrl + Shift + P` → "Flutter: Hot Reload"
- `Ctrl + Shift + P` → "Flutter: Hot Restart"

---

## ⚠️ SOLUCIÓN RÁPIDA DE PROBLEMAS

### Si la app no compila:
```bash
flutter clean
cd android
./gradlew clean    # o gradlew.bat clean en Windows
cd ..
flutter pub get
flutter run
```

### Si hay problemas con Gradle:
```bash
cd android
./gradlew wrapper --gradle-version 7.5
cd ..
```

### Si faltan permisos:
```bash
flutter doctor --android-licenses
```

### Si no detecta dispositivos:
```bash
# Reiniciar adb (Android Debug Bridge)
adb kill-server
adb start-server
flutter devices
```

---

## 🔍 COMANDOS DE ADB (Android Debug Bridge)

### Ver dispositivos conectados
```bash
adb devices
```

### Instalar APK manualmente
```bash
adb install <ruta-del-apk>
```

### Desinstalar app
```bash
adb uninstall com.example.vision_lingo
```

### Ver logs del dispositivo
```bash
adb logcat
```

### Reiniciar ADB
```bash
adb kill-server
adb start-server
```

---

## 💡 TIPS ÚTILES

### 1. Ver árbol de widgets
```bash
flutter run --debug
# Luego presiona 'w' para inspeccionar widgets
```

### 2. Habilitar modo performance overlay
```bash
flutter run --debug
# Presiona 'P' para ver métricas de rendimiento
```

### 3. Repintar rainbow (detectar redraws innecesarios)
```bash
# Presiona 'p' mientras la app corre
```

### 4. Ver tamaño del build
```bash
flutter build apk --analyze-size
```

---

## 📚 RECURSOS ADICIONALES

- Documentación oficial: https://flutter.dev/docs
- Flutter packages: https://pub.dev/
- Flutter samples: https://flutter.github.io/samples/

---

## 🆘 SI NADA FUNCIONA

### Reset completo de Flutter
```bash
# 1. Eliminar caché
flutter clean

# 2. Eliminar pub-cache (cuidado, elimina TODAS las dependencias descargadas)
rm -rf ~/.pub-cache  # Linux/Mac
del /s /q %LOCALAPPDATA%\Pub\Cache  # Windows

# 3. Reinstalar dependencias
flutter pub get

# 4. Verificar instalación
flutter doctor -v
```

---

¡Guarda este archivo como referencia rápida! 🚀
