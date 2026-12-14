# GRÃO LUNAR — Identidade Visual (prancha única, estilo Behance)

Site de apresentação da identidade visual conceitual **GRÃO LUNAR**, café fictício de
portfólio. A torra é lida como fases da lua: Clara = crescente, Média = meia-lua,
Escura = lua cheia. Logo e sistema por **Lucas Rodrigues**.

> Projeto conceitual — marca fictícia. Fotos e vídeo de aplicação gerados com IA
> a partir do sistema da marca.

## Como publicar no GitHub Pages

1. Crie um repositório (ex.: `grao-lunar`) e envie **o conteúdo desta pasta**
   (`index.html`, `styles.css`, `script.js`, `assets/`) para a raiz dele.
2. No repositório: **Settings → Pages → Build and deployment → Deploy from a branch**,
   branch `main`, pasta `/ (root)`. Salve.
3. Em 1–2 minutos o site fica em `https://SEU-USUARIO.github.io/grao-lunar/`.

Sem framework e sem build: é HTML + CSS + JS puro. Página única em coluna de
1400px, sem menu: vídeo de abertura, capa, conceito, símbolo, versões, cores,
tipografia, aplicações e fechamento, como um projeto do Behance.

## Estrutura

- `index.html` — as 9 seções (hero, conceito/torras, símbolo, cores, tipografia,
  moodboard, aplicações, vídeo, fechamento)
- `styles.css` — sistema visual único (Noite `#17161F`, Brasa `#E9693B`,
  Lua `#F1EDE4`, apoio `#2A2833`; Figtree via Google Fonts)
- `script.js` — interações: torras (botões + slider), grade de construção,
  versões do logo por fundo, copiar HEX, espécime tipográfico, filtro de
  aplicações, lightbox com teclado, vídeo com autoplay mudo ao entrar na tela
- `assets/` — fotos otimizadas em WebP (máx. 1400px), logos PNG originais da
  marca (lettering em curvas, nunca redesenhado) e vídeo comprimido (<1 MB)

## Acessibilidade

Alt em todas as imagens, foco visível, alvos de toque ≥ 44px, navegação do
lightbox por teclado (Esc, ←, →), `prefers-reduced-motion` respeitado e a regra
do sistema: texto Lua nunca sobre Brasa.

## V3 — proposta animada (14/12/2026)
Prancha Behance viva: vídeo na abertura, indicador de fase pelo scroll,
conceito com eclipse arrastável (Clara/Média/Escura), construção do símbolo
se desenhando, versões invertíveis ao toque, cores que expandem e copiam HEX,
tipografia viva ao mouse, pranchas com reveal/parallax sutil e lightbox.
GSAP + ScrollTrigger via CDN com fallback total em CSS/JS puro;
prefers-reduced-motion respeitado.
