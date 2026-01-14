# Interfaz Gestual de Control Musical y Búsqueda mediante LSP 🤟🎶

**Este proyecto interpreta gestos manuales y el alfabeto del Lenguaje de Señas Peruano (LSP)** para controlar la reproducción y búsqueda de música en Spotify. Utiliza visión por computadora y aprendizaje automático para ofrecer una alternativa accesible y manos libres para interactuar con Spotify.

---

## 📋 Descripción General

El sistema permite a personas con discapacidades auditivas o del habla operar Spotify sin usar comandos de voz ni interfaces táctiles complejas. La solución se basa en una arquitectura de estados que distingue entre comandos directos de reproducción y un modo de búsqueda mediante deletreo gestual (LSP).

Principales funcionalidades:

- **Control de reproducción**: reproducir/pausar, saltar pista (skip) y ajustar volumen mediante gestos.
- **Búsqueda mediante LSP**: deletreo de canciones y artistas con gestos estáticos del alfabeto LSP para búsquedas.
- **Feedback por voz**: retroalimentación auditiva (Text-to-Speech) que informa sobre acciones realizadas.

---

## 🛠️ Tecnologías utilizadas

- **Lenguaje**: Python 3.10.4
- **Visión artificial**: MediaPipe (HandLandmarker), OpenCV
- **Machine Learning**: Scikit-learn (Random Forest)
- **Integración**: Spotipy (Spotify Web API)
- **Audio**: pyttsx3 para síntesis de voz

---

## 🚀 Requisitos y preparación

Requisitos previos:

1. Cámara web estándar (720p @ 30fps recomendado)
2. Cuenta de Spotify **Premium**
3. Python 3.10 o superior

Instalar dependencias:

```bash
pip install -r requirements.txt
```

---

## ⚙️ Configuración de la API de Spotify

1. Crea una aplicación en Spotify for Developers y obtén **Client ID** y **Client Secret**.
2. Configura la URI de redirección en el dashboard de Spotify:

```
http://127.0.0.1:8888/callback
```

3. Añade las credenciales en `src/spotipy/spotify_config.py`:

```python
CLIENT_ID = "<TU_CLIENT_ID>"
CLIENT_SECRET = "<TU_CLIENT_SECRET>"
REDIRECT_URI = "http://127.0.0.1:8888/callback"
```

> ⚠️ **No** compartas tus credenciales públicamente.

---

## 💻 Estructura del proyecto

Archivo y carpetas principales:

- `src/data_collection/capture_letter.py` — Recolección de datos y generación de CSVs con landmarks normalizados.
- `src/training/train_model.py` — Entrenamiento del modelo Random Forest.
- `src/inference/run_inference.py` — Detección de gestos en tiempo real para control de reproducción.
- `src/search_mode.py` — Lógica de estados, integración con Spotify y síntesis de voz (modo búsqueda y control).
- `src/spotipy/spotify_auth.py` — Autenticación con Spotify.
- `src/spotipy/spotify_config.py` — Configuración de credenciales y scope.

---

## 📌 Uso rápido

1. Recolecta datos (si necesitas ampliar el dataset):

```bash
python src/data_collection/capture_letter.py
```

2. Entrena el modelo:

```bash
python src/training/train_model.py
```

3. Ejecuta la inferencia en tiempo real:

```bash
python src/inference/run_inference.py
```

4. Ejecuta el modo búsqueda / integración con Spotify:

```bash
python src/search_mode.py
```

---

## 📊 Metodología

El sistema normaliza espacialmente los puntos (landmarks) de la mano tomando la muñeca como punto de referencia. Esto hace que el reconocimiento sea robusto frente a la distancia y posición de la mano en el encuadre. Se utiliza un clasificador Random Forest entrenado sobre features normalizados para identificar gestos estáticos y dinámicos.

---

## 🎓 Créditos

**Autor:** Bravo Arredondo Cristhian Matías

**Asignatura:** Arquitectura de Computadoras – A

**Institución:** Universidad Nacional de San Agustín de Arequipa (UNSA)

© 2025 – Facultad de Producción y Servicios
Escuela Profesional de Ingeniería de Sistemas

---

## 📝 Licencia

Proyecto para fines académicos. Si deseas agregar una licencia oficial pública (MIT, GPL, etc.), indícalo y la incluiré.

---

¿Te gustaría que añada ejemplos de uso más detallados, capturas de pantalla o una sección de contribución? ✅