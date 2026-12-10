# Mikosexuals World

Revista digital de fãs para os **5 anos de "Puerto Rican Mami"** (09/12/2021 – 09/12/2026): linha do tempo, vídeos e gerador de carteirinha para postar nos stories.

> Projeto de fãs, sem ligação oficial com a artista. Imagens pertencem aos seus donos.

## Estrutura

```
index.html            página única (HTML + CSS + JS, sem build)
assets/img/           capas e posters
assets/video/         coloque aqui os dois vídeos (veja abaixo)
docs/conteudo.md      textos da revista, para consulta
```

## Vídeos (obrigatório antes de publicar)

Os vídeos não vão no zip. Adicione estes dois arquivos em `assets/video/`, com exatamente estes nomes:

- `coliseo.mp4` — trecho de 1 minuto do show no Coliseo de Puerto Rico
- `videoclipe.mp4` — videoclipe (3:26)

Dica: o GitHub limita arquivos a 100 MB (e avisa a partir de 50 MB). Se passar disso, comprima para H.264/AAC, ou hospede em outro lugar e troque o `src` dos `<video>` no `index.html`.

## Rodar localmente

Abrir o `index.html` direto funciona para ver a página, mas o botão **Baixar imagem** precisa de um servidor local:

```bash
python3 -m http.server 8000
# abra http://localhost:8000
```

## Publicar no GitHub Pages

1. Crie o repositório e envie todos os arquivos (incluindo `.nojekyll`).
2. Em **Settings → Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`.
3. O site fica em `https://SEU-USUARIO.github.io/NOME-DO-REPO/`.

## Fontes

Unbounded e DM Sans, carregadas do Google Fonts (precisa de internet).
