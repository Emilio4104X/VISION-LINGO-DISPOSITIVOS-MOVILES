# 🎓 VisionLingo - Aprendizaje de Idiomas con IA Edge

<div align="center">

![Flutter](https://img.shields.io/badge/Flutter-3.0+-02569B?logo=flutter)
![Dart](https://img.shields.io/badge/Dart-3.0+-0175C2?logo=dart)
![License](https://img.shields.io/badge/License-MIT-green)
![Platform](https://img.shields.io/badge/Platform-Android-brightgreen)

**Aplicación móvil de aprendizaje de idiomas con detección de objetos en tiempo real y generación de frases usando IA 100% offline**

</div>

---

## 📋 Descripción

VisionLingo es una aplicación educativa que combina **Visión Computacional** y **Modelos de Lenguaje Pequeños (SLMs)** para facilitar el aprendizaje contextual de idiomas. Todo el procesamiento se ejecuta localmente en el dispositivo, garantizando privacidad total y funcionamiento sin conexión a internet.

### 🎯 Características Principales

- ✅ **Detección de objetos en tiempo real** usando YOLOv8-Nano
- ✅ **Generación automática de frases** con SLMs locales
- ✅ **Sistema de flashcards** con repetición espaciada
- ✅ **Historial completo** de capturas y aprendizaje
- ✅ **100% Offline** - Sin internet, sin servidores, sin costos
- ✅ **Base de datos SQLite** para persistencia local
- ✅ **Interfaz moderna** con Material Design 3

---

## 🏗️ Arquitectura

```
┌─────────────────────────────────────────┐
│           INTERFAZ DE USUARIO           │
│  (Flutter/Dart - Material Design 3)     │
└────────────┬────────────────────────────┘
             │
┌────────────▼────────────────────────────┐
│        CAPA DE SERVICIOS                │
│  • Camera Service                       │
│  • Detection Service (YOLOv8)           │
│  • Phrase Generation (SLM)              │
└────────────┬────────────────────────────┘
             │
┌────────────▼────────────────────────────┐
│      BASE DE DATOS (SQLite)             │
│  • Capturas                             │
│  • Frases generadas                     │
│  • Progreso del usuario                 │
└─────────────────────────────────────────┘
```

---

## 📱 Pantallas de la Aplicación

### 1️⃣ Login y Autenticación
- Registro simple de usuario
- Persistencia con SharedPreferences

### 2️⃣ Dashboard
- Estadísticas de progreso
- Acceso rápido a todas las funciones
- Indicadores visuales de métricas

### 3️⃣ Cámara y Detección
- Vista previa en tiempo real
- Detección de objetos con overlay
- Captura y almacenamiento automático

### 4️⃣ Frases Generadas
- Visualización de frases por objeto
- Traducciones contextuales
- Niveles de dificultad

### 5️⃣ Historial
- Grid de todas las capturas
- Búsqueda y filtros
- Sistema de favoritos
- Eliminación de capturas

### 6️⃣ Flashcards
- Repaso interactivo con animaciones
- Seguimiento de progreso
- Sistema de repetición espaciada

---

## 🛠️ Tecnologías Utilizadas

### Frontend
- **Flutter 3.0+** - Framework multiplataforma
- **Dart 3.0+** - Lenguaje de programación
- **Material Design 3** - Sistema de diseño
- **Google Fonts** - Tipografía (Poppins)

### Backend Local
- **SQLite** - Base de datos relacional
- **TensorFlow Lite** - Inferencia de modelos de IA
- **MediaPipe** - Framework de ML (futuro)
- **Camera Plugin** - Acceso a cámara nativa

### Dependencias Principales
```yaml
dependencies:
  sqflite: ^2.3.0              # Base de datos
  camera: ^0.10.5+5            # Cámara
  tflite_flutter: ^0.10.4      # TensorFlow Lite
  google_fonts: ^6.1.0         # Fuentes personalizadas
  provider: ^6.1.1             # Gestión de estado
  permission_handler: ^11.0.1  # Permisos nativos
```

---

## 📊 Modelo de Base de Datos

### Tabla: captures
```sql
CREATE TABLE captures (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  image_path TEXT NOT NULL,
  detected_object TEXT NOT NULL,
  language TEXT NOT NULL,
  date_captured TEXT NOT NULL,
  is_favorite INTEGER DEFAULT 0
);
```

### Tabla: phrases
```sql
CREATE TABLE phrases (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  capture_id INTEGER NOT NULL,
  phrase_text TEXT NOT NULL,
  phrase_translation TEXT,
  difficulty_level TEXT,
  FOREIGN KEY (capture_id) REFERENCES captures (id)
);
```

### Tabla: user_progress
```sql
CREATE TABLE user_progress (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  capture_id INTEGER NOT NULL,
  times_reviewed INTEGER DEFAULT 0,
  last_reviewed TEXT,
  mastery_level INTEGER DEFAULT 0,
  FOREIGN KEY (capture_id) REFERENCES captures (id)
);
```

---

## 🚀 Instalación y Configuración

### Requisitos Previos
```bash
✓ Flutter SDK 3.0+
✓ Android Studio
✓ Android SDK 30+
✓ Dart 3.0+
```

### Pasos de Instalación

1. **Clonar el repositorio**
```bash
git clone https://github.com/tuusuario/vision_lingo.git
cd vision_lingo
```

2. **Instalar dependencias**
```bash
flutter pub get
```

3. **Configurar emulador o dispositivo**
```bash
flutter devices
```

4. **Ejecutar la aplicación**
```bash
flutter run
```

Para más detalles, consulta [GUIA_COMPLETA.md](GUIA_COMPLETA.md)

---

## 🧪 Desarrollo y Testing

### Modo Debug
```bash
flutter run
```

### Modo Release
```bash
flutter run --release
```

### Limpiar caché
```bash
flutter clean
```

### Ver logs
```bash
flutter logs
```

---

## 📂 Estructura del Proyecto

```
vision_lingo/
├── lib/
│   ├── main.dart                    # Punto de entrada
│   ├── database/
│   │   └── database_helper.dart     # Gestión de SQLite
│   ├── models/
│   │   ├── capture.dart             # Modelo de captura
│   │   └── phrase.dart              # Modelo de frase
│   ├── screens/
│   │   ├── login_screen.dart        # Pantalla 1: Login
│   │   ├── dashboard_screen.dart    # Pantalla 2: Dashboard
│   │   ├── camera_screen.dart       # Pantalla 3: Cámara
│   │   ├── phrases_screen.dart      # Pantalla 4: Frases
│   │   ├── history_screen.dart      # Pantalla 5: Historial
│   │   └── flashcards_screen.dart   # Pantalla 6: Flashcards
│   ├── services/                    # (Futuro) Servicios de IA
│   └── widgets/                     # (Futuro) Widgets reutilizables
├── android/
│   └── app/src/main/
│       └── AndroidManifest.xml      # Permisos Android
├── assets/
│   ├── models/                      # Modelos de IA (.tflite)
│   └── images/                      # Recursos gráficos
├── pubspec.yaml                     # Dependencias
├── README.md                        # Este archivo
└── GUIA_COMPLETA.md                 # Guía paso a paso
```

---

## 🔮 Roadmap Futuro

### Fase 1: Prototipo Funcional ✅ (Actual)
- [x] Interfaz de usuario completa
- [x] Base de datos SQLite
- [x] Sistema de flashcards
- [x] Historial de capturas

### Fase 2: Integración de IA (En desarrollo)
- [ ] Integrar YOLOv8-Nano para detección real
- [ ] Implementar MediaPipe para SLM
- [ ] Optimización con GPU/NPU
- [ ] Cuantización de modelos

### Fase 3: Mejoras de UX
- [ ] Animaciones avanzadas
- [ ] Modo oscuro
- [ ] Personalización de temas
- [ ] Soporte para tablets

### Fase 4: Expansión de Funciones
- [ ] Múltiples idiomas objetivo
- [ ] Estadísticas avanzadas
- [ ] Exportación de datos
- [ ] Sistema de logros/gamificación

---

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Para contribuir:

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

---

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo `LICENSE` para más detalles.

---

## 👨‍💻 Autor

**Tu Nombre**
- Email: tuemail@ejemplo.com
- GitHub: [@tuusuario](https://github.com/tuusuario)

---

## 🙏 Agradecimientos

- Flutter Team por el increíble framework
- TensorFlow Lite por la inferencia en edge
- Google Fonts por las tipografías
- Comunidad de Flutter por su apoyo

---

## 📞 Soporte

Si encuentras algún problema o tienes preguntas:

1. Revisa la [GUIA_COMPLETA.md](GUIA_COMPLETA.md)
2. Busca en [Issues](https://github.com/tuusuario/vision_lingo/issues)
3. Crea un nuevo Issue describiendo el problema

---

<div align="center">

**Hecho con ❤️ usando Flutter**

[⬆ Volver arriba](#-visionlingo---aprendizaje-de-idiomas-con-ia-edge)

</div>
