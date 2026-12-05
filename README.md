# Meu Financeiro — GitHub Pages

Este pacote contém somente os arquivos da aplicação. Ele não contém dados financeiros. Depois de habilitada a autenticação Microsoft, cada usuário grava `meu-financeiro.json` na pasta privada do aplicativo no próprio OneDrive (`Apps/Meu Financeiro`).

## Publicar no GitHub Pages

1. Envie todos os arquivos desta pasta para a raiz do repositório `meu-financeiro-web`.
2. Em **Settings → Pages**, escolha **Deploy from a branch**, a branch `main` e a pasta `/ (root)`.
3. Ative o GitHub Pages e confirme a URL publicada.

## Habilitar o OneDrive

1. No Microsoft Entra admin center, registre um aplicativo com suporte a **Personal Microsoft accounts only**.
2. Em **Authentication**, adicione a plataforma **Single-page application (SPA)** e registre como redirect URI a URL HTTPS do GitHub Pages, por exemplo `https://apkoffstore-Ricardinho22.github.io/meu-financeiro-web/`.
3. Em **API permissions**, adicione Microsoft Graph → Delegated permission `Files.ReadWrite.AppFolder`. O código também solicita `User.Read` para autenticação.
4. Copie o **Application (client) ID** para `clientId` em `onedrive-config.js` e publique o arquivo atualizado.

O Client ID é identificador público de uma aplicação de navegador. Não coloque client secret neste site. O consentimento solicitado limita a aplicação à pasta própria do app no OneDrive. O arquivo JSON é criado no primeiro acesso e passa a ser usado para carregar e salvar os lançamentos nos acessos seguintes.

## Instalar como aplicativo

Abra a URL HTTPS no Chrome ou Edge e escolha **Instalar página como aplicativo** no menu do navegador.
