# nenenaroca-postagens

Imagens publicas das postagens do **@nenenaroca** (TikTok / Facebook / Instagram).

Este repositorio existe por um motivo tecnico: a API de publicacao do Instagram **nao aceita upload de
arquivo** — a Meta baixa a imagem de uma **URL publica**. Entao o script de postagem
(`publicar.py`, na pasta do projeto) converte a peca para JPEG, commita aqui e entrega a URL do CDN.

- Pasta das imagens: `postagens/`
- URL usada: `https://cdn.jsdelivr.net/gh/guiosamp/nenenaroca-postagens@main/postagens/<arquivo>.jpg`
  (o `raw.githubusercontent.com` devolveu 404 para arquivos deste repo; o jsDelivr serve certo)

Nao edite nada aqui a mao: quem escreve neste repositorio e o `publicar.py`.
