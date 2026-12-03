# Etapa 6 · Montar o Notion

Use as ferramentas do conector do Notion. Tudo fica privado no Notion dela.
Antes de escrever conteúdo de página, leia `notion://docs/notion-flavored-markdown-spec` com o fetch do Notion.

Se `~/fabrica-de-conteudo/notion.md` já existe, a estrutura já foi criada: confira se as páginas
ainda existem (fetch) e só crie o que faltar. **Nunca crie em dobro.**

## 1. Página principal

Crie uma página privada **Fábrica de Conteúdo** (ícone 🏭) com um texto curto explicando o fluxo:

> Sessão gravada → ideias no Banco de ideias → arraste para ✏️ Para editar → carrossel em 🎨 Arte pronta.

## 2. Páginas que o Claude lê (dentro da Fábrica de Conteúdo)

- **🧠 Minha marca** — o conteúdo de `marca/perfil.md`, `marca/voz.md` e `marca/aprendizados.md`,
  com um aviso no topo: "O Claude lê esta página. Para mudar, peça /configurar-fabrica no app."
- **📘 Método de conteúdo** — o conteúdo de `~/.claude/skills/criar-conteudo/referencias/metodologia.md`,
  `metodo-luana.md` e `formatos.md` (pode ser em 3 seções da mesma página).

Estas cópias existem para o caso de ela usar uma tarefa na nuvem no futuro; as tarefas locais leem
os arquivos do computador. Sempre que `marca/` mudar, atualize a página **Minha marca**.

## 3. Banco "🎙️ Sessões gravadas" (dentro da Fábrica de Conteúdo)

```sql
CREATE TABLE (
  "Sessão" TITLE,
  "Data" DATE,
  "Tipo" SELECT('Atendimento':green, 'Mentoria':purple, 'Aula':blue, 'Reunião':gray, 'Outro':default),
  "Pessoa" RICH_TEXT,
  "Anotações" URL,
  "Gravação" URL,
  "Ideias geradas" CHECKBOX
)
```

Ajuste as opções de **Tipo** com os tipos de sessão que ela contou no bloco F.

## 4. Banco "💡 Banco de ideias" (dentro da Fábrica de Conteúdo)

```sql
CREATE TABLE (
  "Ideia" TITLE,
  "Etapa" SELECT('💡 Ideia':yellow, '✏️ Para editar':orange, '🎨 Arte pronta':purple, '📅 Programado':blue, '✅ Postado':green, '🗑️ Descartada':gray),
  "Formato" SELECT('Carrossel':pink, 'Reels':red, 'Stories':orange, 'Post estático':brown),
  "Modelo" SELECT('Claude escolhe':default, 'Post de texto':gray, 'Revista':brown, 'Colagem':orange, 'Caderno':yellow, 'Impacto':green),
  "Pilar" SELECT(<um por pilar dela>),
  "Origem" SELECT('Sessão gravada':blue, 'Ideia minha':pink, 'Referência':purple),
  "Fonte" RICH_TEXT,
  "Sessão" URL,
  "Postar em" DATE,
  "Fotos" FILES
)
```

- Troque `<um por pilar dela>` pelos pilares do `perfil.md` (ex.: `'Comportamento alimentar':green`).
- Se ela criou modelos próprios, acrescente os nomes em **Modelo**.

## 5. Quadro

No Banco de ideias, crie uma visualização **Quadro** (board) agrupada por **Etapa**, com as
colunas na ordem: 💡 Ideia, ✏️ Para editar, 🎨 Arte pronta, 📅 Programado, ✅ Postado, 🗑️ Descartada.
Mostre no cartão: Formato, Pilar e Modelo. Deixe o Quadro como primeira visualização.
Se não der para criar a visualização pelo conector, ensine ela a criar: no banco, **+ Adicionar
visualização → Quadro → Agrupar por: Etapa**.

## 6. Card de exemplo

Crie 1 card no Banco de ideias com o carrossel do teste da voz (etapa 4), Etapa **💡 Ideia**,
Formato Carrossel, Origem "Ideia minha", e o texto dentro em `## Conteúdo pronto`, slide a slide.
Ele serve para ela treinar arrastar para ✏️ Para editar.

## 7. Guardar os endereços

Escreva `~/fabrica-de-conteudo/notion.md`:

```markdown
# Notion da Fábrica
- Página Fábrica de Conteúdo: <url>
- Minha marca: <url>
- Método de conteúdo: <url>
- Sessões gravadas: <url do banco> · data source: collection://<id>
- Banco de ideias: <url do banco> · data source: collection://<id>
- Quadro: <url da visualização>
- Pasta de transcrições no Drive (se usar): Fábrica - transcrições
```

As outras habilidades leem este arquivo para achar o Notion. Mostre para ela o link da página
**Fábrica de Conteúdo** e peça para ela abrir e colocar nos favoritos do Notion.
