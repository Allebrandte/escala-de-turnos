# Escala de turnos

App de escala de turnos para celular (PWA). Funciona offline e guarda os dados no próprio aparelho.

Arquivos: `index.html` (o app), `manifest.webmanifest`, `sw.js` (modo offline) e os ícones `icon-*.png`.

## Publicar no GitHub Pages
1. Crie um repositório público no GitHub (por exemplo `escala-de-turnos`).
2. Envie todos os arquivos desta pasta para a raiz do repositório.
3. Em Settings > Pages, em "Build and deployment", escolha "Deploy from a branch", branch `main`, pasta `/ (root)`, e salve.
4. Depois de 1 a 2 minutos, o app fica em `https://SEU-USUARIO.github.io/escala-de-turnos/`.

## Instalar no iPhone
Abra o endereço no Safari, toque em Compartilhar e em "Adicionar à Tela de Início".

## Atualizar uma versão
Troque o `index.html` no repositório e aumente o número em `CACHE` no `sw.js` (por exemplo `escala-v2`). Os dados do aparelho não são apagados.

## Backup
Aba Perfis > Backup dos dados. Os dados ficam só no aparelho.
