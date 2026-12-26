# Antigravity Pink Shoal

Tema escuro de oceano magenta para o **Google Antigravity**, com paleta, cores de sintaxe e dois papéis de parede animados com um cardume vivo.

[English (README.md)](README.md)

![Prévia do Antigravity Pink Shoal](docs/preview.gif)

![Papel de parede da conversa do Pink Shoal](docs/chat.gif)

[Veja os dois papéis de parede em vídeo, com mais nitidez (MP4)](docs/demo.mp4). São renderizações só dos papéis de parede, sem o app em volta.

## Movimento

- **Tela inicial**: cerca de 1.500 peixes animados à frente de grupos distantes. Eles nadam em blocos grandes e densos, na mesma velocidade, e dobram juntos com a corrente. Alguns peixes soltos seguem em cruzeiro, nadam em impulsos, disparam ou dão voltas por conta própria.
- **As correntes** seguem as direções medidas ponto a ponto em um vídeo de referência: o cardume principal desce pela esquerda e sobe em curva à direita, um segundo grupo passa por cima e um terceiro entra pela direita, faz a volta e sai. O tema nada bem mais devagar que o vídeo, para ficar calmo atrás do seu trabalho.
- **Os peixes** são contornos vetoriais traçados do mesmo vídeo e por isso ficam nítidos em qualquer tamanho. Uma onda percorre cada corpo até a cauda.
- **Luz e água**: o sol pulsa, os feixes de luz clareiam e escurecem e partículas afundam.
- **Conversa**: a coluna de leitura fica escura, e os peixes mais brilhantes ficam nas laterais. A opacidade do papel de parede é 0,8.
- **Movimento reduzido**: a animação pausa quando essa opção está ligada no sistema.

A [interface de temas do app](https://antigravity.google/docs/themes/) carrega a paleta, as cores de sintaxe e os papéis de parede. Eles são apenas SVG e CSS, sem scripts nem filtros.

## Instalação

Requer o Antigravity App 2.42.0 ou mais recente.

### Instalar pelo agente do Antigravity (recomendado)

Cole este pedido no Antigravity:

```text
Instale o tema Antigravity Pink Shoal de https://github.com/dellanio/antigravity-pink-shoal seguindo as instruções do README.
```

O agente segue os passos de [Instructions for AI Agents](README.md#instructions-for-ai-agents), no README em inglês.

### Instalação manual

Clone este repositório na pasta global de plugins do Antigravity. O nome da pasta precisa ser `antigravity-pink-shoal`:

- **Windows (PowerShell):**
  ```powershell
  git clone https://github.com/dellanio/antigravity-pink-shoal.git "$env:USERPROFILE\.gemini\config\plugins\antigravity-pink-shoal"
  ```
- **macOS / Linux:**
  ```bash
  git clone https://github.com/dellanio/antigravity-pink-shoal.git ~/.gemini/config/plugins/antigravity-pink-shoal
  ```

### Aplicar o tema

1. Abra **Plug-ins > Instalados** no Antigravity e confira se o **Pink Shoal** está ativado.
2. Abra a página do plugin e clique em **Aplicar** na parte de temas (ou escolha **Antigravity Pink Shoal** na predefinição de aparência, em **Configurações**).
3. Abra uma **Nova conversa** para ver o papel de parede animado.
4. Para voltar, escolha a predefinição padrão no mesmo lugar.

## Build e testes

Não há etapa de build. O Antigravity carrega `plugin.json`, `themes/antigravity-pink-shoal.json` e os SVGs direto da pasta do plugin.

Verifique o manifesto e os SVGs com Python 3, na raiz do repositório:

```sh
python -c "import json, pathlib, xml.etree.ElementTree as ET; m=json.loads(pathlib.Path('plugin.json').read_text()); t=json.loads(pathlib.Path('themes/antigravity-pink-shoal.json').read_text()); assert m['name']==t['id']; [ET.parse(w['src']) for w in t['wallpapers'].values()]; print('OK')"
```

Se você tiver a CLI do Antigravity instalada:

```sh
agy plugin validate . --strict
```

O [validador de plugins](https://antigravity.google/docs/build-plugins/) confere a descoberta e os metadados do plugin.

## Limitações

- O tema muda só as cores e os papéis de parede. Ele não altera o layout nem o comportamento do app.
- Cada peixe repete o próprio trajeto depois de um tempo, porque papéis de parede de temas não podem executar scripts.
- Janelas estreitas cortam as laterais dos papéis de parede, que mantêm a proporção em vez de esticar.
- Alguns visualizadores de imagem mostram só um quadro parado dos SVGs.
- A animação roda o tempo todo enquanto o papel de parede está visível e por isso usa um pouco de CPU, mais na tela inicial do que na conversa. Ligue o movimento reduzido no sistema para pausá-la.

## Privacidade e segurança

O tema não coleta dados pessoais nem faz requisições de rede. Veja [PRIVACY.md](PRIVACY.md) para os detalhes e [SECURITY.md](SECURITY.md) para relatar um problema de segurança de forma privada.

## Paleta

| Uso | Hex |
| --- | --- |
| Fundo | `#0d0416` |
| Barra lateral | `#12051e` |
| Cartão / campo de mensagem | `#260a30` |
| Texto | `#fff0f7` |
| Primária | `#ff6fae` |
| Código | `#ffb8d6` |
| Palavra-chave | `#c9a2ff` |
| String | `#8fe6d0` |

## Licença

[MIT](LICENSE)
