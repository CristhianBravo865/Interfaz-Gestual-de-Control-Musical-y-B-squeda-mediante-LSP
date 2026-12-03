# Interfaz gestual de control musical y búsqueda mediante LSP

Controla Spotify con gestos de la mano y busca canciones deletreándolas con el alfabeto de la Lengua de Señas Peruana (LSP). Usa visión por computadora y un clasificador de machine learning para ofrecer una forma de interactuar con la música sin voz, sin teclado y sin pantalla táctil.

## Qué hace

- **Control de reproducción:** reproducir, pausar, saltar de pista y ajustar el volumen con gestos.
- **Búsqueda por deletreo:** escribir el nombre de una canción o un artista letra por letra con el alfabeto LSP.
- **Respuesta por voz:** anuncia cada acción con síntesis de voz, para que no haga falta mirar la pantalla.

El programa funciona como una máquina de estados que separa los comandos de reproducción del modo de búsqueda. Un gesto solo se acepta si se mantiene durante 1,5 segundos, lo que evita activaciones accidentales.

## Cómo funciona

1. **Detección:** MediaPipe HandLandmarker localiza los 21 puntos de la mano en cada fotograma de la cámara.
2. **Normalización:** los puntos se expresan respecto a la muñeca, así el reconocimiento no depende de la distancia ni de la posición de la mano en la imagen.
3. **Clasificación:** un modelo Random Forest, entrenado con capturas propias de cada letra y gesto, identifica la seña.
4. **Acción:** según el estado del programa, la seña se convierte en un comando de reproducción o en una letra de la búsqueda, que se envía a Spotify mediante su API web.

## Tecnologías

| Área | Herramientas |
|---|---|
| Lenguaje | Python 3.10 |
| Visión por computadora | MediaPipe (HandLandmarker), OpenCV |
| Machine learning | scikit-learn (Random Forest), pandas, NumPy |
| Integración | Spotipy (Spotify Web API) |
| Voz | pyttsx3 |

## Requisitos

- Python 3.10 o superior
- Una cámara web (se recomienda 720p a 30 fps)
- Una cuenta de Spotify Premium, necesaria para controlar la reproducción desde la API

## Instalación

```bash
pip install -r requirements.txt
```

### Credenciales de Spotify

1. Crea una aplicación en [Spotify for Developers](https://developer.spotify.com/dashboard) y copia su Client ID y su Client Secret.
2. Registra esta URI de redirección en la aplicación: `http://127.0.0.1:8888/callback`
3. Completa `src/spotipy/spotify_config.py`:

```python
CLIENT_ID = "tu_client_id"
CLIENT_SECRET = "tu_client_secret"
REDIRECT_URI = "http://127.0.0.1:8888/callback"
```

No subas tus credenciales al repositorio. El token que genera Spotify se guarda en `.spotifycache`, que ya está en `.gitignore`.

## Uso

El repositorio incluye un modelo ya entrenado (`src/training/trained_model.pkl`), así que puedes empezar por el último paso.

```bash
# 1. (Opcional) Capturar más ejemplos de una letra. Pulsa "c" para capturar.
python src/data_collection/capture_letter.py --letter A --total 200

# 2. (Opcional) Volver a entrenar el modelo con los datos capturados
python src/training/train_model.py

# 3. Probar el reconocimiento de gestos en tiempo real, sin Spotify
python src/inference/run_inference.py

# 4. Ejecutar la aplicación completa con Spotify
python src/spotipy/search_mode.py
```

## Estructura

```
src/
├── data_collection/
│   ├── capture_letter.py      # captura de ejemplos y guardado de puntos normalizados en CSV
│   ├── data/raw/              # dataset: un CSV por letra o gesto
│   └── hand_landmarker/       # modelo de detección de manos de MediaPipe
├── training/
│   ├── train_model.py         # entrenamiento del Random Forest
│   └── trained_model.pkl      # modelo entrenado
├── inference/
│   └── run_inference.py       # reconocimiento en tiempo real
└── spotipy/
    ├── search_mode.py         # aplicación principal: estados, Spotify y voz
    ├── spotify_auth.py        # autenticación con Spotify
    └── spotify_config.py      # credenciales y permisos
```

## Contexto

Proyecto del curso Arquitectura de Computadoras, Escuela Profesional de Ingeniería de Sistemas, Universidad Nacional de San Agustín de Arequipa (UNSA), 2025.

**Autor:** Cristhian Matías Bravo Arredondo
