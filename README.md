# GRÃO LUNAR — Identidade Visual (proposta animada, scroll-scrub)

Site de apresentação da identidade visual conceitual **GRÃO LUNAR**, café fictício de
portfólio. A torra é lida como fases da lua: Clara = crescente, Média = meia-lua,
Escura = lua cheia. Logo e sistema por **Lucas Rodrigues**.

> Projeto conceitual — marca fictícia. Fotos e vídeo de aplicação gerados com IA
> a partir do sistema da marca.

## A experiência (v6: desktop com cenas fixadas; mobile fluido sem pin, galeria com swipe)

Narrativa única tipo projeto Behance, sem abas/menu, mas **tudo acontece com a
rolagem**: sete cenas fixadas (pinned) dirigidas por scroll-scrub —

1. **Abertura** — vídeo da lua na crema full-screen; ao rolar, recua com máscara
   arredondada e o título cresce e sai.
2. **Conceito** — a sombra atravessa a lua Clara → Média → Escura com a rolagem,
   fundo transiciona Lua → Brasa → Noite, com platôs de permanência em cada fase (22% do percurso parado em Clara/Média/Escura); slider e botões assentam nas fases.
3. **Símbolo** — grade de construção se desenha com o scrub; versões invertem ao toque.
4. **Cores** — colunas abrem uma a uma com a rolagem; clique copia o HEX.
5. **Tipografia** — peso do espécime engrossa com a rolagem (slider/mouse refinam).
6. **Aplicações** — pranchas verticais (paisagens grandes, retratos em díptico), tudo visível só descendo, com lightbox.
7. **Fechamento** — OBRIGADO com tracking abrindo no scrub.

Indicador fixo de fase da lua enche com o progresso total da página.

## Técnica

HTML + CSS + JS puro, sem build. O motor de scrub é JS próprio (rAF lendo scroll
+ `position: sticky`), então **funciona mesmo se o CDN falhar**; GSAP/ScrollTrigger
via CDN apenas refinam microinterações. `prefers-reduced-motion` desliga o scrub
e mostra os estados finais legíveis.

## Como publicar no GitHub Pages

Envie `index.html`, `styles.css`, `script.js` e `assets/` para a raiz do
repositório e ative **Settings → Pages → Deploy from a branch** (`main`, `/ (root)`).
