# Subir as imagens no card do Notion

Não precisa de chave do Notion: o próprio conector envia o arquivo.

## Para cada PNG, na ordem

1. Chame `notion-create-file-upload` com `filename` = `slide-01.png` (etc.).
   A resposta traz `upload_url`, `upload_headers` (um `authorization`) e `file_upload_id`.
2. Envie o arquivo com curl, usando exatamente o endereço e o cabeçalho da resposta:

   Mac:
   ```bash
   curl -sS -X POST "<upload_url>" -H "authorization: <valor do upload_headers>" \
     -F "file=@$HOME/fabrica-de-conteudo/carrosseis/<pasta>/slide-01.png;type=image/png"
   ```

   Windows (PowerShell): use `curl.exe` (não `curl`, que no PowerShell é outro comando):
   ```powershell
   curl.exe -sS -X POST "<upload_url>" -H "authorization: <valor>" -F "file=@$HOME\fabrica-de-conteudo\carrosseis\<pasta>\slide-01.png;type=image/png"
   ```

   A resposta precisa dizer `"status":"uploaded"` e traz `suggested_markdown`, algo como
   `<image source="file-upload://..." />`. Guarde.
   O endereço vale por pouco tempo: envie logo depois de criar. Se expirar, crie de novo.

## Colocar no card (uma chamada só, depois de enviar todos)

`notion-update-page` com `command: insert_content` no fim da página:

```
## 🎨 Arte pronta · <dd/mm> · <modelo>
<image source="file-upload://..." />
<image source="file-upload://..." />
...
### Legenda
<legenda, uma linha por parágrafo>
```

As imagens enviadas e não colocadas numa página somem depois de um tempo: por isso, coloque no
card logo depois de enviar.

A arte fica no corpo do card. O campo **Fotos** é só para as fotos que ela escolhe para o carrossel:
não coloque a arte lá.

## Mover o card

`notion-update-page` com `command: update_properties`: **Etapa** = `🎨 Arte pronta`.

## Se algo falhar

- Envio falhou: tente mais uma vez com um novo `notion-create-file-upload`.
- Continua falhando: deixe as imagens na pasta do computador, comente no card
  "A arte está pronta no computador: <caminho da pasta>. Não consegui subir no Notion." e
  **não** mude a Etapa.
