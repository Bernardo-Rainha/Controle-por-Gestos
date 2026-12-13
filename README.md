# Controle por Gestos

Sistema de controle do Windows por meio de reconhecimento de gestos com as mãos em tempo real, utilizando visão computacional com **OpenCV** e **MediaPipe**.

O projeto permite controlar o cursor, executar cliques, arrastar elementos, navegar por documentos e alternar entre janelas utilizando movimentos naturais das mãos.

A aplicação utiliza uma janela de sobreposição (*overlay*) transparente, sempre no topo e com suporte a interação *click-through*, permitindo visualizar o reconhecimento dos gestos sem interferir diretamente na utilização do sistema.

---

## Requisitos

- Windows (recomendado para utilização completa dos atalhos globais e da janela transparente).
- Python instalado.
- Câmera conectada ao computador.
- Arquivo de modelo `hand_landmarker.task` do MediaPipe.

### Instalação

Instale as dependências:

```bash
pip install opencv-python mediapipe pyautogui numpy
```

Coloque o arquivo `hand_landmarker.task` na mesma pasta do script principal.

Execute a aplicação:

```bash
python tracker.py
```

Na inicialização, o programa detecta as câmeras disponíveis e inicia automaticamente o processo de calibração das bordas.

---

## Interface e Calibração

### Pré-marcação da área de interação

Antes de utilizar os gestos, é necessário definir a região da câmera que será associada à área de trabalho do monitor (ROI — *Region of Interest*).

A calibração pode ser realizada de duas maneiras:

- **Mouse:** arraste sobre a imagem para delimitar a área desejada.
- **Gestos:** utilize uma pinça prolongada para marcar dois pontos que definem os limites da região.

A interface apresenta três controles:

| Controle | Função |
|---|---|
| `OK [ENTER]` | Confirma e salva a calibração. |
| `PADRÃO [R]` | Restaura uma área proporcional à tela. |
| `PROP [P]` | Ativa ou desativa a proporção da área de seleção. |

Pressionar `ESC` encerra a calibração sem salvar novas alterações, utilizando os valores existentes no `config.json`.

A região calibrada é salva automaticamente e pode ser modificada posteriormente.

---

## Gestos

O sistema reconhece até duas mãos simultaneamente.

- **Mão 1 (branca):** responsável pelos comandos executados no sistema operacional.
- **Mão 2 (azul):** utilizada em interações combinadas de duas mãos.

### 1. Apontar com o indicador (`POINT`) — Mover o cursor

Estender o dedo indicador permite controlar a posição do cursor.

O movimento é mapeado proporcionalmente à região de interação calibrada, considerando os parâmetros de velocidade e suavização.

Uma trilha vermelha acompanha o movimento do cursor na sobreposição visual.

### 2. Pinça (`PINCH`) — Clique e arrastar

Aproximar o indicador e o polegar inicia o reconhecimento da pinça.

O tempo de permanência determina a ação:

- **Pinça curta (`0,04s`):** executa um clique.
- **Pinça prolongada (`0,35s`):** inicia o modo de arrastar (*Drag*).

Durante a pinça, um anel visual indica o progresso até a ativação do arraste. Ao separar os dedos, o botão do mouse é liberado.

O movimento da mão durante a pinça também permite posicionar o cursor.

### 3. Punho fechado (`FIST`) — Scroll

Fechar a mão estabelece uma âncora visual na posição inicial do punho.

A partir dela, movimentar a mão em diferentes direções executa:

- **Vertical:** rolagem para cima ou para baixo.
- **Horizontal:** rolagem lateral.

O sistema utiliza uma zona morta para evitar movimentos acidentais e ajusta a intensidade do scroll conforme o deslocamento da mão.

### 4. Duas mãos abertas (`OPEN`) — Alternar janelas

Manter as duas mãos abertas ativa o mecanismo de alternância de janelas do Windows (`Alt + Tab`).

Com o mecanismo ativo:

- Mover a mão principal para a direita avança entre as janelas.
- Mover a mão principal para a esquerda retorna à janela anterior (`Alt + Shift + Tab`).
- Baixar uma das mãos confirma a seleção e libera a tecla `Alt`.

O sistema possui um intervalo de segurança entre as movimentações para evitar alternâncias excessivas.

### 5. Duas pinças (`PINCH`) — Zoom

Realizar uma pinça com cada mão ativa o controle de zoom.

Aproximar ou afastar as mãos modifica o fator de escala, executando os atalhos:

- `Ctrl + =` — Aumentar o zoom.
- `Ctrl + -` — Diminuir o zoom.

Um indicador visual apresenta a distância entre as mãos e o fator de zoom calculado em tempo real.

---

## Atalhos de Teclado

A aplicação utiliza atalhos globais no Windows, que funcionam mesmo quando a janela de sobreposição não está em foco.

| Atalho | Função |
|---|---|
| `Alt + C` | Inicia novamente a calibração das bordas. |
| `Alt + 1` até `Alt + 5` | Alterna entre as câmeras detectadas. |
| `Alt + O` | Abre o arquivo `config.json`. |
| `Alt + ESC` | Encerra a aplicação. |

Quando a janela estiver em foco, também são disponibilizados atalhos locais:

| Tecla | Função |
|---|---|
| `1` até `5` | Alterna entre câmeras. |
| `C` | Inicia a calibração. |
| `O` | Abre as configurações. |
| `ESC` | Encerra a aplicação. |

Também é possível interromper o programa utilizando `Ctrl + C` no terminal.

---

## Configurações (`config.json`)

Na primeira execução, o programa cria automaticamente o arquivo `config.json` na mesma pasta do script.

As configurações podem ser modificadas manualmente e são monitoradas em tempo real, sendo recarregadas automaticamente sem necessidade de reiniciar a aplicação.

### Configuração padrão

```json
{
  "camera": 0,
  "smoothening": 2.0,
  "cursor_speed": 1.0,
  "scroll_speed": 500,
  "dwell_click": 0.04,
  "dwell_drag": 0.35,
  "roi_x1": 0.20,
  "roi_y1": 0.15,
  "roi_x2": 0.80,
  "roi_y2": 0.85
}
```

### Parâmetros

| Parâmetro | Descrição | Padrão |
|---|---|---|
| `camera` | Índice da câmera selecionada. | `0` |
| `smoothening` | Intensidade da suavização do cursor. Valores maiores reduzem tremores, mas aumentam a suavização do movimento. | `2.0` |
| `cursor_speed` | Multiplicador da velocidade do cursor. | `1.0` |
| `scroll_speed` | Intensidade do movimento de rolagem. | `500` |
| `dwell_click` | Tempo de permanência da pinça para executar um clique (segundos). | `0.04` |
| `dwell_drag` | Tempo de permanência da pinça para iniciar o arraste (segundos). | `0.35` |
| `roi_x1` | Limite esquerdo da região calibrada. | `0.20` |
| `roi_y1` | Limite superior da região calibrada. | `0.15` |
| `roi_x2` | Limite direito da região calibrada. | `0.80` |
| `roi_y2` | Limite inferior da região calibrada. | `0.85` |

Os parâmetros `roi_x1`, `roi_y1`, `roi_x2` e `roi_y2` representam coordenadas normalizadas, variando de `0.0` a `1.0`.

A alteração desses valores permite ajustar manualmente a região de interação.

---

## Processamento e Estabilização

Para melhorar a precisão e reduzir oscilações durante o reconhecimento, o sistema utiliza diferentes mecanismos de processamento:

- **MediaPipe Hand Landmarker:** identifica até duas mãos e seus 21 pontos de referência (*landmarks*).
- **Filtro One Euro:** suaviza os movimentos dos pontos da mão de maneira adaptativa, reduzindo tremores sem introduzir atrasos excessivos.
- **Histerese individual dos dedos:** utiliza limites diferentes para reconhecer a extensão e o recolhimento dos dedos, evitando alternâncias involuntárias de estados.
- **Máquina de estados anti-flicker:** exige um período mínimo de estabilidade antes de confirmar mudanças entre gestos.
- **Associação temporal das mãos:** utiliza a posição dos punhos para manter a identificação das mãos entre os quadros.
- **Captura de baixa latência:** utiliza configurações específicas de captura de vídeo, com buffer reduzido e processamento de inferência em resolução de 640 × 360.

---

## Segurança e Encerramento

O sistema possui mecanismos de proteção para evitar que ações permaneçam ativadas indevidamente após interrupções.

Ao encerrar a aplicação, seja normalmente, por `Ctrl + C` ou por uma exceção inesperada, são executadas rotinas de liberação que garantem:

- Liberação das teclas `Alt`, `Shift` e `Ctrl`.
- Liberação do botão do mouse.
- Encerramento da captura da câmera.
- Destruição das janelas do OpenCV.
- Liberação dos recursos utilizados pelo programa.

---

## Observações

- O modo de janela transparente, sempre no topo e *click-through* utiliza APIs nativas do Windows (`user32`).
- Em outros sistemas operacionais, a visualização utiliza uma janela convencional do OpenCV, e os atalhos globais específicos do Windows não estarão disponíveis.
- A sobreposição visual apresenta os pontos identificados das mãos, os gestos reconhecidos, a região calibrada, o rastro do cursor, as indicações de scroll, os indicadores de clique e arraste e o estado das interações.
- A calibração inicial é necessária para estabelecer a correspondência entre a posição da mão e a área de trabalho.
