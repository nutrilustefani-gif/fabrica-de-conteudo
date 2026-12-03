# Montar o HTML e gerar as imagens

## 1. Pasta e arquivo

```
~/fabrica-de-conteudo/carrosseis/<aaaa-mm-dd>-<titulo-curto-sem-acento>/
  carrossel.html
  fotos usadas (copie para cá as fotos do carrossel)
  slide-01.png, slide-02.png, ...
  legenda.txt
```

Copie o modelo (`~/.claude/skills/gerar-carrosseis/modelos/<modelo>.html` ou
`~/fabrica-de-conteudo/modelos-proprios/<modelo>.html`) para `carrossel.html` e então:

1. **Cores e fontes:** troque as variáveis do `:root` pelas do `marca/visual.md`. Se a fonte da marca
   for outra, troque também a linha `<link href="https://fonts.googleapis.com/css2?family=...">`
   (Google Fonts) e as variáveis `--fonte-...`.
2. **Slides:** apague os `<section class="slide ...">` de exemplo e escreva um por slide do texto,
   usando os tipos do modelo (veja `modelos.md`). Mantenha a `div.encaixar` em volta do conteúdo.
3. **Nome e @:** troque "Nome da Profissional", "NS" (iniciais) e "@arroba" pelos dela.
4. **Fotos:** `src` com o nome do arquivo copiado para a pasta (ex.: `src="foto-1.jpg"`).
   Slide sem foto: apague o bloco da foto (não deixe a área listrada vazia).
5. **Não mexa no `<script>` do fim.** Ele mostra um slide por vez quando o endereço termina em
   `#3`, numera os slides e diminui a letra se o texto não couber.
6. Destaques com parcimônia: `<mark>`, `<em>`, `<b>` em 1 ou 2 palavras por slide, palavras que já
   estão no texto.

Acentos e aspas: o arquivo é UTF-8; escreva normalmente. Escape `<` e `&` do texto (`&lt;`, `&amp;`).

## 2. Gerar um PNG por slide (Chrome sem janela)

Conte os slides (`<section class="slide`) e rode um comando por slide, trocando N.

**Mac:**

```bash
CHROME="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
P="$HOME/fabrica-de-conteudo/carrosseis/<pasta>"
for N in 1 2 3 4 5 6 7 8; do
  "$CHROME" --headless=new --disable-gpu --hide-scrollbars --force-device-scale-factor=1 \
    --window-size=1080,1350 --virtual-time-budget=6000 \
    --screenshot="$P/slide-$(printf %02d $N).png" "file://$P/carrossel.html#$N"
done
```

**Windows (PowerShell):**

```powershell
$chrome = "C:\Program Files\Google\Chrome\Application\chrome.exe"
if (-not (Test-Path $chrome)) { $chrome = "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" }
$p = "$HOME\fabrica-de-conteudo\carrosseis\<pasta>"
$url = "file:///" + ($p -replace '\\','/' -replace ' ','%20') + "/carrossel.html"
1..8 | ForEach-Object {
  $n = $_; $png = "$p\slide-{0:D2}.png" -f $n
  & $chrome --headless=new --disable-gpu --hide-scrollbars --force-device-scale-factor=1 `
    --window-size=1080,1350 --virtual-time-budget=6000 "--screenshot=$png" "$url#$n" | Out-Null
}
```

Troque `1 2 3 ... 8` / `1..8` pelo número de slides. Se o Chrome estiver aberto, tudo bem: o modo
`--headless` roda separado.

Se o PNG sair com o tamanho errado ou sem a fonte da marca (veio uma fonte genérica), aumente
`--virtual-time-budget` para 10000 e confira a internet (as fontes vêm do Google Fonts).

## 3. Conferir

Abra cada PNG com a ferramenta de leitura de imagem e confira: tudo dentro do slide, letra grande o
bastante, sem texto em cima do rosto, foto inteira quando é polaroide, contraste bom, mesmo texto do card.
Corrija o HTML (tamanho, quebra de linha, posição da foto com `object-position`) e gere de novo só
os slides que mudaram.

Para mostrar a prévia para ela numa rodada com ela, abra `carrossel.html` sem `#`: a página mostra
todos os slides lado a lado (Mac: `open`; Windows: `start`).

## 4. Legenda

Grave a legenda do card em `legenda.txt` (sem mudar as palavras). Se o card não tiver legenda,
escreva uma de 3 a 5 linhas na voz dela seguindo `criar-conteudo/referencias/formatos.md` e avise
no resumo que é sugestão.
