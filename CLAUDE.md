# Padrão Luminar

Padrão visual aprovado em 22/12/2026. Todo agente e toda tela nova seguem este arquivo.
Referência viva: `painel/index.html` (app) e `site/index.html` (página de apresentação).

## Cores
- Fundo do app: branco `#FFFFFF`
- Grafite Noturno `#121417` (60%, principal)
- Prata Névoa `#D9DCE1` (30%, secundária)
- Laranja Incandescente `#FF5A1F` (10%, destaque; hover `#E84E15`)
- Botão laranja usa texto branco (decisão do dono, mesmo com contraste 3,12; não trocar sem pedir)

## Tipografia e medidas
- Fonte Figtree
- Use os tokens do `:root` do painel: `--fs-*`, `--r-*`, `--sp-*`, `--h-ctl`, `--t-1`, `--t-2`

## Componentes e comportamento
- Botões, chips e abas em formato pílula, alvo mínimo de 2.5rem (2.75rem no toque)
- Cartões brancos com borda Prata; blocos Grafite só para destaque
- Celular primeiro: sem rolagem lateral, tabelas viram cartões, menu vira barra inferior
- Modais prendem o foco, fecham no Esc e devolvem o foco
- Animações curtas, desligadas com `prefers-reduced-motion`
- Ícones de linha do mesmo sprite
- Imagens: espaços reservados até chegar o pack do dono
- Dados fictícios sempre marcados como exemplo
- Textos em português do Brasil
- Design original: não copiar layout ou marca de outras empresas
