# Unmute Homelab Setup - Ollama Integration

This README documents the modifications made to Unmute for running with Ollama in a homelab environment using remote Docker contexts.

## 🏠 Homelab Architecture

### Network Setup
- **Homelab Host**: `192.168.178.70` (bm3090)
- **Docker Context**: Remote Docker daemon via SSH
- **Ollama Server**: Running on homelab host at port 11434
- **Access Method**: SSH tunnel for microphone access

### Services & Ports
- **Web UI**: `192.168.178.70:3090` (via SSH tunnel → `localhost:3090`)
- **Backend API**: `192.168.178.70:3091` 
- **TTS Service**: `192.168.178.70:3092`
- **STT Service**: `192.168.178.70:3093`
- **Ollama API**: `192.168.178.70:11434`

## 📁 Key Files Modified

### 1. `docker-compose-ollama.yml`
- **New compose file** for Ollama integration
- **Removed VLLM service** - using external Ollama instead
- **Added port mappings** for external access (3090-3093 range)
- **Configured external IP variable** with defaults
- **Fixed volume mounts** for remote Docker context
- **Updated CORS settings** for remote access

### 2. `unmute/main_websocket.py` 
- **Added CORS origins** for external IP access
- **Dynamic CORS configuration** using `EXTERNAL_IP` environment variable
- **Import fix** for `os` module

### 3. `frontend/hot-reloading.Dockerfile`
- **Added source code copying** during build (no volume mounts for remote Docker)
- **Self-contained container** approach for remote deployment

### 4. `CLAUDE.md`
- **Added comprehensive documentation** for future development
- **Included Docker deployment commands** and architecture overview

## 🚀 How to Run in Your Homelab

### Prerequisites
1. **Docker host** with NVIDIA GPU support
2. **Ollama** running on the Docker host
3. **Docker context** configured for remote host
4. **Hugging Face token** for speech models

### Setup Steps

#### 1. Environment Setup
```bash
# Set required environment variables
export HUGGING_FACE_HUB_TOKEN=hf_your_token_here
export EXTERNAL_IP=192.168.178.70  # Optional - defaults to this IP

# Verify Docker context
docker context list
# Should show bm3090 context configured
```

#### 2. Ollama Model Setup
```bash
# Pull required model on homelab host
ollama pull gpt-oss:20b  # or llama3.2:1b, mistral:latest
```

#### 3. Deploy Unmute
```bash
# Clone and switch to branch
git checkout tinker-ollama

# Deploy services
docker --context bm3090 compose -f docker-compose-ollama.yml up --build
```

#### 4. Access Setup
```bash
# SSH tunnel for microphone access (required for HTTPS microphone policy)
ssh -N -L 3090:localhost:3090 sojoner@bm3090

# Access web UI
open http://localhost:3090
```

### Configuration Options

#### LLM Model Selection
Edit `docker-compose-ollama.yml`:
```yaml
environment:
  - KYUTAI_LLM_MODEL=gpt-oss:20b      # Current: 20B parameter model
  # - KYUTAI_LLM_MODEL=llama3.2:1b    # Alternative: Smaller, faster
  # - KYUTAI_LLM_MODEL=mistral:latest  # Alternative: 7B parameter
```

#### External IP Configuration  
```yaml
environment:
  - EXTERNAL_IP=your.homelab.ip.here  # Override default
```

## 🔧 Technical Changes Summary

### Docker Architecture Changes
- **Remote Docker context**: All containers run on homelab host
- **No volume mounts**: Source code baked into containers during build
- **External port exposure**: Services accessible from network
- **Host networking**: Backend connects to Ollama via `host.docker.internal`

### CORS & Security
- **Dynamic CORS origins**: Supports both localhost and external IP
- **Microphone access**: Requires HTTPS or localhost (SSH tunnel solution)
- **Network isolation**: Docker containers access host services properly

### Performance Optimizations
- **GPU distribution**: STT, TTS use GPU while LLM uses external Ollama
- **Efficient model loading**: 20B parameter model with good performance
- **Low latency**: ~8ms STT processing, real-time audio streaming

## 🛠️ Troubleshooting

### Common Issues

#### 1. "LLM: Down" Status
```bash
# Test Ollama connectivity from container
docker --context bm3090 exec unmute-backend-1 curl -s http://host.docker.internal:11434/v1/models

# Check available models
curl http://192.168.178.70:11434/api/tags
```

#### 2. Microphone Access Denied
- **Use Chrome browser** (better WebRTC support than Safari)
- **Access via SSH tunnel**: `http://localhost:3090` not direct IP
- **Check browser permissions** in site settings

#### 3. Service Health Check
```bash
# Check all service status
curl http://localhost:3090/api/v1/health

# Expected: {"tts_up":true,"stt_up":true,"llm_up":true,"voice_cloning_up":false,"ok":true}
```

## 📊 Performance Metrics

### Observed Performance
- **STT Latency**: ~8ms per processing step
- **LLM Response**: 13-169 words generated successfully
- **TTS Processing**: Real-time audio synthesis
- **End-to-end**: Conversation flow working smoothly

### Resource Usage
- **GPU Memory**: STT + TTS services using GPU
- **CPU**: Ollama LLM processing on host
- **Network**: WebSocket streaming for real-time audio

## 🎯 Usage Instructions

1. **Open Chrome** browser
2. **Navigate to**: `http://localhost:3090` (via SSH tunnel)
3. **Click "Connect"** button
4. **Allow microphone** access when prompted
5. **Speak clearly** - you'll see real-time transcription
6. **Listen** - AI responds with synthesized voice
7. **Enjoy conversation** with your homelab AI!

## 🔗 Links & References

- **Original Unmute**: https://github.com/kyutai-labs/unmute
- **Ollama**: https://ollama.ai
- **Docker Contexts**: https://docs.docker.com/engine/context/working-with-contexts/
- **Homelab Setup**: SSH-based remote Docker deployment

---

*Successfully integrated Unmute with Ollama for homelab voice AI conversations! 🎤✨*