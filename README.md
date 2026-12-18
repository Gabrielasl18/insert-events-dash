# Go-Events

## Objetivo

O Go-Events monitora um manifesto MPEG-DASH (MPD), identifica eventos
interativos ativos e publica seus dados no broker MQTT. O serviço não insere
eventos no manifesto: ele lê a sinalização existente e a encaminha aos
assinantes.

## Contexto

O serviço recebe a URL do vídeo pelo MQTT e consulta periodicamente o MPD.
A posição da transmissão é estimada pelo último segmento anunciado no
manifesto, não pela posição exata de reprodução no receptor. Os eventos são
comparados com essa posição para determinar qual ação deve estar ativa.

## Arquitetura geral

```text
GingaDistrib                 Go-Events                         Receptor
     |                           |                                ^
     | URL do MPD via MQTT       | consulta HTTP ao MPD           |
     +-------------------------->+-----------------> BCastService |
                                 |                                |
                                 +---- MQTT: video/event -------->+
```

O broker MQTT intermedeia tanto o recebimento da URL quanto a publicação dos
eventos.

## Execução

Requisitos:

- Go 1.26.5 ou compatível, conforme `go.mod`.
- Broker MQTT acessível em `tcp://localhost:1883`.
- Manifesto MPD acessível por HTTP, contendo os eventos e a linha do tempo dos
  segmentos.

Na pasta `aop/go-events`, execute:

```sh
go run .
```

O serviço aguarda uma URL no tópico `aop/display/layers/video/url`. O endereço
do broker e o identificador do cliente (`aop-receiver-go`) estão definidos em
`main.go`; não há configuração por variáveis de ambiente para esses valores.

URLs HTTP ou HTTPS são usadas diretamente. Caminhos iniciados por
`/videoStreamProxy/` são convertidos para
`http://localhost:8081/live/dash/`; os demais caminhos são relativos a
`http://localhost:8081/live/`. O caminho da URL resultante deve terminar em
`.mpd`.

Uma nova URL substitui o monitoramento anterior; uma mensagem vazia o encerra.
Uma URL igual à que está sendo monitorada não reinicia o serviço.

## Tópicos MQTT

| Tópico | Operação | Conteúdo |
| --- | --- | --- |
| `aop/display/layers/video/url` | Inscrição, QoS 1 | URL ou caminho do manifesto MPD |
| `video/event` | Publicação, QoS 1, retida | Dados do evento ativo em JSON |

Exemplo de mensagem publicada em `video/event`:

```json
{
  "name": "Exemplo",
  "description": "Ação interativa",
  "color": [255, 0, 0],
  "seg_start": 2,
  "seg_end": 5
}
```

Quando o evento ativo muda, o serviço publica os dados do novo evento. Ao
terminar um evento sem outro ativo, publica uma mensagem vazia com retenção,
removendo o estado retido no broker. O monitoramento também tenta limpar esse
estado ao ser cancelado. Enquanto há uma mensagem retida, novos assinantes
podem recebê-la ao se inscrever.

## Arquitetura da aplicação

### `main.go`

Conecta-se ao broker, inscreve-se no tópico da URL e inicia ou cancela o
monitoramento conforme as mensagens recebidas.

### Config

`config/config.go` inicializa o cliente MQTT e configura a reconexão
automática.

### Models

`models/models.go` define as estruturas usadas para interpretar o MPD, os
eventos e as mensagens JSON publicadas.

### Services

`services/monitor.go` consulta o MPD imediatamente e, depois, a cada segundo,
com timeout HTTP de três segundos. Em cada consulta válida, o serviço:

1. Extrai os eventos de `EventStream`. O atributo `lastSegment` deve ser
   positivo e informa a quantidade de segmentos por ciclo.
2. Calcula o último segmento anunciado a partir de `startNumber` e dos
   elementos `S` de `SegmentTimeline`. Cada elemento contribui com `r + 1`
   segmentos; valores negativos de `r` não são suportados.
3. Calcula a posição relativa no ciclo:

   ```text
   segmento relativo = (latestChunk - 1) % lastSegment
   ```

4. Seleciona o primeiro evento cujo intervalo semiaberto
   `[seg_start, seg_end)` contém essa posição.
5. Compara a identificação do evento ativo com a anterior e publica quando
   ela muda. A identificação considera os limites, o nome e a descrição;
   uma alteração apenas na cor não muda essa identificação.

Os dados de cada evento são lidos como JSON do conteúdo do elemento `Event`.
Os limites são obtidos de `seg_start` e `seg_end` no JSON ou, quando o valor
correspondente é zero, dos atributos `segStart` e `segEnd` do elemento.
Eventos com JSON inválido ou intervalo inválido são ignorados.

### Verificar Tópicos mosquitto

mosquitto_sub -h localhost -p 1883 -t '#' -v

### Descobrir o ultimo segmento de um vídeo

ffprobe -v error -show_entries format=duration -of csv=p=0 public/counter.mp4