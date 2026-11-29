# Agenda IEHP Pompeia: como publicar

## 1. Planilha no Google Drive
1. Envie o arquivo **Agenda IEHP 2027.xlsx** para a pasta da igreja no Drive.
2. Abra o arquivo e use **Arquivo › Salvar como Planilhas Google**. Daqui em diante, use só essa versão em Planilhas Google.
3. Confira em **Arquivo › Configurações** se a localidade está como **Brasil** (datas em dd/mm/aaaa).
4. Não renomeie as abas (**Eventos** e **Ministérios**) nem os títulos da primeira linha. O site usa esses nomes para ler a planilha.

## 2. Publicar a planilha
1. Na planilha: **Arquivo › Compartilhar › Publicar na Web**.
2. Escolha a aba **Eventos**, formato **Valores separados por vírgula (.csv)**, e clique em **Publicar**. Copie o link.
3. Repita para a aba **Ministérios** e copie o segundo link.

## 3. Ligar o site à planilha
Abra o arquivo **config.js** e cole os dois links entre as aspas:

```js
eventosCsv: "link da aba Eventos",
ministeriosCsv: "link da aba Ministérios",
```

Enquanto os links estiverem vazios, o site mostra os dados de exemplo dos arquivos eventos.csv e ministerios.csv.

## 4. Subir no GitHub
1. No repositório do painel da TV, clique em **Add file › Upload files**.
2. Arraste a pasta **agenda** inteira (index.html, config.js, logo e os dois .csv) e clique em **Commit changes**.
3. Se o GitHub Pages já estiver ativo nesse repositório, a agenda fica em:
   `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/agenda/`

## 5. Quem atualiza
Compartilhe a planilha como **Editor** com quem pode mexer na agenda. Tudo o que for salvo na planilha aparece no site, normalmente em até 5 minutos (é o tempo que o Google leva para atualizar a versão publicada).
