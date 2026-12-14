# Sistema de Reconhecimento de Gestos v3.6

Sistema de controle de computador por gestos das mãos usando webcam, MediaPipe e OpenCV. Permite controlar o cursor, clicar, arrastar, rolar páginas, trocar janelas (Alt+Tab), navegar em slides com setas e dar zoom — tudo sem tocar no mouse ou teclado.

---

## 📋 Requisitos

```
pip install opencv-python mediapipe pyautogui numpy
```

**Arquivo do modelo (obrigatório):**
Baixe o `hand_landmarker.task` do [MediaPipe Solutions](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker) e coloque na mesma pasta do script.

**Sistema operacional:** Windows (recursos avançados como janela fantasma e hotkeys globais são otimizados para Windows; funciona parcialmente em Linux/Mac).

---

## 🚀 Como usar

```bash
python gesture_recognition.py
```

Na primeira execução, o sistema abre automaticamente o **modo de calibração de bordas**:

1. **Arraste o mouse** para desenhar o retângulo proporcional à tela (área de controle do cursor)
2. Ou use **pinch** (polegar + indicador juntos por 0.65s) em dois pontos para definir as bordas
3. Pressione **ENTER** ou clique em **OK** para confirmar
4. Pressione **ESC** para usar as bordas padrão

---

## 🖐️ Gestos disponíveis

### Controle do cursor (mão direita por padrão)

| Gesto | Descrição | Ação |
|-------|-----------|------|
| ☝️ **POINT** | Apenas indicador estendido | Move o cursor |
| ✌️ **POINT_TWO** | Indicador + médio juntos | Move o cursor (mais estável) |
| 🤏 **PINCH** | Polegar toca indicador | Segura = arrasta; clique rápido = clique esquerdo |
| 🤏 **PINCH_CLICK** | Polegar toca base do indicador | Apenas clique (sem arrastar) |

### Navegação e atalhos

| Gesto | Ação |
|-------|------|
| 🖐️ **OPEN_ALIGNED** (palma fechada) | Deslizar palma = setas do teclado (←→↑↓) — ideal para slides |
| 🖐️ **OPEN_SPREAD** (palma aberta) | Combinada com punho na outra mão = scroll joystick |
| ✊ **FIST** | Punho = modo scroll (com palma aberta na outra mão) |
| 🤲 **OPEN_SPREAD × 2** | Duas palmas abertas = **Alt+Tab**: afaste as mãos para avançar, aproxime para voltar |
| 🤏🤏 **PINCH × 2** | Dois pinches = zoom (Ctrl + / Ctrl -) |

### Scroll joystick (duas mãos)

1. Faça **FIST** com uma mão e **OPEN_SPREAD** com a outra
2. Mova o punho para cima/baixo (scroll vertical) ou esquerda/direita (scroll horizontal)
3. A palma aberta ativa o modo; o punho controla direção e velocidade

---

## ⚙️ Configuração (`config.json`)

O arquivo é criado automaticamente e recarregado em tempo real (hot-reload a cada 0.5s):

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

| Parâmetro | Descrição |
|-----------|-----------|
| `camera` | Índice da câmera (0, 1, 2...) |
| `smoothening` | Suavização do cursor (maior = mais liso, mais lento) |
| `cursor_speed` | Multiplicador de velocidade do cursor |
| `scroll_speed` | Velocidade do scroll |
| `dwell_click` | Tempo (s) segurando pinch para clicar |
| `dwell_drag` | Tempo (s) segurando pinch para iniciar arrasto |
| `roi_x1, roi_y1, roi_x2, roi_y2` | Bordas proporcionais da área de controle (0.0 a 1.0) |

---

## ⌨️ Atalhos globais (funcionam com a janela em segundo plano)

| Atalho | Ação |
|--------|------|
| **Alt + C** | Recalibrar bordas |
| **Alt + 1 a 5** | Trocar de câmera |
| **Alt + O** | Abrir `config.json` no editor |
| **Alt + ESC** | Sair do programa |

---

## 🪟 Janela fantasma

- A janela de preview fica **sempre no topo**, semi-transparente e **não intercepta cliques** do mouse
- Durante a calibração, a janela fica interativa (recebe cliques)
- O foco do teclado é automaticamente passado para o aplicativo em segundo plano

---

## 🛡️ Segurança

- **Crash-safe**: se o script travar, todas as teclas (Alt, Shift, Ctrl) e o botão do mouse são liberados automaticamente
- **Filtro One Euro**: estabiliza os landmarks sem atraso perceptível
- **Máquina de estados com histerese**: evita oscilação entre gestos similares
- **Cooldowns**: previne múltiplos disparos acidentais de setas ou Alt+Tab

---

## 🐛 Solução de problemas

| Problema | Solução |
|----------|---------|
| Câmera não abre | Feche apps usando a câmera (Zoom, Teams, Discord, OBS). No Windows: Configurações → Privacidade → Câmera → permitir apps desktop |
| Gestos não reconhecidos | Ajuste a iluminação; evite fundo muito complexo; recalibre as bordas |
| Cursor tremendo | Aumente `smoothening` no `config.json` |
| Cursor lento | Aumente `cursor_speed` |
| Scroll muito rápido/lento | Ajuste `scroll_speed` |

---

## 📁 Estrutura do projeto

```
📂 gesture-recognition/
├── gesture_recognition.py   # Script principal
├── hand_landmarker.task     # Modelo MediaPipe (baixar separadamente)
└── config.json              # Configurações (gerado automaticamente)
```

---

## 📝 Notas técnicas

- **Detecção**: MediaPipe Hand Landmarker (21 landmarks por mão, até 2 mãos)
- **Filtragem**: Filtro One Euro por landmark (x, y independentes)
- **Classificação**: Histerese dupla por dedo + máquina de estados temporal
- **Atribuição de mãos**: Tracking por proximidade do pulso entre frames
- **Setas**: Detector de direção com análise de trajetória (velocidade + consistência)
- **Alt+Tab**: Âncora de distância relativa entre palmas, com threshold de 0.42× escala da mão

---

**Versão:** 3.6 | **Licença:** Uso livre para projetos pessoais e educacionais