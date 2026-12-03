---
name: ideias-das-sessoes
description: Puxa as sessões gravadas no Google Meet (anotações do Gemini e transcrições no Google Drive) para o banco Sessões gravadas do Notion, com resumo, e cria 5 ideias de conteúdo por sessão no Banco de ideias, na voz da aluna, com ganchos e o conteúdo pronto. Roda sozinha todo dia pela tarefa agendada. Use quando ela digitar /ideias-das-sessoes, ou disser "puxar minhas sessões", "ideias das reuniões", "transformar a sessão em conteúdo", "importar as gravações".
---

# Ideias das sessões

Duas partes, nesta ordem: **A** (sessões do Drive → Notion) e **B** (5 ideias por sessão).
Fuso: o do computador dela. Tudo em português do Brasil.

**Rodada automática** (as instruções dizem "não faça perguntas"): decida sozinha pelas regras
daqui, registre o que não deu para fazer e siga. **Rodada com ela** (digitou o comando): mostre o
que vai processar e vá contando o progresso.

## Antes de começar

Leia, na pasta `~/fabrica-de-conteudo/`:
- `notion.md` (endereços dos bancos). Se não existir, pare e diga para rodar `/configurar-fabrica`.
- `marca/perfil.md`, `marca/voz.md`, `marca/aprendizados.md`.
- A metodologia: `~/.claude/skills/criar-conteudo/referencias/metodologia.md`, `metodo-luana.md`
  e `formatos.md`. **Siga essa metodologia em tudo** (humanização, nunca inventar, Método Luana).

Ao listar bancos do Notion, prefira `notion-query-data-sources` em modo **view** (o modo sql tem
cota pequena no plano gratuito), paginando até o fim. Faça cada listagem uma vez e guarde.

## Parte A · Sessões novas para o Notion

1. No Google Drive, procure Documentos Google criados nos **últimos 30 dias** cujo título contenha
   `Anotações do Gemini` ou `Notes by Gemini` ou `Transcrição` ou `Transcript`, e também todos os
   documentos da pasta **Fábrica - transcrições** (se existir). Pagine até acabar.
2. No banco **Sessões gravadas**, junte os IDs de documento que já estão no campo **Anotações**
   (o ID fica em `https://docs.google.com/document/d/<ID>/...`). Processe só os que **não** estão lá.
   Nunca crie sessão em dobro. Se as anotações e a transcrição da mesma reunião vierem em dois
   documentos, faça **uma** página só (use o link das anotações; cite a transcrição no texto).
3. Documento vazio ou incompleto (o Gemini ainda está processando): pule, fica para amanhã.
4. No máximo **10 sessões** por rodada, das mais antigas para as mais novas.
5. Para cada uma, leia o documento inteiro e crie uma página no banco **Sessões gravadas**:
   - **Sessão** (título): `<Tipo> - <Pessoa> - <tema em poucas palavras>`
   - **Data**: data e hora do início (está no título do documento)
   - **Tipo**: uma das opções do banco (atendimento de paciente/aluna = Atendimento)
   - **Pessoa**: quem participou com ela (em grupo, o nome da turma)
   - **Anotações**: `https://docs.google.com/document/d/<ID>/edit`
   - **Gravação**: o link do vídeo, se aparecer no documento
   - **Ideias geradas**: desmarcado
   - Ícone: um emoji que combine
   - Conteúdo, na primeira pessoa dela ("eu expliquei", "sugeri"):
     - callout 🎯: **Em uma frase:** ...
     - `## Resumo` (um parágrafo)
     - `## O que foi conversado` (tópicos com o tema em negrito, com decisões, números e datas)
     - `## Plano de ação` (`### <pessoa>` e `### Eu`, com caixas de seleção)
     - `## Pontos de atenção` (o que conferir; o Gemini às vezes erra nome e ano)
     - `## O que eu ensinei que vira conteúdo` (4 a 8 tópicos curtos)
   - Use só o que está no documento. Não invente nada.

## Parte B · 5 ideias por sessão

1. No banco **Sessões gravadas**, pegue as que estão com **Ideias geradas** desmarcado, das mais
   recentes para as mais antigas, no máximo **4 sessões** por rodada.
2. Liste o **Banco de ideias** uma vez: veja os títulos que já existem (para não repetir ideia) e
   se já há ideias desta sessão (campo **Sessão** com o link da página). Crie só o que falta para 5.
3. Para cada sessão, leia a página da sessão e, se precisar de mais detalhe, o documento original.
   Escolha os **5 ângulos mais fortes a partir do que ELA falou, ensinou, opinou ou contou**.
   Varie: pelo menos 3 formatos diferentes entre Carrossel, Reels, Stories e Post estático, e pelo
   menos 2 carrosséis.
4. Crie cada ideia no **Banco de ideias**:
   - **Ideia** (título): a headline, do jeito que ela falaria
   - **Etapa**: `💡 Ideia`
   - **Formato**, **Pilar** (um dos pilares dela), **Modelo**: `Claude escolhe`
   - **Origem**: `Sessão gravada` · **Fonte**: `<título da sessão> (dd/mm/aaaa)` · **Sessão**: link da página da sessão
   - Ícone: um emoji que combine
   - Conteúdo, nesta ordem:
     - callout 🎙️: "Veio da sessão <menção da página da sessão> (dd/mm/aaaa)"
     - `## Ideia central`: mensagem principal, função (ensinar, gerar identificação, opinar,
       quebrar crença, contar história, responder objeção, convidar), para quem é, dor e desejo
     - `## O que eu falei na sessão`: tópicos na primeira pessoa com o que ela realmente disse
       (paráfrase fiel; aspas só se a frase estiver literalmente no documento)
     - `## Ganchos`: 10 ganchos, pelo menos 8 dos 12 modelos do Método Luana, até 15 palavras,
       com o modelo entre parênteses; ⭐ nos 3 mais fortes
     - `## Conteúdo pronto`: no formato do card, seguindo `formatos.md` (carrossel slide a slide
       no padrão `SLIDE 1 (capa)`, `SLIDE 2`... + LEGENDA; reels com abertura, corpo, chamada e
       legenda; stories story a story; post estático com o texto da arte e a legenda).
       Carrossel: de 6 a 10 slides, pouco texto por slide, última chamada = a chamada principal dela.
     - `## Cuidados antes de postar`: autorização, sigilo, regras do conselho, o que conferir
5. Depois das ideias de uma sessão, marque **Ideias geradas** na página da sessão (só essa propriedade).
   Se a sessão não render nada aproveitável (reunião técnica, por exemplo), marque mesmo assim e
   registre no resumo.

## Regras que não se quebram

- **Voz dela** (`voz.md` + `aprendizados.md`), falando com o público dela (`perfil.md`).
- **Nunca** nome, apelido, cidade, profissão, valores ou detalhes de saúde que identifiquem
  paciente, aluna ou mentorada. Caso real só sem identificação e com o aviso
  "Confirmar autorização antes de postar".
- Nunca inventar caso, fala, número, resultado, formação. Sem promessa de resultado, sem antes e
  depois, sem escassez falsa. Respeitar o conselho da profissão dela.
- Sem frases de IA ("você já parou para pensar?", "não é sobre X, é sobre Y", "desbloqueie"),
  sem jargão de marketing, poucos travessões.
- Não apague nem reescreva páginas existentes. Em sessões, a única mudança permitida é marcar
  **Ideias geradas**.

## Fim

Escreva um resumo curto: sessões importadas (título + link), ideias criadas por sessão, sessões
que ficaram para a próxima rodada, e erros com o motivo. Se não houver nada novo: "Nada novo hoje."
Grave o mesmo resumo no fim de `~/fabrica-de-conteudo/historico.md` com a data.
