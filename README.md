# Fábrica de Conteúdo

Kit da Luana Stéfani, com o **Método Luana** de conteúdo, para transformar as suas sessões gravadas no Google Meet em ideias de
conteúdo no Notion, e as ideias escolhidas em carrossel pronto, com a sua voz e a sua marca.

Funciona no **app do Claude** (aba **Code**), no Mac e no Windows. Não precisa de terminal.

![Os 5 modelos de carrossel](docs/modelos.jpg)

## Como funciona

```
Sessão no Google Meet  →  Anotações do Gemini (Google Drive)
        ↓  todo dia, sozinho
Notion: página da sessão + 5 ideias de conteúdo no Banco de ideias
        ↓  você arrasta o card para ✏️ Para editar
Carrossel pronto (imagens) dentro do card, em 🎨 Arte pronta
```

## O que você precisa

- Plano **Claude Pro** (ou maior) e o **app do Claude** instalado: claude.com/download
- **Notion** (o plano gratuito serve)
- **Google Meet com as anotações do Gemini** ligadas (planos pagos do Google Workspace ou
  Google AI Pro). Sem isso, dá para soltar transcrições numa pasta do Drive.
- **Google Chrome** instalado (é com ele que o Claude tira a "foto" de cada slide)

## Passo a passo completo

Leia o **[Guia da aluna](GUIA-DA-ALUNA.md)**: o que separar antes, como buscar referências, todas
as perguntas que o Claude vai fazer e como fica o dia a dia.

## Instalar

1. No app do Claude, abra a aba **Code** e comece uma sessão em qualquer pasta (pode ser Documentos).
2. Cole esta mensagem e envie:

```
Instala pra mim o kit Fábrica de Conteúdo da Luana. Leia e siga o passo a passo deste arquivo:
https://raw.githubusercontent.com/nutrilustefani-gif/fabrica-de-conteudo/main/INSTALAR.md
```

3. Quando terminar, abra uma **sessão nova** na pasta `fabrica-de-conteudo` (o Claude te mostra
   onde ela fica) e digite **/configurar-fabrica**.

## As habilidades

| Digite | O que faz |
|---|---|
| `/configurar-fabrica` | Entrevista você, monta a sua marca, cria tudo no Notion e liga as tarefas automáticas. Rode de novo quando quiser atualizar a marca. |
| `/ideias-das-sessoes` | Puxa as sessões novas do Google Drive para o Notion e cria 5 ideias por sessão. Roda sozinha todo dia. |
| `/gerar-carrosseis` | Transforma em carrossel os cards em ✏️ Para editar e coloca as imagens no card. Roda sozinha todo dia. |
| `/criar-conteudo` | Escreve qualquer conteúdo na sua voz, na hora (reels, carrossel, stories, legenda, ganchos). |
| `/atualizar-fabrica` | Baixa a versão mais nova do kit, sem mexer nas suas coisas. |

## Seus dados

Nada seu fica neste repositório. A sua marca, as suas fotos e os seus carrosséis ficam no seu
computador (pasta `fabrica-de-conteudo`) e no seu Notion.

Os textos seguem o **Método Luana**, o método de conteúdo da Luana Stéfani (@lustefaninutri):
humanização, narrativa com progressão, nunca inventar, ganchos e chamada. Ele está em
`skills/criar-conteudo/referencias/`. Use para o seu conteúdo; não revenda.

O visual é **seu**: os modelos do kit vêm com cores neutras e o Claude troca pelas suas cores,
fontes e referências na configuração. Nada da marca da Luana vai para os seus carrosséis.
