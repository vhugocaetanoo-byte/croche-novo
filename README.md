# 500 Receitas de Crochê com Videoaulas — página de vendas

Site estático (HTML + CSS + JS inline), sem build. Deploy na Vercel.

## Estrutura
```
index.html          página completa (CSS e JS inline)
assets/
  favicon.svg
  og-image.jpg      imagem de compartilhamento (1200x630)
  poster-*.webp     capas dos 3 vídeos de demonstração
  images/           fotos dos carrosséis, hero e depoimentos (webp)
vercel.json         cache longo para /assets e headers de segurança
robots.txt
```

## Publicar na Vercel
1. Importe o repositório na Vercel (framework: **Other**, sem build command, sem output directory).
2. Cada push na branch `main` publica automaticamente.

## Pontos de atenção
- Rastreamento: apenas o script do UTM Tracker no `<head>` do `index.html`.
- Checkout: todos os botões apontam para `pay.wiapy.com` (links diretos, sem montar URL por JS).
- Os 3 vídeos de demonstração ainda usam links do Dropbox (`data-src`); migrar para um host de vídeo (ex.: Bunny Stream) melhora velocidade e estabilidade.
- Se o domínio final não for `cursodecroche.vercel.app`, atualize `canonical` e `og:url`/`og:image` no `<head>`.
