# Streaming entre dispositivos com GStreamer

**Disciplina:** Sistemas Multimídia (CMP1103) — PUC Goiás  
**Objetivo:** Transmitir e receber mídia em tempo real entre dois computadores na mesma rede local (Wi-Fi ou Ethernet direta).

- **Parte 1 (validação de rede):** vídeo de teste encapsulado em **MPEG-TS sobre UDP** (`x264enc ! h264parse ! mpegtsmux ! udpsink`) reproduzido no VLC.
- **Parte 2 (aplicação C):** evolução de [transmissor.c](transmissor.c) e [receptor.c](receptor.c) mantendo **RTP/UDP** (áudio L16 48 kHz mono, `pt=96`, 10 ms/pacote), sem IP fixo no código e com latência ajustável no `rtpjitterbuffer`.

> Atenção: o fluxo MPEG-TS/UDP da Parte 1 serve apenas para validar a rede com o VLC e **não** é compatível com o receptor RTP/UDP em C da Parte 2.

---

## Dependências e plugins

- **macOS (Homebrew / GStreamer.framework):**
  ```bash
  xcode-select --install
  brew install gstreamer pkgconf
  ```
- **Windows (MSYS2 UCRT64):**
  ```bash
  pacman -S --needed mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-pkgconf \
      mingw-w64-ucrt-x86_64-gstreamer mingw-w64-ucrt-x86_64-gst-plugins-base \
      mingw-w64-ucrt-x86_64-gst-plugins-good mingw-w64-ucrt-x86_64-gst-plugins-bad \
      mingw-w64-ucrt-x86_64-gst-plugins-ugly
  ```
- **Linux (Debian/Ubuntu):**
  ```bash
  sudo apt install gcc pkg-config libgstreamer1.0-dev gstreamer1.0-plugins-base \
      gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly
  ```

Verifique os plugins necessários (Parte 1 e Parte 2):

```bash
gst-inspect-1.0 x264enc && gst-inspect-1.0 mpegtsmux && gst-inspect-1.0 udpsink
gst-inspect-1.0 udpsrc && gst-inspect-1.0 rtpjitterbuffer && gst-inspect-1.0 rtpL16pay && gst-inspect-1.0 rtpL16depay
```

---

## Compilação

```bash
gcc servidor.c -o servidor $(pkg-config --cflags --libs gstreamer-1.0)
gcc cliente.c    -o cliente    $(pkg-config --cflags --libs gstreamer-1.0)
```

---

## Rede local, IP e firewall

1. Descubra o IPv4 do **receptor** na interface ativa:
   - **Windows:** `ipconfig`
   - **macOS:** `ipconfig getifaddr en0`
   - **Linux:** `ip addr`
2. Libere a porta **UDP 5000** (ou a porta configurada) no firewall do receptor.
3. Em rede Wi-Fi com isolamento entre clientes (comum em redes institucionais), use hotspot dedicado ou conexão Ethernet direta com IPs estáticos na mesma sub-rede (ex.: `192.168.10.1` e `192.168.10.2`, máscara `255.255.255.0`).

---

## Parte  de execução — Teste de rede com o Programa (MPEG-TS/UDP)
execute cada um com ./cliente e ./servidor
1. No **cliente**, insira a porta se precisar, já vem definida com 5000.
2. No **transmissor**, substitua `192.168.10.2` pelo IP real do receptor e execute.
---

