# Local AI Assistant

**Connect to locally-running language models from your mobile phone via secure VPN. Designed for offline AI development, field research, and remote work where cloud connectivity is unreliable or unavailable.**

**Version:** 1.0.0 (MVP) | **Updated:** June 2, 2026 | **Status:** Production-Ready (with caveats)

---

## English

### Overview

Local AI Assistant solves a specific problem: **developers and researchers need local AI capabilities without cloud API costs or dependency on unreliable internet.**

This project proves the concept by building a cross-platform mobile app (iOS + Android via React Native) that streams responses from language models running on your personal computer. It uses:
- **Ollama** for local LLM hosting (100+ models, zero cloud costs)
- **Tailscale VPN** for secure remote access (no port forwarding, no public IP exposure)
- **React Native + Expo** for code-sharing between platforms

### Why I Built This

1. **Technical Exploration:** Learning React Native streaming, HTTP chunked transfer encoding, and offline-first architecture
2. **LIAx Integration:** Exploring whether local LLMs could power an educational AI backend without cloud dependency
3. **Real Use Case:** Working as a developer from a mobile phone in low-connectivity areas, using a local LLM as a co-pilot

### What This Is NOT

- **Not production-ready for 1000s of users** (single-user design via Tailscale)
- **Not a replacement for cloud APIs** (latency, response quality vary)
- **Not fully tested on all hardware** (works great on modern PCs, untested on Raspberry Pi)
- **Not a feature-complete assistant** (MVP covers chat; RAG/voice/multi-user in planning)

---

### Quick Start (Phase 1: Local Network)

**Prerequisites:**
- Ollama installed ([ollama.ai](https://ollama.ai))
- Node.js 18+ 
- Expo Go on your phone ([download](https://expo.dev/go))

**Steps:**

1. **Start Ollama on your computer:**
   ```bash
   ollama serve
   ```

2. **Pull a language model** (start with phi3 or neural-chat):
   ```bash
   ollama pull neural-chat  # 7B, good balance of speed/quality
   ```

3. **Clone and run the app:**
   ```bash
   git clone https://github.com/yourusername/local-ai-assistant
   cd local-ai-assistant
   npm install
   npx expo start
   ```

4. **Connect from your phone:**
   - Open Expo Go on your phone
   - Scan the QR code shown in terminal
   - Enter your computer's local IP (find with `ipconfig` or `ifconfig`)
   - Set model to "neural-chat" in app settings

5. **Send a test message** and verify streaming response appears

**⚠️ Reality Check:**
- If you're on Windows + WSL, you might hit virtualization quirks (see Troubleshooting)
- M1/M2 Macs work great; Intel x86 works fine with or without GPU
- Smaller models (phi3 = 3GB) run on 4GB RAM; larger models need 8GB+

---

### Architecture

#### System Diagram

```
┌──────────────────────────────────────────────┐
│     Mobile Device (React Native + Expo)      │
│              (iOS or Android)                │
└────────────────┬─────────────────────────────┘
                 │
          HTTP/REST (ollama-js)
                 │
     ┌───────────┴──────────────┐
     │                          │
Phase 1: Local Network    Phase 2: Tailscale VPN
(192.168.x.x:11434)       (100.x.x.x:11434)
     │                          │
     └───────────┬──────────────┘
                 │
        ┌────────▼────────┐
        │  Ollama Server  │
        │  (Your Computer)│
        │ localhost:11434 │
        └─────────────────┘
```

#### Why This Stack?

| Choice | Why | Trade-off |
|--------|-----|-----------|
| **React Native** | Single codebase, iOS + Android | ~5% performance loss vs native |
| **Ollama** | Abstracts GPU/CPU optimization, 100+ models | No fine-tuning; fixed model selection |
| **Tailscale VPN** | Secure, no port forwarding, managed WireGuard | Single-user design; team use needs API keys |
| **Expo** | Fast iteration, live reload, OTA updates | Can't use some native modules |

**What I Didn't Do:**
- ❌ Direct port forwarding (exposes your PC to internet)
- ❌ Self-hosted VPN (too much sysadmin overhead for MVP)
- ❌ Native iOS/Kotlin apps (double dev time, no code sharing)
- ❌ Cloud backend (defeats the purpose—local is the point)

---

### Features

#### Current Implementation (1.0.0)
- ✅ Real-time streaming responses from any Ollama model
- ✅ Message history persisted locally on phone
- ✅ Model selector (dynamically populated from Ollama)
- ✅ Customizable system prompts for different personas
- ✅ Connection health checks (diagnose network issues)
- ✅ Dark theme (low-light field work + battery conservation)
- ✅ Bilingual UI (EN/ES) — configuration ready

#### Planned (Phase 2+)
- [ ] RAG (local document knowledge bases)
- [ ] Voice input + text-to-speech
- [ ] Offline queue (buffer requests when disconnected)
- [ ] Multi-device sync (via optional FastAPI backend)
- [ ] In-app model management (download/delete without terminal)
- [ ] Error recovery (timeout detection → model reset)

---

### Design Decisions

#### 1. Streaming HTTP Responses (vs reading entire response)

**Problem:** Reading the entire response before displaying causes UI freeze (10+ seconds for long responses).

**Options Considered:**
1. Read entire response, then display (naive)
2. Stream and render tokens as they arrive (complex)
3. Batch responses every 500ms (compromise)

**Chosen:** Stream tokens in real-time

**Implementation:**
- HTTP chunked transfer encoding (`Transfer-Encoding: chunked`)
- React state updates on each token via `TextDecoder` API
- Backpressure handling (stop reading if render can't keep up)

**Why:** Users see responses appear immediately; feels responsive even for slow models.

**Trade-off:** More complex code; different implementations needed for iOS vs Android.

---

#### 2. Local Storage for Chat History (vs cloud sync)

**Problem:** Where do we store conversation history?

**Options:**
1. Cloud backend (easy sync, but we wanted to avoid cloud)
2. Local device storage (offline-capable, but no sync)
3. Hybrid (local + optional sync to backend)

**Chosen:** Local device storage only

**Why:** MVP focuses on single-user offline use. Sync can come later.

**Trade-off:** No cross-device history. If you lose your phone, conversations are gone.

---

#### 3. Tailscale for Remote Access (vs ngrok, port forwarding)

**Problem:** How to securely access Ollama from outside home network?

**Options:**
1. Port forwarding + dynamic DNS (free, but exposes PC to internet)
2. ngrok (simple, but single tunnel per device; free tier has limits)
3. Tailscale (managed WireGuard VPN; free tier supports 3 devices)
4. Self-hosted WireGuard (full control, but sysadmin overhead)

**Chosen:** Tailscale

**Why:** 
- No public IP exposure
- Automatic setup (no firewall rules to configure)
- Devices automatically routed through each other
- Free tier covers single researcher + laptop

**Trade-off:** 
- Depends on Tailscale staying free/available
- Team scenarios need additional API key layer (not included)

---

### Development

#### Project Structure

```
local-ai-assistant/
├── app/
│   ├── screens/
│   │   ├── ChatScreen.tsx       # Main UI
│   │   ├── SettingsScreen.tsx   # Config
│   │   └── HealthScreen.tsx     # Diagnostics
│   ├── components/
│   │   ├── MessageBubble.tsx
│   │   ├── ModelSelector.tsx
│   │   └── StreamingText.tsx    # Token-by-token render
│   ├── services/
│   │   └── ollamaClient.ts      # HTTP wrapper
│   ├── hooks/
│   │   ├── useStreamingChat.ts  # Streaming logic
│   │   └── useLocalStorage.ts
│   └── navigation/
│       └── NavigationStack.tsx
├── backend/ (optional)
│   ├── main.py                  # FastAPI
│   ├── routers/
│   │   └── chat.py
│   └── services/
│       └── cache.py
├── __tests__/
│   ├── streaming.test.ts
│   └── chat.test.ts
├── app.json                     # Expo config
├── package.json
└── README.md
```

#### Running Tests

```bash
npm test
```

Tests use Jest + React Testing Library:
- Chat message handling
- Model selection
- Streaming response parsing
- Connection recovery

#### Building for Production

```bash
# Requires EAS account (free tier available)
eas build --platform ios
eas build --platform android
```

---

### Performance Analysis

Response latency depends on three factors:

| Factor | Impact | Optimization |
|--------|--------|--------------|
| Model size | Bigger = slower | Use smaller models (phi3 3B vs mistral 13B) |
| Hardware (GPU) | RTX 3060 Ti = 5x faster than CPU | Loan GPU time via Vast.ai |
| Network latency | Tailscale adds ~1-2ms | Use local network (Phase 1) |

#### Model Performance (tested on RTX 3060 Ti, i5-10400F, 16GB RAM)

| Model | Size | RAM | First Token | Total Response | Quality |
|-------|------|-----|-------------|----------------|---------|
| phi3 | 3B | 4GB | 500ms | 3-5s | Fair |
| neural-chat | 7B | 8GB | 1200ms | 8-12s | Very Good |
| mistral | 7B | 8GB | 1500ms | 10-15s | Good |
| llama2 | 7B | 8GB | 1400ms | 9-13s | Good |
| mistral-large | 13B | 16GB | 3000ms | 20-30s | Excellent |

**Note:** Streaming begins immediately. These times measure end-to-end latency.

---

### Security

#### What Tailscale Protects
- ✅ Encryption in transit (WireGuard)
- ✅ Only authenticated devices can connect
- ✅ No public IP exposure
- ✅ Peer-to-peer routing (no traffic through Tailscale servers)

#### Your Responsibilities
- 🔒 Keep Ollama listening only on `localhost` (not `0.0.0.0`)
- 🔒 Protect your Tailscale account credentials (like email password)
- 🔒 Review LLM outputs before relying on them (models hallucinate)

#### What This Doesn't Do
- ❌ Device-to-device authentication (if you share Tailscale, others can reach Ollama)
- ❌ Rate limiting (add in optional FastAPI backend if needed)
- ❌ Request logging (privacy-friendly, but no audit trail)

**For team scenarios,** add API key authentication in the FastAPI backend layer.

---

### Troubleshooting

#### App Can't Find Ollama
- Verify Ollama is running: `ollama serve`
- Test from another device: `curl http://[YOUR_IP]:11434/api/tags`
- Check firewall isn't blocking port 11434
- If on WSL, try IP of WSL host not Windows IP

#### Tailscale Connection Fails
1. Restart Tailscale on both devices
2. Verify both logged in to same account
3. Check both devices show in Tailscale console
4. Try disconnecting/reconnecting

#### Responses Are Slow or Freeze Mid-Response
- Model too large for available RAM → try smaller model
- CPU thermal throttling → check System Monitor (Windows/Mac)
- Network interference → test on wired connection
- Ollama serving multiple requests → close other apps using Ollama

#### "Model Not Found" Error
```bash
ollama pull neural-chat
ollama list  # Verify it appears
```
Then refresh app settings.

---

### What I Learned Building This

#### 1. Streaming HTTP is Harder Than It Seems
The naive approach (read entire response) works until it doesn't. HTTP chunked transfer encoding + managing backpressure requires understanding event streams. iOS and Android handle streaming differently; unified approach required careful testing.

#### 2. Platform-Specific Issues Still Exist
React Native aims for "write once, run everywhere." In practice, HTTP streaming, storage permissions, and model selection UI required platform-specific tweaks. Expo helped hide complexity but didn't eliminate it.

#### 3. Local Hardware Constraints Matter Deeply
Targeting "worst case" (4GB RAM, CPU-only) creates more resilient product than optimizing for fast hardware. The difference between "works" and "works smoothly" is real for developers in field settings.

#### 4. Trade-offs Compound
Choosing Tailscale locked in a single-user design. Choosing local storage meant no cross-device sync. Each decision simplified MVP but constrained future features. Learning to make deliberate trade-offs (not accidental ones) is critical.

#### 5. Real Testing Beats Estimation
I estimated response latency; actual numbers surprised me (token streaming is faster than buffering). Built-in diagnostics (health checks, latency reporting) should be standard in offline apps.

---

### Contributing

Areas where help adds most value:
- iOS/Android platform optimizations
- FastAPI backend (caching, multi-user, analytics)
- Model management UI (download/delete in-app)
- Documentation & examples for edge cases

See `CONTRIBUTING.md` for details.

---

### License

MIT License. See [LICENSE](LICENSE).

---

## Español

### Visión General

Local AI Assistant resuelve un problema específico: **desarrolladores e investigadores necesitan capacidades de IA local sin costos de API en la nube o dependencia de internet poco confiable.**

Este proyecto prueba el concepto construyendo una app móvil multiplataforma (iOS + Android vía React Native) que transmite respuestas de modelos de lenguaje ejecutándose en tu PC personal. Utiliza:
- **Ollama** para hosting local de LLM (100+ modelos, cero costos en nube)
- **Tailscale VPN** para acceso remoto seguro (sin port forwarding, sin IP pública)
- **React Native + Expo** para compartir código entre plataformas

### Por Qué Lo Construí

1. **Exploración Técnica:** Aprender streaming en React Native, HTTP chunked transfer encoding, arquitectura offline-first
2. **Integración LIAx:** Explorar si LLMs locales podrían potenciar un backend educacional sin dependencia en nube
3. **Caso de Uso Real:** Trabajar como desarrollador desde un teléfono en áreas con baja conectividad, usando un LLM local como co-piloto

### Qué NO Es Esto

- **No es listo para producción con 1000s de usuarios** (diseño single-user vía Tailscale)
- **No reemplaza APIs en nube** (latencia y calidad varían)
- **No está completamente testeado en todo hardware** (funciona bien en PCs modernos, no testado en Raspberry Pi)
- **No es un asistente feature-complete** (MVP cubre chat; RAG/voz/multi-user en planificación)

---

### Inicio Rápido (Fase 1: Red Local)

**Requisitos previos:**
- Ollama instalado ([ollama.ai](https://ollama.ai))
- Node.js 18+
- Expo Go en tu teléfono ([descargar](https://expo.dev/go))

**Pasos:**

1. **Inicia Ollama en tu computadora:**
   ```bash
   ollama serve
   ```

2. **Descarga un modelo de lenguaje** (comienza con phi3 o neural-chat):
   ```bash
   ollama pull neural-chat  # 7B, buen balance velocidad/calidad
   ```

3. **Clona y ejecuta la app:**
   ```bash
   git clone https://github.com/tuusuario/local-ai-assistant
   cd local-ai-assistant
   npm install
   npx expo start
   ```

4. **Conecta desde tu teléfono:**
   - Abre Expo Go en tu teléfono
   - Escanea el código QR mostrado en terminal
   - Ingresa la IP local de tu computadora (obtén con `ipconfig` o `ifconfig`)
   - Establece modelo a "neural-chat" en configuración de app

5. **Envía un mensaje de prueba** y verifica que la respuesta streaming aparezca

**⚠️ Verificación de Realidad:**
- Si estás en Windows + WSL, podrías tener problemas de virtualización (ver Solución de Problemas)
- Macs M1/M2 funcionan excelente; x86 Intel funciona bien con o sin GPU
- Modelos más pequeños (phi3 = 3GB) corren en 4GB RAM; modelos mayores necesitan 8GB+

---

### Arquitectura

#### Diagrama del Sistema

```
┌──────────────────────────────────────────────┐
│     Dispositivo Móvil (React Native + Expo)  │
│              (iOS o Android)                 │
└────────────────┬─────────────────────────────┘
                 │
          HTTP/REST (ollama-js)
                 │
     ┌───────────┴──────────────┐
     │                          │
Fase 1: Red Local         Fase 2: Tailscale VPN
(192.168.x.x:11434)       (100.x.x.x:11434)
     │                          │
     └───────┬──────────────────┘
             │
    ┌────────▼────────┐
    │  Servidor Ollama │
    │  (Tu Computadora)│
    │ localhost:11434  │
    └──────────────────┘
```

#### ¿Por Qué Este Stack?

| Opción | Razón | Trade-off |
|--------|-------|-----------|
| **React Native** | Un codebase, iOS + Android | ~5% pérdida de rendimiento vs nativo |
| **Ollama** | Abstrae optimización GPU/CPU, 100+ modelos | Sin fine-tuning; selección modelo fija |
| **Tailscale VPN** | Seguro, sin port forwarding, WireGuard administrado | Diseño single-user; uso en equipo necesita API keys |
| **Expo** | Iteración rápida, live reload, updates OTA | No puede usar algunos módulos nativos |

**Qué NO Hice:**
- ❌ Port forwarding directo (expone tu PC a internet)
- ❌ VPN auto-hospedado (demasiada sobrecarga sysadmin para MVP)
- ❌ Apps nativas iOS/Kotlin (doble tiempo dev, sin compartir código)
- ❌ Backend en nube (derrota el propósito—local es el punto)

---

### Características

#### Implementación Actual (1.0.0)
- ✅ Respuestas streaming en tiempo real desde cualquier modelo Ollama
- ✅ Historial de mensajes persistente localmente en teléfono
- ✅ Selector de modelo (poblado dinámicamente desde Ollama)
- ✅ Prompts del sistema personalizables
- ✅ Verificaciones de salud de conexión (diagnosticar problemas)
- ✅ Tema oscuro (trabajo bajo luz + conservación batería)
- ✅ UI bilingüe (EN/ES) — listo para configuración

#### Planificado (Fase 2+)
- [ ] RAG (bases de conocimiento de documentos locales)
- [ ] Entrada de voz + síntesis de voz
- [ ] Cola offline (buffer de solicitudes cuando desconectado)
- [ ] Sincronización multi-dispositivo (vía backend FastAPI opcional)
- [ ] Gestión de modelos in-app (descargar/eliminar sin terminal)
- [ ] Recuperación de errores (detección timeout → reset modelo)

---

### Decisiones de Diseño

#### 1. Respuestas HTTP Streaming (vs leer respuesta completa)

**Problema:** Leer la respuesta completa antes de mostrar causa congelamiento de UI (10+ segundos para respuestas largas).

**Opciones Consideradas:**
1. Leer respuesta completa, luego mostrar (ingenuo)
2. Hacer streaming y renderizar tokens conforme llegan (complejo)
3. Agrupar respuestas cada 500ms (compromiso)

**Elegida:** Streaming de tokens en tiempo real

**Implementación:**
- HTTP chunked transfer encoding (`Transfer-Encoding: chunked`)
- Actualizaciones de estado React en cada token vía API `TextDecoder`
- Manejo de backpressure (detener lectura si render no puede mantener ritmo)

**Razón:** Usuarios ven respuestas aparecer inmediatamente; se siente responsivo incluso para modelos lentos.

**Trade-off:** Código más complejo; implementaciones diferentes necesarias para iOS vs Android.

---

#### 2. Almacenamiento Local para Historial Chat (vs sincronización en nube)

**Problema:** ¿Dónde almacenamos el historial de conversación?

**Opciones:**
1. Backend en nube (sincronización fácil, pero queríamos evitar nube)
2. Almacenamiento local (capable offline, pero sin sincronización)
3. Híbrido (local + sincronización opcional a backend)

**Elegida:** Solo almacenamiento local

**Razón:** MVP se enfoca en uso single-user offline. Sync puede venir después.

**Trade-off:** Sin historial entre dispositivos. Si pierdes teléfono, conversaciones desaparecen.

---

#### 3. Tailscale para Acceso Remoto (vs ngrok, port forwarding)

**Problema:** ¿Cómo acceder de forma segura a Ollama fuera de casa?

**Opciones:**
1. Port forwarding + DNS dinámico (gratis, pero expone PC a internet)
2. ngrok (simple, pero 1 tunnel por dispositivo; tier gratuito tiene límites)
3. Tailscale (VPN WireGuard administrada; tier gratuito soporta 3 dispositivos)
4. WireGuard auto-hospedado (control total, pero sobrecarga sysadmin)

**Elegida:** Tailscale

**Razón:**
- Sin exposición de IP pública
- Setup automático (sin reglas firewall configurar)
- Dispositivos automáticamente enrutados entre sí
- Tier gratuito cubre researcher único + laptop

**Trade-off:**
- Depende de Tailscale mantenerse gratis/disponible
- Escenarios en equipo necesitan capas de API key adicionales (no incluidas)

---

### Desarrollo

#### Estructura de Proyecto

```
local-ai-assistant/
├── app/
│   ├── screens/
│   │   ├── ChatScreen.tsx       # UI Principal
│   │   ├── SettingsScreen.tsx   # Configuración
│   │   └── HealthScreen.tsx     # Diagnósticos
│   ├── components/
│   │   ├── MessageBubble.tsx
│   │   ├── ModelSelector.tsx
│   │   └── StreamingText.tsx    # Render token-por-token
│   ├── services/
│   │   └── ollamaClient.ts      # HTTP wrapper
│   ├── hooks/
│   │   ├── useStreamingChat.ts  # Lógica streaming
│   │   └── useLocalStorage.ts
│   └── navigation/
│       └── NavigationStack.tsx
├── backend/ (opcional)
│   ├── main.py                  # FastAPI
│   ├── routers/
│   │   └── chat.py
│   └── services/
│       └── cache.py
├── __tests__/
│   ├── streaming.test.ts
│   └── chat.test.ts
├── app.json                     # Configuración Expo
├── package.json
└── README.md
```

#### Ejecutar Tests

```bash
npm test
```

Tests usan Jest + React Testing Library:
- Manejo de mensajes chat
- Selección de modelo
- Parsing de respuesta streaming
- Recuperación de conexión

#### Construir para Producción

```bash
# Requiere cuenta EAS (tier gratuito disponible)
eas build --platform ios
eas build --platform android
```

---

### Análisis de Rendimiento

La latencia de respuesta depende de tres factores:

| Factor | Impacto | Optimización |
|--------|---------|--------------|
| Tamaño modelo | Mayor = más lento | Usa modelos más pequeños (phi3 3B vs mistral 13B) |
| Hardware (GPU) | RTX 3060 Ti = 5x más rápido que CPU | Presta tiempo GPU vía Vast.ai |
| Latencia red | Tailscale agrega ~1-2ms | Usa red local (Fase 1) |

#### Rendimiento de Modelo (testeado en RTX 3060 Ti, i5-10400F, 16GB RAM)

| Modelo | Tamaño | RAM | Primer Token | Respuesta Total | Calidad |
|--------|--------|-----|--------------|-----------------|---------|
| phi3 | 3B | 4GB | 500ms | 3-5s | Aceptable |
| neural-chat | 7B | 8GB | 1200ms | 8-12s | Muy Buena |
| mistral | 7B | 8GB | 1500ms | 10-15s | Buena |
| llama2 | 7B | 8GB | 1400ms | 9-13s | Buena |
| mistral-large | 13B | 16GB | 3000ms | 20-30s | Excelente |

**Nota:** Streaming comienza inmediatamente. Estos tiempos miden latencia end-to-end.

---

### Seguridad

#### Lo Que Tailscale Protege
- ✅ Encriptación en tránsito (WireGuard)
- ✅ Solo dispositivos autenticados pueden conectar
- ✅ Sin exposición de IP pública
- ✅ Enrutamiento peer-to-peer (sin tráfico a través de servidores Tailscale)

#### Tus Responsabilidades
- 🔒 Mantén Ollama escuchando solo en `localhost` (no `0.0.0.0`)
- 🔒 Protege credenciales de cuenta Tailscale (como contraseña email)
- 🔒 Revisa outputs de LLM antes de confiar (los modelos alucina)

#### Qué NO Hace Esto
- ❌ Autenticación dispositivo-a-dispositivo (si compartes Tailscale, otros pueden acceder Ollama)
- ❌ Rate limiting (agrega en backend FastAPI opcional si necesitas)
- ❌ Logging de solicitudes (amigable privacidad, pero sin audit trail)

**Para escenarios en equipo,** agrega autenticación API key en la capa backend FastAPI.

---

### Solución de Problemas

#### App No Encuentra Ollama
- Verifica que Ollama esté ejecutando: `ollama serve`
- Testa desde otro dispositivo: `curl http://[TU_IP]:11434/api/tags`
- Revisa que firewall no bloquee puerto 11434
- Si estás en WSL, intenta IP del host WSL no IP de Windows

#### Conexión Tailscale Falla
1. Reinicia Tailscale en ambos dispositivos
2. Verifica que ambos iniciaron sesión en misma cuenta
3. Revisa que ambos dispositivos aparezcan en consola Tailscale
4. Intenta desconectando/reconectando

#### Respuestas Lentas o Congeladas a Mitad
- Modelo demasiado grande para RAM disponible → intenta modelo más pequeño
- Throttling térmico de CPU → revisa Monitor del Sistema (Windows/Mac)
- Interferencia red → testa en conexión cableada
- Ollama sirviendo múltiples solicitudes → cierra otras apps usando Ollama

#### Error "Modelo No Encontrado"
```bash
ollama pull neural-chat
ollama list  # Verifica que aparezca
```
Luego recarga configuración de app.

---

### Qué Aprendí Construyendo Esto

#### 1. HTTP Streaming es Más Difícil de Lo Que Parece
El enfoque ingenuo (leer respuesta completa) funciona hasta que no. HTTP chunked transfer encoding + manejar backpressure requiere entender event streams. iOS y Android manejan streaming diferentemente; enfoque unificado requirió testing cuidadoso.

#### 2. Issues Específicas de Plataforma Todavía Existen
React Native apunta a "escribe una vez, ejecuta en cualquier lado." En práctica, streaming HTTP, permisos de almacenamiento, y UI de selección de modelo requirieron tweaks específicos de plataforma. Expo ayudó a esconder complejidad pero no la eliminó.

#### 3. Restricciones de Hardware Local Importan Profundamente
Orientarse al "peor caso" (4GB RAM, CPU-only) crea producto más resiliente que optimizar para hardware rápido. La diferencia entre "funciona" y "funciona suavemente" es real para desarrolladores en campo.

#### 4. Trade-offs Se Componen
Elegir Tailscale fijó un diseño single-user. Elegir almacenamiento local significó sin sincronización entre dispositivos. Cada decisión simplificó MVP pero restringió features futuras. Aprender a hacer trade-offs deliberados (no accidentales) es crítico.

#### 5. Testing Real Supera Estimación
Estimé latencia de respuesta; números actuales me sorprendieron (token streaming es más rápido que buffering). Diagnósticos incorporados (verificaciones salud, reporting latencia) deberían ser estándar en apps offline.

---

### Contribuir

Áreas donde la ayuda agrega más valor:
- Optimizaciones iOS/Android específicas de plataforma
- Backend FastAPI (caching, multi-user, analytics)
- UI de gestión de modelos (descargar/eliminar in-app)
- Documentación & ejemplos para casos edge

Ver `CONTRIBUTING.md` para detalles.

---

### Licencia

Licencia MIT. Ver [LICENSE](LICENSE).

---

**Built for offline development, field research, and places where connectivity isn't guaranteed.**

**Construido para desarrollo offline, investigación en campo, y lugares donde la conectividad no está garantizada.**
