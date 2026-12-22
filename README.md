# Luminar: site e painel (protótipos de front-end)

Páginas estáticas, sem build. Abra o `index.html` no navegador.

| Pasta | O que é |
|---|---|
| `site/` | Página de apresentação da Luminar, com vídeos e imagens da marca. |
| `painel/` | Painel do afiliado e do vendedor: início, carteira, canais, pedidos, insights e produtos. |

## Observações

- Os dados do painel (pedidos, saldo, produtos, canais) são **exemplos**. Não há backend ligado.
- Os links gerados no painel (`luminar.link/...`) são de exemplo.
- Fonte: Figtree, carregada do Google Fonts. Com internet desligada, o navegador usa a fonte padrão do sistema.
- Paleta: Grafite Noturno `#121417`, Prata Névoa `#D9DCE1` e Laranja Incandescente `#FF5A1F`, sobre fundo branco.
- O projeto da plataforma em si fica em `conexaworld-cyber/luminar-platform`.

## Agents e skills

Esta pasta traz agents, skills e comandos de terceiros em `.claude/`, mais o servidor MCP do designer-skill em `.mcp.json`. Origem, versão e licenças estão em [`docs/THIRD_PARTY_AGENTS.md`](docs/THIRD_PARTY_AGENTS.md).
