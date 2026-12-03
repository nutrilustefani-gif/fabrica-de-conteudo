# Catálogo dos modelos de carrossel

Os arquivos ficam em `~/.claude/skills/gerar-carrosseis/modelos/`. Cada um é uma página HTML com
vários tipos de slide de exemplo. **O texto dos modelos é só exemplo: nunca reaproveite.**

| Modelo (campo Modelo) | Arquivo | Cara | Melhor para |
|---|---|---|---|
| Post de texto | `post-de-texto.html` | Post de rede social: foto de perfil, nome, @ e texto grande | opinião, reflexão, bastidor, frase forte, desabafo; conteúdo bem pessoal |
| Revista | `revista.html` | Capa com foto inteira e título serifado; miolo como página de revista, índice numerado, frase em fundo escuro | conteúdo educativo elegante, explicação, história com fotos, "o que eu faço" |
| Colagem | `colagem.html` | Álbum de recortes: papel com textura, polaroides com fita, títulos em caixas escuras, bilhete à mão, selo | história pessoal, jornada, antes do método (sem antes e depois de corpo), aprendizados, bastidores |
| Caderno | `caderno.html` | Bloco de notas do celular ou folha de caderno; checklist, lista numerada, letra à mão | checklist, passo a passo, rotina, "anota aí", lista de compras, organização |
| Impacto | `impacto.html` | Letras enormes em fundo de cor chapada, números gigantes, mito e verdade | "3 erros", mito x verdade, opinião forte, conteúdo de alcance, um ponto por slide |

## Como escolher (quando o card diz "Claude escolhe")

1. Comece pelos **favoritos** do `marca/visual.md`.
2. Combine a função do conteúdo com a coluna "Melhor para":
   - lista / passo a passo / checklist → Caderno ou Impacto
   - história / jornada / bastidor → Colagem ou Post de texto
   - explicação educativa → Revista ou Impacto
   - opinião / reflexão curta → Post de texto ou Impacto
3. Não use o mesmo modelo 3 vezes seguidas (veja `historico.md`).
4. Pouca ou nenhuma foto disponível → Post de texto, Caderno ou Impacto.

## Tipos de slide em cada modelo

- **Post de texto:** capa (texto grande + `mark` colorido), texto, lista (`ol`/`ul`), com imagem, chamada. Classe `alt` alterna o fundo.
- **Revista:** `capa` (foto inteira + título), página de texto (`chapeu`, `h2` com `<em>`, `fio`, `p`), página com `foto-topo`, índice (`itens`), `frase` (fundo escuro), chamada (`botao`).
- **Colagem:** `capa` (foto inteira + `titulo-capa` + `apoio` com `<u>`), papel listrado (padrão), `creme`, `escuro`; blocos `caixas` (cada `<span>` é uma linha; `inv` = caixa branca), `fotos` (1 a 3 `polaroide`, `uma` para foto grande), `texto`, `forte`, `bilhete` (`azul`), `mao`, `caixa`, `selo` (só número real), `lista`.
- **Caderno:** `capa`, checklist (`checks`, `li.feito` = riscado), `numeros`, `folha-pautada margem` (folha de caderno), `mao`, `mark` (marca-texto).
- **Impacto:** capa, `claro`, `destaque` (fundo da cor 3), `numero` gigante, `etiqueta mito`/`verdade`, `foto-circulo`, `mark`.

Pode misturar tipos de slide dentro do mesmo modelo para dar ritmo (ex.: na Colagem, alternar papel
listrado, creme e escuro; no Impacto, alternar fundo escuro e claro). Não misture dois modelos no
mesmo carrossel.
