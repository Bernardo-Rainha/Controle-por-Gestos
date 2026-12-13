```markdown
# Controle por Gestos

Controle de funções do sistema Windows baseado em reconhecimento de gestos com as mãos em tempo real utilizando visão computacional (**OpenCV** + **MediaPipe**).

O sistema opera através de uma **janela fantasma** (*overlay* transparente, *click-through* e sempre no topo) acompanhada de um **ícone na bandeja do sistema** para pausar, alternar câmeras e encerrar o programa com segurança.

---

## Requisitos e Instalação

1. Instale as dependências:
   ```bash
   pip install opencv-python mediapipe pyautogui pystray pillow

```

2. Certifique-se de que o arquivo de modelo **`hand_landmarker.task`** do MediaPipe esteja na mesma pasta do script.
3. Execute o script principal para iniciar.

---

## Controles da Aplicação

* **Ícone na Bandeja do Sistema:** Clique no ícone da mão na área de notificação do Windows para:
* **Pausar / Ativar** os gestos.
* **Trocar de câmera** em tempo real (a escolha é salva automaticamente no `config.json`).
* **Sair** do programa com segurança.


* **Atalhos de Teclado (com a janela em foco):**
* `1` a `5` (ou `Alt + 1` a `Alt + 5`): Alterna entre as câmeras detectadas.
* `ESC`: Encerra a aplicação (também é possível encerrar via `Ctrl + C` no terminal).


* **Proteção contra teclas presas:** Ao encerrar (inclusive em caso de erro inesperado), o script libera automaticamente `Alt`, `Shift`, `Ctrl` e o botão do mouse.

---

## Gestos

Os comandos de cursor, clique, scroll e pausa são controlados pela **mão principal (mão 1 — esqueleto branco)**. A segunda mão (esqueleto azul) é utilizada nos gestos combinados de duas mãos.

* **Apontar com o indicador (`POINT`) → Mover o Cursor**
Move o cursor seguindo a ponta do dedo indicador em mapeamento direto **1:1** (ajustável via `cursor_speed` e `smoothening`), deixando um rastro vermelho na sobreposição visual.

---

* **Pinça com indicador e polegar (`PINCH`) → Clique e Arrastar (`CLICK` / `DRAG`)**
* **Pinça curta (`0.25s` estável):** Executa um clique único (`CLICK`), evitando cliques acidentais durante a movimentação.
* **Pinça prolongada (`0.45s` estável):** Ativa o modo **Arrastar** (`mouseDown`), indicado por um anel de progresso ao redor dos dedos que fica verde quando ativo. Permite arrastar janelas e selecionar textos; soltar a pinça finaliza o arraste (`mouseUp`).



---

* **Punho fechado (`FIST`) → Scroll**
Ao fechar o punho, fixa uma âncora visual no ponto inicial com uma zona morta central. Mover o punho para cima, baixo, esquerda ou direita realiza scroll vertical ou horizontal contínuo proporcional à distância da âncora, aplicado onde o cursor estiver posicionado.

---

* **Palma aberta (`OPEN` por `2s`) → Pausar / Retomar Gestos**
Manter a palma da mão principal aberta por 2 segundos alterna entre o modo **Ativo** e **Gestos Pausados** (exibindo um aviso na tela e bloqueando comandos no sistema enquanto pausado).

---

* **Duas Pinças (`PINCH` nas duas mãos) → Zoom In e Zoom Out**
Aproximar ou afastar as duas pinças uma da outra aplica zoom (`Ctrl + =` e `Ctrl + -`, compatível com layouts ABNT), exibindo o fator de zoom em tempo real entre os dedos.

---

* **Duas Mãos Abertas (`OPEN` nas duas mãos) → Alternar Janelas (`Alt + Tab`)**
Com ambas as mãos abertas, mover a mão principal (**branca / mão 1**) para a direita ou para a esquerda navega entre as janelas abertas (`Alt + Tab` / `Alt + Shift + Tab`). Baixar as mãos confirma a janela selecionada.

---

## Configurações (`config.json`)

Na primeira execução, o script cria automaticamente o arquivo `config.json` na mesma pasta. Qualquer alteração salva nesse arquivo é **recarregada automaticamente em tempo real**, sem necessidade de reiniciar o programa:

```json
{
  "camera": 0,
  "smoothening": 2.0,
  "cursor_speed": 1.0,
  "scroll_speed": 500,
  "dwell_click": 0.25,
  "dwell_drag": 0.45,
  "pause_open_time": 2.0
}

```

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `camera` | Índice da câmera ativa. | `0` |
| `smoothening` | Suavização do cursor (valores maiores reduzem tremores; mínimo `1.0`). | `2.0` |
| `cursor_speed` | Multiplicador de velocidade/sensibilidade do cursor (`1.0` = escala 1:1). | `1.0` |
| `scroll_speed` | Intensidade e velocidade do scroll com punho fechado. | `500` |
| `dwell_click` | Tempo (em segundos) segurando a pinça para disparar o clique. | `0.25` |
| `dwell_drag` | Tempo (em segundos) segurando a pinça para iniciar o arraste. | `0.45` |
| `pause_open_time` | Tempo (em segundos) com a palma aberta para pausar ou retomar. | `2.0` |

---

## Observações

* O modo de janela transparente *click-through* utiliza APIs nativas do **Windows** (`user32`). Em outros sistemas operacionais, a visualização é exibida em uma janela comum do OpenCV.
* A sobreposição visual serve como retorno em tempo real para posicionamento, zona morta do scroll, progresso de clique/arraste e estado de pausa.

```

<ElicitationsGroup message="Se quiser complementar a documentação ou o projeto:">
  <Elicitation label="Adicionar seção de solução de problemas (Troubleshooting) ao README" query="Adicione uma seção de solução de problemas (Troubleshooting) ao README cobrindo falhas de câmera, modelo hand_landmarker.task ausente e permissões do PyAutoGUI no Windows."/>
  <Elicitation label="Gerar arquivo requirements.txt para o projeto" query="Crie um arquivo requirements.txt enxuto e organizado com todas as dependências necessárias para rodar o projeto de controle por gestos."/>
  <Elicitation label="Adicionar opção de editar config.json direto pela bandeja" query="Adicione um item 'Abrir configurações (config.json)' no menu do ícone da bandeja do sistema do código Python."/>
</ElicitationsGroup>

```