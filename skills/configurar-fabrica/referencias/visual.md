# Etapa 5 · Visual dos carrosséis

Os modelos ficam em `~/.claude/skills/gerar-carrosseis/modelos/` e o catálogo em
`~/.claude/skills/gerar-carrosseis/referencias/modelos.md`. Leia o catálogo antes.

**Regra de ouro:** o visual é **dela**. Os modelos do kit vêm com cores neutras de exemplo: troque
sempre pelas cores e fontes dela. Nunca use a identidade visual da Luana Stéfani nem de outra
pessoa (cores, fontes, logo, @, fotos). Das referências, aproveite só a organização e o estilo.

## 0. Ela tem referências?

Olhe `marca/referencias/` e o que ela anexou na conversa.

- **Tem 3 ou mais prints:** siga para o item 1.
- **Tem poucos ou nenhum:** ofereça os dois caminhos, em uma mensagem:

  > Você tem duas opções para o visual dos seus carrosséis:
  > **A) Buscar referências agora (10 minutos):** abra o Instagram, entre nos seus **Salvos** ou
  > pesquise perfis que você admira, e tire print da **capa e de 1 ou 2 slides de dentro** de 3 a
  > 10 carrosséis que te fazem parar de rolar. Pode ser de qualquer área. No Pinterest, pesquise
  > "carrossel instagram" + o seu tema. Depois arraste os prints aqui na conversa.
  > **B) Eu crio as referências pra você:** com as cores que você me disser (ou que eu sugerir a
  > partir das suas fotos e do seu jeito), eu monto o mesmo carrossel nos 5 modelos e você escolhe
  > os que mais têm a sua cara. Eles viram as suas referências.

  Se ela escolher **B**, pule para o item 2 e, no item 3, gere a prévia nos **5 modelos** (não só 2
  ou 3). Salve as imagens que ela escolher em `marca/referencias/criadas-pelo-claude/` e anote em
  `visual.md` que essas são as referências dela.

## 1. Analisar as referências dela

Abra cada imagem de `marca/referencias/` (e as que ela anexou) com a ferramenta de leitura de
imagem. Para cada uma, descreva em 2 linhas: cores, tipo de letra (serifada, bastão, manuscrita,
condensada), organização (foto de fundo, só texto, colagem, lista...), elementos (fita, selo,
moldura, setas) e a qual modelo do kit ela mais se parece.

Depois diga, em linguagem simples, o que as referências têm em comum ("você gosta de fundo claro,
letra grande e foto sua em quase todo slide").

## 2. Cores e fontes

- Se ela tem manual de marca ou códigos de cor, use.
- Se não tem, pergunte: "Que cores você sente que são suas? Pode ser o nome (verde-oliva, rosa
  queimado) ou um print." Com isso, com as referências e as fotos dela, proponha uma paleta de 4 a
  5 cores (fundo, fundo alternativo, texto, destaque), com os códigos, e mostre num slide de exemplo.
- Fontes: só do Google Fonts (gratuitas para uso comercial). Se ela usa uma fonte paga no Canva,
  proponha a gratuita mais parecida e explique por quê.
- Confira contraste: texto escuro em fundo claro ou o contrário. Nada de texto cinza claro em fundo branco.

## 3. Prévia

Pegue o carrossel do teste da voz (etapa 4) e monte o mesmo texto em **2 ou 3 modelos** que
combinam com as referências, já com as cores e fontes dela (siga a habilidade `gerar-carrosseis`,
arquivo `referencias/gerar-imagens.md`, para montar o HTML e gerar as imagens). Salve em
`carrosseis/previa-visual/<modelo>/`. Mostre as imagens (abra as pastas para ela ver) e pergunte
quais ela prefere e o que mudaria.

Ajuste até ela gostar (cores, tamanho de letra, mais ou menos foto). **Toda mudança que ela pedir
vai para o `marca/visual.md`**, que é o que vale nos próximos carrosséis.

## 4. Modelo próprio (quando a referência dela é diferente de tudo)

Se uma referência que ela ama não parece com nenhum modelo do kit:
1. Copie o modelo mais próximo para `modelos-proprios/<nome-curto>.html`.
2. Mude o CSS até ficar no estilo da referência (cores, fontes, disposição, elementos). Mantenha
   o `<script>` do fim igual (ele mostra um slide por vez e encolhe a letra se o texto não couber)
   e a classe `.encaixar` em volta do conteúdo de cada slide.
3. No comentário do topo do arquivo, escreva quando usar esse modelo.
4. Gere a prévia, mostre e ajuste.
5. Anote o modelo em `marca/visual.md` e, depois da etapa 6, acrescente o nome dele nas opções do
   campo **Modelo** do Banco de ideias.

Nunca copie logo, nome, foto ou texto de outra pessoa: inspire-se na organização e no estilo.

## 5. Salvar

Escreva `marca/visual.md` (modelo em `modelos-da-marca.md`) com cores, fontes, modelos favoritos,
quando usar cada um e as regras que ela deu.
