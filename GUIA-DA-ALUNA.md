# Guia da aluna · Fábrica de Conteúdo

Passo a passo para deixar a sua Fábrica funcionando, do zero. Com o **Método Luana** de conteúdo,
da Luana Stéfani (@lustefaninutri).

> Tudo o que é **seu** (marca, voz, cores, fotos, carrosséis) fica no **seu** computador e no **seu**
> Notion. O kit traz só o método e os modelos em branco. O Claude monta o resto com você.

---

## Antes de começar (checklist)

- [ ] Plano **Claude Pro** (ou maior)
- [ ] **App do Claude** instalado (claude.com/download), aba **Code**
- [ ] **Notion** (o gratuito serve)
- [ ] **Google Meet com as anotações do Gemini** (planos pagos do Google). Sem isso, você pode
      soltar transcrições numa pasta do Drive chamada **Fábrica - transcrições**
- [ ] **Google Chrome** instalado

## Passo 1 · Instalar o app do Claude

Baixe em claude.com/download, instale, entre com a sua conta e clique na aba **Code**.

## Passo 2 · Conectar o Notion e o Google Drive

No app, clique no **+** ao lado da caixa de mensagem → **Conectores**. Conecte o **Notion**
(marcando todas as páginas) e o **Google Drive** (com a conta do Google onde ficam as gravações do
Meet). Ou pelo site: claude.ai → Configurações → Conectores.

## Passo 3 · Ligar as anotações do Gemini no Meet

Numa chamada, clique no lápis **Fazer anotações** → **Começar a fazer anotações**. No fim, aparece
no seu Drive um documento "… - Anotações do Gemini". Avise e peça autorização de quem está na chamada.

## Passo 4 · Instalar o kit

Na aba **Code**, comece uma sessão nova em qualquer pasta (pode ser Documentos) e cole:

```
Instala pra mim o kit Fábrica de Conteúdo da Luana. Leia e siga o passo a passo deste arquivo:
https://raw.githubusercontent.com/nutrilustefani-gif/fabrica-de-conteudo/main/INSTALAR.md
```

O Claude baixa o kit, cria a pasta **fabrica-de-conteudo** na sua pasta de usuário e confere se
falta alguma coisa. Quando ele pedir permissão para rodar um comando, pode aprovar: ele explica
antes o que cada um faz.

A pasta fica assim:

```
fabrica-de-conteudo/
  marca/
    materiais/     ← o que você já tem sobre a sua marca
    referencias/   ← prints de carrosséis que você ama
    fotos/         ← fotos suas para os carrosséis
  modelos-proprios/  ← o Claude cria aqui modelos no seu estilo
  carrosseis/        ← cada carrossel gerado fica numa pasta
```

## Passo 5 · Separar os seus materiais (antes de configurar)

Quanto mais seu, mais o Claude escreve e desenha como você.

**marca/materiais** (pode arrastar PDF, Word, print, texto):
- mapa da marca, posicionamento, bio, apresentação dos seus serviços;
- **3 a 5 textos que você escreveu** e que têm a sua cara: legendas, roteiros, e-mails, até um
  áudio seu transcrito. É daqui que ele aprende o seu jeito de falar.

**marca/referencias** (as referências de arte):
- prints de **3 a 10 carrosséis** que te fazem parar de rolar: a **capa** e **1 ou 2 slides de
  dentro** de cada um;
- onde achar: nos seus **Salvos** do Instagram, em perfis que você admira (de qualquer área), ou
  no Pinterest pesquisando "carrossel instagram" + o seu tema;
- **não tem nenhuma?** Tudo bem: na configuração o Claude **cria as referências pra você**. Ele
  monta o mesmo carrossel nos 5 modelos com as suas cores, você escolhe as que têm a sua cara, e
  elas viram as suas referências.

**marca/fotos** (opcional): fotos suas, em pé e com espaço em volta funcionam melhor de fundo.

## Passo 6 · Configurar: /configurar-fabrica

Abra uma **sessão nova** na aba Code, escolha a pasta **fabrica-de-conteudo** e digite
**/configurar-fabrica**. Leva uns 40 minutos; dá para parar e continuar outro dia.

O que acontece, em ordem:

| Etapa | O que o Claude faz | O que você faz |
|---|---|---|
| 0 | Confere os conectores e o Chrome | Nada (ou conecta o que faltar) |
| 1 | Lê os seus materiais e resume o que entendeu | Confirma ou corrige |
| 2 | Entrevista (perguntas abaixo) | Responde, pode ser curto ou por áudio transcrito |
| 3 | Escreve os arquivos da sua marca (perfil, voz, aprendizados) | Confere o resumo |
| 4 | Escreve um carrossel curto de teste | Diz se parece você e corrige |
| 5 | Monta o seu visual com as referências (ou cria referências pra você) | Escolhe o modelo e ajusta cores |
| 6 | Cria tudo no seu Notion | Abre o link e põe nos favoritos |
| 7 | Liga as duas tarefas automáticas | Clica em **Executar agora** e **Sempre permitir** |

### As perguntas da entrevista

Ele faz no máximo 3 por vez e pula o que já estiver nos seus materiais.

**Sobre você**
1. Como você quer ser chamada nos posts, qual o seu @ e qual a sua profissão e especialidade?
2. Há quanto tempo atende e o que te trouxe até esse trabalho?
3. No que você acredita sobre o seu trabalho que muita gente da sua área não acredita?

**Sobre o seu público**
4. Quem é a pessoa que você mais gosta de atender? Idade, momento de vida, rotina.
5. Três situações que ela vive e que fazem ela te procurar, com as palavras que ela usa.
6. O que ela deseja de verdade, além do resultado óbvio? E o que faz ela travar na hora de contratar?

**Pilares e oferta**
7. Sobre quais 3 a 5 assuntos você quer ser lembrada? (viram os pilares no Notion)
8. O que você vende hoje? Nome, para quem é, como funciona.
9. Para onde levar quem gostou do conteúdo? (direct com palavra-chave, link, WhatsApp)

**Sua voz**
10. Você fala "tu" ou "você"? Mais direta ou mais acolhedora? Usa humor?
11. Quais expressões são a sua cara? Quais palavras você nunca usaria?
12. Emojis e hashtags: usa ou não?

**Histórias e provas**
13. Quais histórias suas você topa contar nos conteúdos?
14. Tem resultados ou depoimentos que você pode divulgar, com autorização e dentro das regras do seu conselho?
15. Tem algo que nunca pode aparecer?

**Sessões gravadas**
16. Que reuniões você grava no Meet? (consulta, mentoria, aula...)
17. Você usa as anotações do Gemini? Se não, como transcreve?
18. Que conteúdo faz sentido sair de cada tipo de sessão?

**Visual**
19. Você já tem cores e fontes da marca?
20. O que mais te atrai nas suas referências? (cores, letra, fotos, organização)
21. Prefere carrossel com foto sua, só texto ou misturado?

### O teste da voz

Ele escreve um carrossel curto sobre um tema que você escolher e pergunta: **"Isso parece você?
O que você nunca diria aqui?"**. Cada correção sua vira uma regra no arquivo
`marca/aprendizados.md`, que ele lê antes de escrever qualquer coisa.

### O visual

- Com referências: ele descreve o que elas têm em comum, propõe cores e fontes (gratuitas) e mostra
  o mesmo texto em 2 ou 3 modelos.
- Sem referências: ele cria as referências pra você nos 5 modelos e você escolhe.
- Se você ama um estilo diferente de todos, ele cria um **modelo próprio** seu.

## Passo 7 · Automações

| Tarefa | Quando | O que faz |
|---|---|---|
| fabrica-ideias-das-sessoes | todo dia, 23h | Puxa as sessões e cria 5 ideias por sessão |
| fabrica-carrosseis | todo dia, 6h | Faz a arte dos cards em Para editar |

Na primeira vez, clique em **Executar agora** em cada uma e escolha **Sempre permitir** nas
permissões. Em Configurações do app, ligue **Manter o computador acordado**. Se o computador
estiver desligado no horário, a tarefa roda quando você abrir o app.

---

## O dia a dia

1. **Você grava** a sessão no Meet com as anotações do Gemini.
2. **O Claude**, à noite, cria a página da sessão e 5 ideias no **Banco de ideias**.
3. **Você escolhe**: lê as ideias, edita o texto se quiser, escolhe o **Modelo**, anexa **Fotos** e
   arrasta o card para **Para editar**.
4. **O Claude**, de manhã, gera o carrossel e coloca as imagens e a legenda no card, em **Arte pronta**.
5. **Você posta**: baixa as imagens, copia a legenda e arrasta para **Postado**.

Quer na hora? Numa sessão na pasta da Fábrica, digite `/ideias-das-sessoes` ou `/gerar-carrosseis`.

## Comandos

| Digite | O que faz |
|---|---|
| `/configurar-fabrica` | Monta tudo, ou atualiza marca, visual e automações |
| `/ideias-das-sessoes` | Puxa as sessões novas e cria as ideias agora |
| `/gerar-carrosseis` | Faz agora a arte do que está em Para editar |
| `/criar-conteudo` | Escreve na hora, na sua voz, pelo Método Luana |
| `/atualizar-fabrica` | Baixa a versão nova do kit, sem mexer nas suas coisas |

## Cuidados

- O Claude não coloca nome nem detalhe que identifique paciente ou mentorada, não inventa caso,
  número ou resultado e não promete resultado.
- Com você fica: pedir autorização para gravar, confirmar autorização antes de postar um caso real
  e **ler tudo antes de postar**. Valem as regras do seu conselho (CFN, CREF, CRP).

---

Fez o primeiro carrossel? Marca a Luana: **@lustefaninutri**
