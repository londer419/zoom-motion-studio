# Zoom Motion Studio

Ferramenta web mobile-first para transformar várias fotos em um vídeo vertical com movimento de zoom suave.

## Como usar
1. Abra `index.html` no Chrome (ou publique o repositório com GitHub Pages).
2. Toque em **Adicionar fotos** e selecione as imagens.
3. Toque em **Gerar vídeo** e mantenha a página aberta até terminar.
4. O arquivo será baixado automaticamente.

## Configurações
- Vertical 9:16, 720 × 1280
- 3 segundos por foto
- Zoom suave alternando aproximação e afastamento
- Gravação em tempo real via Canvas + MediaRecorder
- MP4 quando suportado pelo navegador; WebM como alternativa

## Publicar com GitHub Pages
No GitHub, abra **Settings → Pages**, escolha **Deploy from a branch**, selecione `main` e a pasta `/(root)`, e salve. Aguarde a publicação.

> Observação: o suporte a MP4 depende do navegador/dispositivo. Em navegadores sem gravação MP4, o app baixa WebM.
