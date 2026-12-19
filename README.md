# B•LIVE

**Switcher de vídeo ao vivo para Windows, gratuito e de código aberto.**

Feito para quem já opera vMix sentar e operar: mesmos nomes, mesmos lugares, mesmos atalhos e a mesma API. Por cima disso, recursos que faltam no dia a dia de igreja, jornal, evento, podcast e esporte.

### [⬇ Baixar a versão mais nova](https://github.com/wadsrtv/B-LIVE-releases/releases/latest)

Baixe o arquivo `B-LIVE-Setup-...exe` e instale. Ele já traz o **B-LIVE**, o **B-GC** (editor de GCs) e o **B-Teleprompter**.

![Tela principal do B-LIVE](imagens/tela-principal.png)

---

## Software livre, sem custo

O B•LIVE é **software livre**, como o Linux: **não se cobra nada de ninguém** para baixar, instalar ou usar, nem para uso profissional ou em igreja, empresa ou emissora. Não tem licença para comprar, não tem marca d'água e não tem limite de tempo.

O código é aberto sob a licença **GPL**, a mesma do OBS Studio, que é o motor de vídeo usado pelo B•LIVE.

---

## O que ele faz

### Operação igual ao vMix
- Preview à esquerda, Programa à direita, transições no meio, inputs embaixo e mixer de áudio à direita.
- **Cut, Fade, Merge, Wipe, Stinger 1 a 8, T-Bar**, Quick Play e FTB.
- Cards de input em 3 tamanhos, com tally (verde no Preview, vermelho no ar), abas coloridas e busca.
- Overlays 1 a 8, inclusive no Preview pelo botão direito.
- Relógio e contagem do vídeo no ar: amarela nos 30 s finais, vermelha nos 10 s finais.
- Cronômetro do palestrante com atalhos de 5 a 60 min e envio para o retorno.
- Modo **Basic** para operadores iniciantes.

### Inputs
- Câmera USB, placa de captura, **NDI**, **OMT**, **SRT**, RTMP/RTSP e captura de tela ou janela.
- Vídeo, **lista de vídeos** (com player próprio, conferir antes de pôr no ar, In/Out, Auto Next e Loop), imagem, pasta de fotos e **PowerPoint**.
- **Web Browser** (páginas, H2R Graphics), cor, barras, áudio (placa, ASIO, som do PC).
- **Virtual Set**: cenários prontos (jornal, talk show, podcasts, católico) com 4 câmeras virtuais que se movem com suavidade.
- **Video Call** (convidados pelo navegador) e **Zoom** como input.
- **Telestrator**: desenhar por cima do vídeo, no PC ou num tablet.
- Arraste qualquer arquivo para o B•LIVE e ele vira input.

### Ajustes por input
- Correção de cor no estilo DaVinci (rodas, LUT, 12 looks prontos) com **vectorscope, forma de onda, parade e histograma**.
- Chroma key, luma key, efeitos (desfoque, brilho, vinheta, nitidez), posição, zoom e recorte.
- **Camadas sem limite** com layouts prontos (PiP, lado a lado, L comercial, câmera + PPT).
- **Triggers** (ao entrar no ar, ao sair, ao terminar...), atraso de vídeo e de áudio, tally no celular.
- **PTZ** (VISCA por IP) com joystick e 16 presets.

### Instant Replay
- Até 8 câmeras gravando sem parar, na memória ou em SSD.
- Canais A e B, MARK IN/OUT, câmera lenta de 5% a 200%, lista de lances, Quad View e exportação em MP4.

### GCs (B-GC)
- Editor de títulos completo, com os mesmos efeitos e páginas do GT Title Designer, e **abre os .gtzip do vMix**.
- Modelos prontos: corporativo, jornalismo (com ticker e relógio), igreja e **76 de futebol** (placar, escalação, substituição, cartões, estatísticas).
- **Data Sources**: Google Sheets, Excel, CSV, JSON e TXT alimentando os GCs.
- Pacotes de GC operados por botão, Stream Deck ou pela página **GC Station** no navegador.
- **Leitor de placar**: lê os números do placar na imagem e manda para os GCs.

![Modelos de GC do B-GC](imagens/modelos-gc.png)

### Áudio
- Master e buses A a G, com EQ, compressor, gate, VST, AGC e medição de LUFS.
- Áudio que segue o vídeo com passagem suave e saída de áudio por bus.

### Saídas
- **Record** (2 gravadores, MP4 à prova de falha, MKV, até 8 trilhas de áudio) e **MultiCorder** (cada input num arquivo, com timecode).
- **Stream** para vários destinos ao mesmo tempo (YouTube, Facebook, RTMP).
- Outputs **NDI, OMT e SRT** sem limite, Fullscreen em até 4 telas, **MultiView** e **Fill + Key**.
- **8 câmeras virtuais** para usar o B•LIVE no Zoom, Teams e Meet.
- Gravações e telas no mesmo quadro (sync).

### Controle
- **API compatível com o vMix** (HTTP 8188 e TCP 8199): funciona com **Bitfocus Companion**, Stream Deck, H2R e scripts.
- **Shortcuts** com teclado e **MIDI** (modo aprender, modelos prontos), Activators com LED e scripts em JavaScript.
- Páginas no navegador: controle web, tally, títulos, **Roteiro** (diretor e produtor) e **GC Station**.

### Outros
- **Roteiro**: blocos do programa com vídeos, PPT, GCs e PRÓXIMO BLOCO.
- **Teleprompter** (B-Teleprompter) incluído.
- Save As com **Bundle** (leva o projeto e todos os arquivos para outro computador).
- Botão **Atualização** avisa quando há versão nova e **Enviar log** ajuda no suporte.

---

## Requisitos
- Windows 10 ou 11, 64 bits.
- Placa de vídeo dedicada recomendada (NVIDIA, AMD ou Intel Arc).
- O instalador ainda não é assinado: se o Windows avisar, clique em **Mais informações** e **Executar assim mesmo**.

---

## Atualizações

<!-- ATUALIZACOES: o script de release acrescenta a versão nova logo abaixo desta linha -->
- **0.1.0.488** (19/12/2026): Replay: Play leva ao ar sozinho (Stinger 1 se houver, senao Fade ou Cut, a escolha do operador) e volta ao input anterior no fim do lance; barra do tempo do lance com os 10 s finais em vermelho; atalhos da janela do Replay voltaram a funcionar.
- **0.1.0.482** (15/12/2026): Web Browser: o clique do mouse na página acerta os botões em qualquer formato de Programa e com zoom ou recorte no input (ex.: tela cheia do YouTube).
- **0.1.0.478** (12/12/2026): saídas e miniaturas mais leves (menos quadros perdidos), o B-LIVE escolhe a placa de vídeo mais forte, ReBAR em Performance, Save As com Bundle, Output 1 no menu do External, Virtual Set sem verde no movimento, botão Enviar log, Merge com input dentro de camada, overlay no Preview pelo botão direito, Add Input mais rápido.
- **0.1.0.474** (11/12/2026): os cenários virtuais (católico, jornal, podcasts, talk show) agora vêm no instalador; projetos feitos em outro computador acham os cenários sozinhos.
- **0.1.0.473** (11/12/2026): novo input Telestrator (desenhar por cima do vídeo), com página /telestrator/ para tablet.
- **0.1.0.472** (11/12/2026): Instant Replay completo: câmeras, buffer, qualidade, memória ou SSD, lances 1 a 20, MARK IN/OUT, canais A/B, Quad View, velocidade de 5 a 200%, exportar lance em MP4 e atalhos.
- **0.1.0.465** (10/12/2026): leitor de placar com números de LED, 76 GCs de futebol no B-GC, timecode nas gravações e no NDI, frame sync nas câmeras.
- **0.1.0.448** (09/12/2026): gravação preta corrigida, câmera NVIDIA Broadcast com recorte não fecha mais o programa, Bit Rate nunca 0.
- **0.1.0.447** (09/12/2026): engrenagem do Stream corrigida, PlayList de inputs, Undo, atalhos novos, 59,94i e 50i, formato de gravação escolhido, Data Sources com abas do Excel.
- **0.1.0.429** (08/12/2026): leitor de placar (OCR) lê os números do placar na imagem e manda para os GCs.
- **0.1.0.408** (06/12/2026): primeira versão publicada.
