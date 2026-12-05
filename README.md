# Meu Financeiro — GitHub Pages

Este pacote contém somente os arquivos da aplicação. Ele não contém dados financeiros. Depois de habilitada a autenticação Microsoft, o sistema lê e atualiza `meu-financeiro.json` na pasta própria do aplicativo no OneDrive (`OneDrive/Aplicativos/MEU FINANCEIRO`). O arquivo deve ser criado pelo usuário antes da primeira conexão.

## Publicar no GitHub Pages

1. Envie todos os arquivos desta pasta para a raiz do repositório `meu-financeiro-web`.
2. Em **Settings → Pages**, escolha **Deploy from a branch**, a branch `main` e a pasta `/ (root)`.
3. Ative o GitHub Pages e confirme a URL publicada.

## Habilitar o OneDrive

1. No Microsoft Entra admin center, registre o aplicativo com o nome **MEU FINANCEIRO** e suporte a **Personal Microsoft accounts only**. O nome faz a pasta do app corresponder a `Aplicativos/MEU FINANCEIRO` no OneDrive.
2. Em **Authentication**, adicione a plataforma **Single-page application (SPA)** e registre como redirect URI a URL HTTPS do GitHub Pages, por exemplo `https://apkoffstore-Ricardinho22.github.io/meu-financeiro-web/`.
3. Em **API permissions**, adicione Microsoft Graph → Delegated permission `Files.ReadWrite.AppFolder`. O código também solicita `User.Read` para autenticação.
4. Copie o **Application (client) ID** para `clientId` em `onedrive-config.js` e publique o arquivo atualizado.

O Client ID é identificador público de uma aplicação de navegador. Não coloque client secret neste site. O consentimento solicitado limita a aplicação à pasta própria do app no OneDrive. Crie `meu-financeiro.json` dentro de `OneDrive/Aplicativos/MEU FINANCEIRO` antes de conectar; o sistema não cria um arquivo vazio e preserva os dados existentes ao carregar e salvar lançamentos.

O arquivo precisa conter um JSON válido no formato do sistema, com `schemaVersion: 1` e `months`. Para um arquivo inicial sem lançamentos, use `{"schemaVersion":1,"months":{}}`.

## Instalar como aplicativo

Abra a URL HTTPS no Chrome ou Edge e escolha **Instalar página como aplicativo** no menu do navegador.
