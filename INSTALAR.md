# Instalar a Fábrica de Conteúdo (instruções para o Claude)

Você está instalando o kit **Fábrica de Conteúdo** da Luana Stéfani no computador de uma aluna,
a pedido dela. Ela é iniciante: fale em português simples, sem termos técnicos, uma etapa por vez,
e diga em uma frase o que cada comando faz antes de rodar. Nada aqui apaga arquivos dela.

O que a instalação faz:
1. Baixa o kit do GitHub (repositório público `nutrilustefani-gif/fabrica-de-conteudo`).
2. Copia as 5 habilidades para a pasta de habilidades do Claude (`~/.claude/skills/`).
3. Cria a pasta de trabalho dela, `~/fabrica-de-conteudo/`.
4. Confere o Google Chrome e os conectores do Notion e do Google Drive.

## 1. Descobrir o sistema

Veja se é Mac ou Windows (pelo ambiente da sessão). Use os comandos da seção certa.

## 2. Baixar e copiar as habilidades

**Mac** (Bash):

```bash
cd /tmp && rm -rf fabrica-de-conteudo-main fabrica.zip
curl -fsSL -o fabrica.zip https://github.com/nutrilustefani-gif/fabrica-de-conteudo/archive/refs/heads/main.zip
unzip -oq fabrica.zip
mkdir -p ~/.claude/skills
for s in configurar-fabrica ideias-das-sessoes gerar-carrosseis criar-conteudo atualizar-fabrica; do
  rm -rf ~/.claude/skills/$s && cp -R /tmp/fabrica-de-conteudo-main/skills/$s ~/.claude/skills/
done
ls ~/.claude/skills
```

**Windows** (PowerShell):

```powershell
$t = "$env:TEMP\fabrica"; Remove-Item $t -Recurse -Force -ErrorAction SilentlyContinue
New-Item -ItemType Directory -Force $t | Out-Null
Invoke-WebRequest "https://github.com/nutrilustefani-gif/fabrica-de-conteudo/archive/refs/heads/main.zip" -OutFile "$t\kit.zip"
Expand-Archive "$t\kit.zip" -DestinationPath $t -Force
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
foreach ($s in "configurar-fabrica","ideias-das-sessoes","gerar-carrosseis","criar-conteudo","atualizar-fabrica") {
  Remove-Item "$HOME\.claude\skills\$s" -Recurse -Force -ErrorAction SilentlyContinue
  Copy-Item "$t\fabrica-de-conteudo-main\skills\$s" "$HOME\.claude\skills\" -Recurse -Force
}
Get-ChildItem "$HOME\.claude\skills"
```

Só essas 5 pastas são substituídas. Outras habilidades que ela já tenha ficam como estão.

## 3. Criar a pasta de trabalho

Crie (sem apagar nada que já exista) `~/fabrica-de-conteudo/` com estas pastas:

```
fabrica-de-conteudo/
  marca/            perfil.md, voz.md, visual.md, aprendizados.md (a configuração preenche)
  marca/fotos/      fotos dela para os carrosséis
  marca/referencias/  prints de carrosséis que ela admira
  marca/materiais/  mapa da marca, posicionamento, textos dela (PDF, Word, print...)
  modelos-proprios/ modelos de carrossel criados a partir das referências dela
  carrosseis/       os carrosséis gerados (uma pasta por carrossel)
```

Mac: `mkdir -p ~/fabrica-de-conteudo/{marca/fotos,marca/referencias,marca/materiais,modelos-proprios,carrosseis}`
Windows: `"marca\fotos","marca\referencias","marca\materiais","modelos-proprios","carrosseis" | % { New-Item -ItemType Directory -Force "$HOME\fabrica-de-conteudo\$_" | Out-Null }`

Grave em `~/fabrica-de-conteudo/versao.txt` a data de hoje ("Kit instalado em dd/mm/aaaa").

Abra a pasta para ela ver onde fica (Mac: `open ~/fabrica-de-conteudo`; Windows:
`explorer "$HOME\fabrica-de-conteudo"`) e diga o caminho completo.

## 4. Conferir o Google Chrome

- Mac: existe `/Applications/Google Chrome.app`?
- Windows: existe `C:\Program Files\Google\Chrome\Application\chrome.exe` (ou o Microsoft Edge em
  `C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe`, que também serve)?

Se não tiver, peça para ela instalar em google.com/chrome antes de gerar carrosséis.

## 5. Conferir os conectores

Veja se nesta sessão existem ferramentas do **Notion** e do **Google Drive**.
Se faltar algum, explique como ligar:

1. No app do Claude, clique no **+** ao lado da caixa de mensagem e depois em **Conectores**
   (ou abra claude.ai → **Configurações** → **Conectores**).
2. Procure **Notion**, clique em **Conectar** e autorize, marcando todas as páginas.
3. Faça o mesmo com **Google Drive**, entrando com a conta do Google onde ficam as gravações do Meet.
4. Depois de conectar, abra uma sessão nova para os conectores aparecerem.

## 6. Terminar

Diga para ela, nesta ordem e com estas palavras (adaptando o caminho):

1. "Pronto, o kit está instalado. A sua pasta é: <caminho completo>."
2. O que ainda falta (Chrome, conector), se faltar, e como resolver.
3. "Antes de configurar, separe (quanto mais você trouxer, mais o Claude escreve como você):
   - na pasta **marca/materiais**: mapa da marca, posicionamento, apresentação dos serviços e
     3 a 5 textos que você escreveu (legendas, roteiros). Se não tiver, tudo bem;
   - na pasta **marca/referencias**: prints de 3 a 10 carrosséis que você ama (capa e 1 ou 2
     slides de dentro). Se não tiver, eu crio referências pra você escolher;
   - na pasta **marca/fotos**: fotos suas para os carrosséis (opcional)."
4. "Depois, abra uma **sessão nova** no app, escolha a pasta **fabrica-de-conteudo** e digite
   **/configurar-fabrica**. Eu vou te fazer perguntas sobre você, o seu público, a sua oferta, o
   seu jeito de falar e o seu visual, no máximo 3 de cada vez. Leva uns 40 minutos e dá para parar
   e continuar outro dia."
