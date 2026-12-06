# Meu Financeiro — GitHub Pages

O aplicativo não envia dados financeiros ao GitHub. Para sincronizar com o OneDrive, use o aplicativo de sincronização do OneDrive no computador e selecione o arquivo local sincronizado `OneDrive/Aplicativos/MEU FINANCEIRO/meu-financeiro.json` pelo botão **Conectar OneDrive**. O navegador lê e grava diretamente nesse arquivo; o OneDrive sincroniza as alterações com a nuvem.

## Publicar no GitHub Pages

1. Envie todos os arquivos desta pasta para a raiz do repositório `meu-financeiro-web`.
2. Em **Settings → Pages**, escolha **Deploy from a branch**, a branch `main` e a pasta `/ (root)`.
3. Ative o GitHub Pages e confirme a URL publicada.

## Conectar o arquivo do OneDrive

1. Confirme que o OneDrive está instalado e sincronizando a pasta `Aplicativos/MEU FINANCEIRO` neste computador.
2. Crie ali o arquivo `meu-financeiro.json` (ou copie o arquivo de dados existente).
3. Abra o site no Chrome ou Edge, clique em **Conectar OneDrive** e escolha esse arquivo. Quando o navegador perguntar, permita acesso de leitura e gravação.
4. As alterações feitas no sistema são gravadas no arquivo selecionado. O botão **Atualizar do OneDrive** recarrega o arquivo. Depois de fechar e reabrir o site, selecione o arquivo novamente.

Não é necessário cadastrar um aplicativo Microsoft, fornecer Client ID ou criar segredo. O acesso é concedido pelo seletor de arquivos do navegador somente ao arquivo escolhido. O site precisa ser aberto por HTTPS e o arquivo precisa estar disponível localmente por meio do OneDrive.

O arquivo precisa conter um JSON válido no formato do sistema, com `schemaVersion: 1` e `months`. Para um arquivo inicial sem lançamentos, use `{"schemaVersion":1,"months":{}}`. Se já houver lançamentos, conecte o JSON exportado com esses dados.

## Instalar como aplicativo

Abra a URL HTTPS no Chrome ou Edge e escolha **Instalar página como aplicativo** no menu do navegador.
