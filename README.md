# Controle por Gestos

Sistema de controle do cursor e de interações do Windows por meio de gestos das mãos, desenvolvido em Python utilizando OpenCV e MediaPipe.

O projeto utiliza uma câmera para reconhecer movimentos e gestos em tempo real, permitindo controlar o mouse, executar cliques, arrastar elementos, rolar páginas, alternar janelas e realizar zoom sem a necessidade de dispositivos físicos de entrada.

## Tecnologias utilizadas

- **Python** — linguagem principal.
- **OpenCV** — captura e processamento de imagens da câmera.
- **MediaPipe** — detecção e rastreamento das mãos.
- **PyAutoGUI** — controle do mouse e execução de ações.
- **NumPy** — operações matemáticas e processamento de coordenadas.
- **Win32 API** — gerenciamento da janela de sobreposição.

## Instalação

Clone o repositório:

```bash
git clone https://github.com/Bernardo-Rainha/Controle-por-Gestos.git
cd Controle-por-Gestos
```

Instale as dependências:

```bash
pip install opencv-python mediapipe pyautogui numpy
```

Execute o projeto:

```bash
python tracker.py
```

## Gestos disponíveis

O sistema reconhece diferentes configurações das mãos para executar ações específicas.

### 1. POINT — Movimentação do cursor

Manter o dedo indicador estendido enquanto os demais permanecem recolhidos.

- **Ação:** movimenta o cursor do mouse.
- **Controle:** a posição do indicador determina a posição do cursor na tela.

### 2. PINCH — Clique e arraste

Aproximar a ponta do polegar da ponta do indicador.

- **Ação:** executa um clique após o tempo de reconhecimento.
- **Arraste:** ao manter o gesto, pode iniciar uma operação de arrastar.
- **Controle:** a posição do cursor é calculada pelo ponto médio entre polegar e indicador.

O gesto utiliza dois tempos de reconhecimento:
- `dwell_click`: tempo necessário para executar o clique.
- `dwell_drag`: tempo necessário para iniciar o arraste.

### 3. PINCH_CLICK — Clique simples

Estender os dedos indicador e médio, mantendo-os próximos, e encostar o polegar na região intermediária do indicador.

- **Ação:** executa exclusivamente um clique simples.
- **Arraste:** não permite iniciar operações de arrastar.
- **Controle:** o cursor acompanha o ponto médio entre as pontas do indicador e do dedo médio.

Esse gesto funciona como uma alternativa ao `PINCH` convencional, permitindo selecionar elementos sem o risco de iniciar acidentalmente um arraste.

### 4. POINT_TWO — Movimentação alternativa

Manter os dedos indicador e médio estendidos e próximos, com o polegar afastado.

- **Ação:** movimenta o cursor.
- **Controle:** utiliza o ponto médio entre os dedos indicador e médio.

### 5. FIST — Rolagem

Fechar a mão, formando um punho.

- **Ação:** executa a rolagem vertical da página.
- **Controle:** o movimento vertical da mão determina a direção e a intensidade da rolagem.

### 6. OPEN — Alternância de janelas

Manter as duas mãos abertas simultaneamente.

- **Ação:** executa o comando `Alt + Tab`.
- **Objetivo:** alternar entre janelas abertas no Windows.

### 7. PINCH com duas mãos — Zoom

Executar o gesto de pinça com as duas mãos simultaneamente.

- **Ação:** controla o zoom.
- **Controle:** a distância entre as mãos determina a aproximação ou o afastamento.
- **Resultado:** permite ampliar ou reduzir o conteúdo compatível com o controle de zoom.

## Calibração e configurações

O sistema possui uma região de interação (ROI), utilizada para mapear os movimentos das mãos para a área de trabalho.

A calibração pode ser realizada por meio do mouse ou dos gestos disponíveis.

### Atalhos globais

| Atalho | Função |
|---|---|
| `Alt + C` | Iniciar calibração |
| `Alt + 1` até `Alt + 5` | Selecionar opções durante a calibração |
| `Alt + O` | Abrir/alternar opções |
| `Alt + ESC` | Encerrar o sistema |

### Atalhos locais

| Tecla | Função |
|---|---|
| `1` até `5` | Selecionar opções |
| `C` | Iniciar calibração |
| `O` | Abrir/alternar opções |
| `ESC` | Encerrar |

### Parâmetros configuráveis

O sistema utiliza configurações que permitem ajustar o comportamento do rastreamento e dos gestos.

| Parâmetro | Descrição |
|---|---|
| `camera` | Índice da câmera utilizada |
| `smoothening` | Suavização do movimento do cursor |
| `cursor_speed` | Velocidade de movimentação |
| `scroll_speed` | Intensidade da rolagem |
| `dwell_click` | Tempo de reconhecimento do clique |
| `dwell_drag` | Tempo necessário para iniciar o arraste |
| `roi_x1` | Limite esquerdo da região de interação |
| `roi_y1` | Limite superior da região de interação |
| `roi_x2` | Limite direito da região de interação |
| `roi_y2` | Limite inferior da região de interação |

## Processamento e reconhecimento

O reconhecimento dos gestos é realizado por meio do MediaPipe, que identifica os pontos de referência (landmarks) das mãos.

O sistema utiliza diferentes mecanismos para melhorar a precisão e a estabilidade das interações:

- **Rastreamento de mãos:** identificação dos pontos de referência e acompanhamento das mãos.
- **Classificação de gestos:** identificação das configurações dos dedos para reconhecer cada comando.
- **Histerese:** evita mudanças excessivas entre estados de gestos.
- **Filtro One Euro:** reduz oscilações e suaviza o movimento do cursor.
- **Associação temporal:** auxilia na identificação e continuidade do rastreamento das mãos.
- **Reconhecimento por tempo:** utiliza tempos de permanência para diferenciar cliques e arrastes.

A captura da câmera utiliza resolução de 640 × 360 pixels.

## Interface e janela de sobreposição

O projeto utiliza uma janela transparente de sobreposição (*overlay*), desenvolvida com Win32 API.

Essa janela permite exibir informações do sistema sem interferir diretamente na utilização de outros aplicativos.

Entre suas características estão:

- Transparência e sobreposição sobre outras janelas.
- Interação com a área de trabalho sem bloquear os cliques do mouse.
- Comportamento de janela sempre visível (*Always on Top*).
- Tratamento de alternância de janelas para evitar interferências durante o uso de `Alt + Tab`.

## Segurança e encerramento

O sistema possui mecanismos para evitar que entradas permaneçam pressionadas após a interrupção do rastreamento ou o encerramento da aplicação.

Ao finalizar, o programa realiza a liberação dos estados de mouse e teclado e encerra os recursos utilizados pela câmera e pelo OpenCV.

## Objetivo do projeto

O objetivo é desenvolver uma ferramenta de interação por gestos que permita controlar o computador de maneira intuitiva, utilizando apenas uma câmera convencional.

Além da movimentação do cursor, o projeto busca oferecer um conjunto funcional de comandos que possibilite navegar, selecionar, interagir e controlar conteúdos digitais sem depender dos dispositivos tradicionais de entrada.

A proposta é evoluir para uma ferramenta profissional de apresentação e controle por gestos, com foco em acessibilidade, praticidade e interação natural.