---
name: gerar-carrosseis
description: Transforma em carrossel pronto (imagens 1080x1350) os cards do Banco de ideias do Notion que estão na etapa "✏️ Para editar", no visual e na voz da aluna, coloca as imagens e a legenda dentro do card e move para "🎨 Arte pronta". Também faz post estático. Roda sozinha todo dia pela tarefa agendada. Use quando ela digitar /gerar-carrosseis, ou disser "gerar meus carrosséis", "fazer a arte", "transformar o card em carrossel", "refazer o carrossel em outro modelo".
---

# Gerar carrosséis

Pasta de trabalho: `~/fabrica-de-conteudo/` (Windows: `%USERPROFILE%\fabrica-de-conteudo`).

**Rodada automática** (as instruções dizem "não faça perguntas"): decida pelas regras daqui,
registre o que não deu e siga para o próximo card. **Rodada com ela**: conte o que vai fazer e
mostre as imagens no fim.

## Antes de começar, leia

1. `notion.md` (endereço do Banco de ideias). Se não existir: pare e diga para rodar `/configurar-fabrica`.
2. `marca/visual.md` (cores, fontes, modelos favoritos, regras), `marca/voz.md`,
   `marca/perfil.md` (chamada principal) e `marca/aprendizados.md`.
3. `referencias/modelos.md` desta habilidade (catálogo dos modelos e quando usar cada um).
4. As últimas linhas de `historico.md` (para variar o modelo em relação aos últimos carrosséis).

## Passo a passo

1. **Achar os cards.** No Banco de ideias, liste os cards com **Etapa = ✏️ Para editar** e
   **Formato = Carrossel** ou **Post estático** (modo view, paginando). Card de Reels ou Stories em
   Para editar: não gere arte; comente no card "Reels e stories não viram arte automática: o roteiro
   está em Conteúdo pronto." e deixe como está. Sem cards: escreva "Nenhum card em Para editar." e termine.

2. **Para cada card**, leia a página inteira e ache o texto, nesta ordem:
   - uma seção `Copy final`, `Texto final` ou `Carrossel final` (se ela escreveu a dela);
   - senão, `## Conteúdo pronto` (o que veio das sessões, talvez editado por ela);
   - senão, qualquer lista `SLIDE 1, SLIDE 2...`.
   **O texto que está no card foi aprovado por ela: use as palavras dela.** Pode dividir um slide
   longo em dois, juntar dois muito curtos ou cortar indicações como "(capa)", mas não reescreva.
   Se o card só tem o título (sem texto), escreva o carrossel seguindo a habilidade
   `criar-conteudo`, grave no card como `## Texto do carrossel (escrito pelo Claude)` e siga;
   no resumo, avise que esse texto precisa da revisão dela.
   Se houver duas versões em conflito e não der para saber qual vale, não gere: comente no card
   o que faltou e siga para o próximo.

3. **Escolher o modelo.** Campo **Modelo** do card; se for `Claude escolhe` ou vazio, escolha pelo
   catálogo (`referencias/modelos.md`) e pelos favoritos de `marca/visual.md`, variando em relação aos
   últimos 2 carrosséis do `historico.md`. Modelos próprios dela ficam em `~/fabrica-de-conteudo/modelos-proprios/`.

4. **Fotos.** Se o card tem arquivos no campo **Fotos**, baixe (`notion-get-file-download-urls` e
   curl) para a pasta do carrossel e use-as primeiro, na ordem (a 1ª vai na capa). Senão, use fotos de
   `marca/fotos/` que combinem com o tema, sem repetir a mesma foto em dois slides. Sem fotos: use
   modelos e slides sem foto. Regras de foto do `visual.md` valem sempre (nada de antes e depois).

5. **Montar e gerar as imagens** seguindo `referencias/gerar-imagens.md`: pasta
   `carrosseis/<aaaa-mm-dd>-<titulo-curto>/`, `carrossel.html` a partir do modelo, cores e fontes
   da marca, um slide por `<section>`, imagens `slide-01.png`, `slide-02.png`...

6. **Conferir cada imagem** abrindo o PNG com a ferramenta de leitura de imagem: texto cortado,
   letra pequena demais para celular, texto sobre o rosto, contraste ruim, slide vazio, erro de
   digitação em relação ao card. Corrija o HTML e gere de novo o que precisar (no máximo 3 voltas).

7. **Subir no card** seguindo `referencias/subir-no-notion.md`: as imagens e a legenda numa seção
   `## 🎨 Arte pronta · <dd/mm>` no fim do card, e **Etapa → 🎨 Arte pronta**.

8. **Registrar** no fim de `~/fabrica-de-conteudo/historico.md`:
   `<data> · <título> · modelo <modelo> · <n> slides · <pasta>`.

No máximo **8 cards** por rodada; o resto fica para a próxima.

## Regras

- No máximo **10 slides** por carrossel (capa + até 8 + chamada). Se o texto tiver mais, junte
  slides curtos; se ainda passar, gere com 10 e avise no resumo que encurtou.
- Uma ideia por slide, pouco texto. Letra legível no celular: o corpo do texto nunca abaixo de ~32 px.
- Capa: frase curta e grande (até ~10 palavras), com "arrasta →" ou equivalente.
- Último slide: a chamada principal dela (`perfil.md`), igual ao card.
- Post estático: um `<section>` só, com o modelo que combinar.
- `@` dela em todo slide (o modelo já tem o lugar).
- Nunca invente texto, número, depoimento ou selo que não está no card.
- Se ela pedir para **refazer em outro modelo**: gere de novo na mesma pasta com sufixo
  (`-v2`), suba como nova seção `## 🎨 Arte pronta · <dd/mm> · <modelo>` e não apague a anterior.

## Fim

Resumo curto: cards feitos (título + modelo + nº de slides), cards pulados e por quê, e os textos
escritos pelo Claude que precisam de revisão.
