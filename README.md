# Paulla Criarte

Aplicativo de celular (PWA) para controlar vendas, clientes a pagar,
mercadorias em estoque e compras de matéria-prima.

Não precisa de loja de aplicativos nem de servidor: é uma página que,
depois de instalada no Android, abre pelo ícone, em tela cheia e
funciona sem internet. Os dados ficam salvos no próprio celular.

## Como publicar no GitHub (grátis)

1. Entre no GitHub e crie um repositório novo, por exemplo `paulla-criarte`
   (pode ser público; o código fica visível, mas os dados da sua mãe não —
   eles nunca saem do celular dela).
2. Envie estes arquivos para o repositório:
   `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`
   (e este `README.md`, se quiser).
3. No repositório, abra **Settings → Pages**.
4. Em **Branch**, escolha `main` e a pasta `/ (root)`, e salve.
5. Em 1 ou 2 minutos o GitHub mostra o endereço, algo como
   `https://SEU-USUARIO.github.io/paulla-criarte/`.

## Como instalar no celular da sua mãe

1. Abra o endereço no Chrome do celular dela.
2. Toque no menu **⋮** e em **“Instalar aplicativo”**
   (ou “Adicionar à tela inicial”).
3. Pronto: o ícone do Paulla Criarte fica na tela inicial e abre
   como aplicativo, mesmo sem internet.

## Backup (importante)

Os registros ficam **só naquele celular**. Se ela trocar de aparelho
ou limpar os dados do Chrome, os registros somem — a menos que exista
backup. No aplicativo, em **Mais → Baixar backup**, ele baixa um arquivo
`.json`. Guarde esse arquivo (por exemplo, mandando para você mesmo no
WhatsApp ou no Google Drive). Para recuperar, use
**Mais → Restaurar um backup** e escolha o arquivo.

## Como atualizar o aplicativo depois

Edite o `index.html`, envie de novo para o GitHub e troque o número da
versão no `sw.js` (ex.: `paulla-criarte-v2` → `paulla-criarte-v3`).
Na próxima vez que ela abrir com internet, o aplicativo se atualiza
sozinho, sem perder os dados.
