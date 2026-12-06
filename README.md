# Meu Financeiro

Aplicativo financeiro offline-first. Os dados permanecem no arquivo `meu-financeiro.json` escolhido pelo usuário; o projeto não envia dados financeiros ao GitHub.

## Sincronização com OneDrive ou Google Drive

- **Web:** abra o site no Chrome ou Edge e use **Conectar nuvem** para selecionar `meu-financeiro.json`. A página tem acesso direto pelo seletor do navegador. No computador, selecione o arquivo dentro de uma pasta sincronizada pelo OneDrive ou Google Drive para que as alterações sejam enviadas ao serviço correspondente.
- **Android:** instale o Google Drive e/ou OneDrive e entre na conta desejada. Toque em **Conectar nuvem** e escolha `meu-financeiro.json` pelo seletor de documentos do Android; a seleção do provedor depende dos aplicativos instalados no telefone.
- Use **Atualizar do Drive** ou **Sincronizar nuvem** para buscar as alterações. O aplicativo grava no documento selecionado quando você altera os dados.

O arquivo deve conter JSON válido com `schemaVersion: 1` e `months`. Para iniciar sem lançamentos, use `{"schemaVersion":1,"months":{}}`. Não é necessário Client ID nem serviço pago: a seleção é concedida pelo sistema ou navegador para o documento escolhido. Na versão web, o Google Drive deve estar sincronizado localmente no dispositivo; o site não faz login OAuth direto no Google Drive.

## GitHub Pages

Configure **Settings → Pages → Deploy from a branch**, selecione `main` e `/ (root)`. A aplicação começa em `index.html`.
