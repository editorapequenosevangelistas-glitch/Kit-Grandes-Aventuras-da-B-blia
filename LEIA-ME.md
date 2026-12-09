# Pequenos Evangelistas – página de vendas

Site estático (HTML). Publicado pelo GitHub Pages com o domínio pequenosevangelistas.com.br (arquivo CNAME).

## Pastas
- index.html: a página inteira
- img/: imagens otimizadas
- video/anuncio.mp4: vídeo de 47 s (720x1280, ~3 MB)
- CNAME: domínio personalizado

## DNS na Locaweb (Painel > Domínios > Gerenciar DNS)
Apex (pequenosevangelistas.com.br), 4 registros tipo A:
185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
www: registro CNAME apontando para SEU-USUARIO.github.io
No GitHub: Settings > Pages > Custom domain = pequenosevangelistas.com.br e marque Enforce HTTPS (aparece depois que o DNS propagar, até 24 h).

## Checkout
O link da Ticto está na variável CHECKOUT_URL, no final do index.html.
