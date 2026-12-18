# Overview — Demonstração de eventos no vídeo (DASH)

Este documento resume o que é mostrado no vídeo de demonstração: a inicialização das aplicações e **eventos sendo disparados a partir do vídeo e exibido no navegador**.

## O que o vídeo mostra

1. **Geração do stream DASH** — o `scripts/ffmpeg-dash.sh` lê o `public/counter.mp4` em loop e gera os segmentos (`.m4s`) e o manifesto (`playlist_1080p.mpd`) em `public/dash/`.
2. **Início do BcastService** — o servidor sobe na porta `8081`, passa a servir o stream em `/live/dash/` e se conecta ao broker.
3. **Início do GingaDistrib** — o servidor sobe na porta `8080` e se conecta ao broker.
4. **Início do Go-Events** — Inicializa e se conecta ao broker.
5. **Abertura do vídeo no navegador** - o player carrega o manifesto `http://localhost:8081/live/dash/playlist_1080p.mpd`.
6. **Disparo do evento** — quando o vídeo chega ao ponto definido, o evento é disparado e aparece no navegador.

## Como o evento chega ao navegador

- Os eventos são definidos em `src/modules/live_stream/events.json`, cada um com um intervalo em segundos (`seg_start` … `seg_end`) e um payload (`action`):

  ```json
  {
    "seg_start": 0,
    "seg_end": 1,
    "action": { "name": "start", "description": "Luz Variando de Cores", "color": [147, 78, 26] }
  }
  ```

- Ao servir o `.mpd`, o servidor **injeta um `<EventStream>`** (`urn:mpeg:dash:event:2012`) no `<Period>`. Cada ação vira um `<Event>` com `presentationTime`, `duration` e o payload JSON.
- O player lê esses eventos do manifesto e os dispara na linha do tempo do vídeo, o que permite exibi-los no navegador.
