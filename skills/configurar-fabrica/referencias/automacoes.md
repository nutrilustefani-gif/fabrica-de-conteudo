# Etapa 7 · Ligar as automações

Duas **tarefas agendadas locais** do app do Claude, rodando na pasta `~/fabrica-de-conteudo`:

| Nome | Horário sugerido | Instruções da tarefa |
|---|---|---|
| `fabrica-ideias-das-sessoes` | todo dia, 23h | `Use a habilidade /ideias-das-sessoes e siga até o fim. Rodada automática: não faça perguntas; registre o que não der para fazer e siga.` |
| `fabrica-carrosseis` | todo dia, 6h | `Use a habilidade /gerar-carrosseis e siga até o fim. Rodada automática: não faça perguntas; registre o que não der para fazer e siga.` |

Pergunte se ela prefere outros horários (o carrossel de manhã cedo deixa a arte pronta quando ela
acorda; as ideias à noite pegam as sessões do dia).

## Como criar

**Se você tem a ferramenta de tarefas agendadas nesta sessão** (app do Claude), crie as duas
tarefas você mesma: tipo local, pasta `~/fabrica-de-conteudo`, horário diário, instruções acima.

**Se não tem**, guie ela na tela, uma tarefa por vez:
1. Na aba **Code** do app, clique em **Agendadas** (Scheduled) na barra da esquerda
   (às vezes fica dentro de **Mais**).
2. **Nova tarefa** → se perguntar, escolha **Local** / **Só neste computador** (Only on this computer).
3. Nome, descrição e as instruções da tabela.
4. Pasta: `fabrica-de-conteudo`.
5. Gatilho: **Diário**, no horário escolhido.
6. Modo de permissão: **Auto**, se aparecer; senão **Aceitar edições**.
7. **Criar**.

## Primeira rodada (com ela olhando)

Em cada tarefa, clique em **Executar agora** (Run now). Quando o Claude pedir permissão para usar o
Notion, o Google Drive, o Chrome ou criar arquivos, ela escolhe **Sempre permitir**. Assim as
próximas rodadas não travam esperando resposta.

## Avisos para ela

- As tarefas só rodam com o **computador ligado e o app do Claude aberto**. Se o computador estiver
  dormindo no horário, a tarefa roda uma vez quando ela abrir o app de novo.
- Em **Configurações do app** dá para ligar **Manter o computador acordado** (Keep computer awake).
  Com a tampa do notebook fechada ele dorme mesmo assim.
- Para ver o que a tarefa fez: **Agendadas** → a tarefa → **Histórico**.
- A qualquer hora ela pode digitar `/ideias-das-sessoes` ou `/gerar-carrosseis` numa sessão para
  rodar na hora.

## Opcional: ideias na nuvem (computador desligado)

Se ela quiser que as ideias das sessões rodem com o computador desligado, dá para criar uma
**tarefa na nuvem** em claude.ai/code/routines (Nova tarefa, sem repositório, conectores Notion e
Google Drive, diária). As instruções precisam ser completas: monte o texto a partir de
`~/.claude/skills/ideias-das-sessoes/SKILL.md`, trocando a leitura dos arquivos da marca pelas
páginas **🧠 Minha marca** e **📘 Método de conteúdo** do Notion (endereços em `notion.md`).
Salve o texto em `~/fabrica-de-conteudo/tarefa-nuvem.txt` para ela colar. Os carrosséis continuam
locais, porque precisam do Chrome do computador.
