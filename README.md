# SALRE TTS Service

Microservicio de Text-to-Speech con FastAPI y Docker, preparado para integración con Chatterbox Multilingual.

## 📁 Estructura del Proyecto

```
salre-tts-service/
├── main.py              # FastAPI application
├── requirements.txt     # Python dependencies
├── Dockerfile          # Docker image configuration
├── voices/             # Voice files directory
│   └── salre_default.wav  # Default brand voice (you must provide this)
└── README.md           # This file
```

## 🚀 Características

- **GET /health**: Health check endpoint
- **POST /tts**: Text-to-speech synthesis with voice cloning
- **Seguridad**: API key opcional via header `X-API-Key`
- **Validación**: Texto obligatorio, máximo 1200 caracteres
- **Caché**: Modelo y embeddings cargados UNA vez al iniciar
- **Docker Ready**: Imagen optimizada para producción

## 📋 Requisitos

- Python 3.11+
- Docker (opcional)
- Archivo de voz: `./voices/salre_default.wav`

## 🔧 Instalación Local

### 1. Instalar dependencias

```bash
cd salre-tts-service
pip install -r requirements.txt
```

### 2. Preparar archivo de voz

```bash
mkdir -p voices
# Copiar tu archivo salre_default.wav a ./voices/
```

### 3. Ejecutar servidor

```bash
# Opción 1: Python directo
python main.py

# Opción 2: Uvicorn con reload (desarrollo)
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

Servidor disponible en: `http://localhost:8000`

## 🐳 Docker

### Build

```bash
docker build -t salre-tts .
```

### Run (sin API key)

```bash
docker run -p 8000:8000 \
  -v $(pwd)/voices:/app/voices \
  salre-tts
```

### Run (con API key)

```bash
docker run -p 8000:8000 \
  -e TTS_API_KEY=tu_clave_secreta \
  -v $(pwd)/voices:/app/voices \
  salre-tts
```

### Docker Compose (opcional)

```yaml
version: '3.8'
services:
  tts:
    build: .
    ports:
      - "8000:8000"
    volumes:
      - ./voices:/app/voices
    environment:
      - TTS_API_KEY=tu_clave_secreta
    restart: unless-stopped
```

## 📡 API Endpoints

### Health Check

**Request:**
```bash
curl http://localhost:8000/health
```

**Response:**
```json
{
  "ok": true
}
```

### Text-to-Speech

**Request (sin API key):**
```bash
curl -X POST http://localhost:8000/tts \
  -H "Content-Type: application/json" \
  -d '{
    "text": "Hola, soy SALRE, tu asistente de cocina.",
    "lang": "es",
    "voice_id": "salre_default"
  }' \
  --output audio.wav
```

**Request (con API key):**
```bash
curl -X POST http://localhost:8000/tts \
  -H "Content-Type: application/json" \
  -H "X-API-Key: tu_clave_secreta" \
  -d '{
    "text": "Hello, I am SALRE, your cooking assistant.",
    "lang": "en",
    "voice_id": "salre_default"
  }' \
  --output audio.wav
```

**Request Body:**
```typescript
{
  "text": string,        // Required, 1-1200 characters
  "lang": string,        // Required, language code (e.g., "es", "en")
  "voice_id": string     // Optional, default: "salre_default"
}
```

**Response:**
- **200 OK**: Audio bytes (Content-Type: `audio/wav`)
- **400 Bad Request**: Texto vacío o demasiado largo
- **401 Unauthorized**: API key inválida o faltante
- **404 Not Found**: Voice ID no existe
- **500 Internal Server Error**: Error en síntesis

## 🔐 Seguridad

### API Key (Opcional)

Si defines la variable de entorno `TTS_API_KEY`, el servicio requerirá el header `X-API-Key` en todas las requests a `/tts`.

**Configurar API key:**
```bash
export TTS_API_KEY=mi_clave_super_secreta
python main.py
```

**Usar API key en requests:**
```bash
curl -X POST http://localhost:8000/tts \
  -H "X-API-Key: mi_clave_super_secreta" \
  -H "Content-Type: application/json" \
  -d '{"text": "Hola", "lang": "es"}'
```

## 🎙️ Agregar Voces Adicionales

1. Coloca archivos de audio (`.wav`, `.mp3`, `.flac`) en `./voices/`
2. El nombre del archivo (sin extensión) será el `voice_id`
3. Reinicia el servicio

**Ejemplo:**
```
voices/
  salre_default.wav    → voice_id: "salre_default"
  chef_mario.wav       → voice_id: "chef_mario"
  narrator.mp3         → voice_id: "narrator"
```

**Uso:**
```json
{
  "text": "Texto a sintetizar",
  "lang": "es",
  "voice_id": "chef_mario"
}
```

## 🔄 Integración con Chatterbox Multilingual

⚠️ **IMPORTANTE**: El código actual usa un **STUB** (audio silencioso) para funcionar sin Chatterbox instalado.

### Para integrar Chatterbox real:

#### 1. Instalar Chatterbox

```bash
# Opción A: Si está disponible en PyPI
pip install resemble-ai

# Opción B: Instalar desde GitHub
pip install git+https://github.com/resemble-ai/chatterbox-multilingual.git

# Opción C: Si requiere PyTorch
pip install torch torchaudio
```

#### 2. Actualizar `requirements.txt`

Descomenta las líneas correspondientes en `requirements.txt`:
```txt
resemble-ai==1.0.0
torch==2.1.0
torchaudio==2.1.0
```

#### 3. Reemplazar código STUB en `main.py`

Busca los comentarios `TODO: REPLACE WITH REAL CHATTERBOX IMPLEMENTATION` y reemplaza las funciones:

**a) `load_chatterbox_model()`**
```python
from chatterbox import ChatterboxMultilingual
import torch

device = "cuda" if torch.cuda.is_available() else "cpu"
logger.info(f"Loading Chatterbox Multilingual on {device}...")

model = ChatterboxMultilingual.from_pretrained(
    "resemble-ai/chatterbox-multilingual",
    device=device
)

logger.info("Chatterbox model loaded successfully")
return model
```

**b) `load_voice_embedding()`**
```python
import librosa

# Load audio file
audio, sr = librosa.load(audio_path, sr=22050)

# Extract embedding using Chatterbox
embedding = tts_model.extract_voice_embedding(audio, sample_rate=sr)

# Cache embedding
voice_embeddings[voice_id] = {
    "embedding": embedding,
    "path": audio_path
}
```

**c) `synthesize_speech_stub()` → `synthesize_speech()`**
```python
# Get cached voice embedding
voice_emb = voice_embeddings[voice_id]["embedding"]

# Synthesize speech using Chatterbox
audio_array = tts_model.synthesize(
    text=text,
    language=lang,
    voice_embedding=voice_emb,
    sample_rate=22050
)

# Convert to WAV bytes
import soundfile as sf
buffer = io.BytesIO()
sf.write(buffer, audio_array, 22050, format='WAV')
buffer.seek(0)
return buffer.read()
```

#### 4. Rebuild Docker image

```bash
docker build -t salre-tts .
```

## 🌍 Variables de Entorno

| Variable | Default | Descripción |
|----------|---------|-------------|
| `TTS_API_KEY` | `None` | Si se define, requiere header `X-API-Key` |
| `VOICE_DIR` | `./voices` | Directorio de archivos de voz |

## 📊 Logs

El servicio genera logs detallados:

```
2026-02-27 17:23:45 - __main__ - INFO - ==================================================
2026-02-27 17:23:45 - __main__ - INFO - Starting SALRE TTS Service
2026-02-27 17:23:45 - __main__ - INFO - ==================================================
2026-02-27 17:23:45 - __main__ - INFO - Loading TTS model...
2026-02-27 17:23:45 - __main__ - WARNING - Using STUB model - replace with real Chatterbox Multilingual implementation
2026-02-27 17:23:45 - __main__ - INFO - TTS model loaded (STUB)
2026-02-27 17:23:45 - __main__ - INFO - Loading voice embedding for 'salre_default' from ./voices/salre_default.wav
2026-02-27 17:23:45 - __main__ - INFO - Voice embedding cached for 'salre_default' (STUB)
2026-02-27 17:23:45 - __main__ - INFO - Service ready with 1 voice(s) loaded
2026-02-27 17:23:45 - __main__ - INFO - Voices available: ['salre_default']
2026-02-27 17:23:45 - __main__ - INFO - ==================================================
```

## 🐛 Troubleshooting

### Error: Voice file not found

**Problema**: `Voice file not found: ./voices/salre_default.wav`

**Solución**:
1. Verifica que el archivo existe: `ls -la voices/`
2. Verifica permisos: `chmod 644 voices/salre_default.wav`
3. En Docker, verifica el volumen: `-v $(pwd)/voices:/app/voices`

### Error: Unauthorized

**Problema**: `401 Unauthorized: Invalid or missing API key`

**Solución**:
- Si `TTS_API_KEY` está definido, agrega header: `-H "X-API-Key: tu_clave"`
- O desactiva API key: `unset TTS_API_KEY`

### Error: text cannot exceed 1200 characters

**Problema**: Texto demasiado largo

**Solución**: Divide el texto en chunks más pequeños (<1200 chars)

## 🚀 Producción

### Recomendaciones para producción:

1. **Usar GPU**: Configura `device="cuda"` en Chatterbox para mejor rendimiento
2. **Workers**: Aumentar workers en uvicorn (cuidado con memoria del modelo)
   ```bash
   uvicorn main:app --host 0.0.0.0 --port 8000 --workers 4
   ```
3. **Rate Limiting**: Agregar middleware de rate limiting
4. **Monitoring**: Integrar Prometheus/Grafana para métricas
5. **Secrets**: Usar secrets manager para `TTS_API_KEY` (AWS Secrets Manager, HashiCorp Vault)
6. **Load Balancer**: Usar nginx o traefik como reverse proxy
7. **Logging**: Configurar logging estructurado (JSON) para agregación

### Ejemplo de deployment con nginx:

```nginx
upstream tts_backend {
    server localhost:8000;
}

server {
    listen 80;
    server_name tts.salre.com;

    location / {
        proxy_pass http://tts_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        
        # Timeout para síntesis larga
        proxy_read_timeout 60s;
    }
}
```

## 📝 Testing

### Test básico con Python

```python
import requests

# Health check
response = requests.get("http://localhost:8000/health")
print(response.json())  # {"ok": true}

# TTS request
response = requests.post(
    "http://localhost:8000/tts",
    json={
        "text": "Hola, esto es una prueba.",
        "lang": "es",
        "voice_id": "salre_default"
    },
    headers={"X-API-Key": "tu_clave"} if API_KEY else {}
)

with open("output.wav", "wb") as f:
    f.write(response.content)

print("Audio guardado en output.wav")
```

## 📄 Licencia

Propiedad de SALRE.

## 🤝 Soporte

Para soporte técnico, contacta al equipo de desarrollo de SALRE.
