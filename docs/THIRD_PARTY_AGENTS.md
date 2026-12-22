# Agents e skills de terceiros

Este documento registra de onde vêm os agents, skills e comandos em `.claude/`, em que versão foram copiados e sob qual licença.

## Regra de uso

Estes componentes ajudam o trabalho, mas não substituem as decisões do projeto. Em qualquer conflito, vale primeiro o pedido do usuário e depois o que o agent ou a skill sugerir. A identidade da Luminar (paleta, tipografia, tom, descritas no `README.md`) não pode ser trocada por padrões genéricos de nenhuma skill de design.

## Origens

| Origem | Licença | Commit copiado | Copiado em |
|---|---|---|---|
| [wshobson/agents](https://github.com/wshobson/agents) | MIT | `9b7e23a38c2224c4e5d04bcda73b690a529f9e97` | 2026-12-22 |
| [PyModel/designer-skill](https://github.com/PyModel/designer-skill) | MIT | `ae7242f56806e393bda858066082965c34db37ef` | 2026-12-22 |

As licenças estão em `.claude/THIRD_PARTY/`.

## O que veio de wshobson/agents

Agents (13): `ui-designer`, `design-system-architect`, `accessibility-expert`, `frontend-developer`, `backend-architect`, `backend-security-coder`, `security-auditor`, `performance-engineer`, `test-automator`, `tdd-orchestrator`, `deployment-engineer`, `database-architect`, `sql-pro`.

Skills (12): `responsive-design`, `design-system-patterns`, `web-component-design`, `interaction-design`, `accessibility-compliance`, `visual-design-foundations`, `nextjs-app-router-patterns`, `tailwind-design-system`, `react-state-management`, `api-design-principles`, `architecture-patterns`, `postgresql-table-design`.

Comando: `/full-stack-feature`.

Ficaram de fora, de propósito: mobile nativo, GraphQL, event sourcing, CQRS, Temporal e microsserviços, porque a Luminar é uma plataforma web em Next.js com Supabase (repositório `luminar-platform`). Este repositório guarda só os protótipos de front-end.

## O que veio de designer-skill

Skills: `designer-skill`, `ux-designer`. Comandos: `/designer-setup`, `/designer-status`.

O arquivo `.mcp.json` registra o servidor MCP local `@pymodel/designer-skill-mcp`, fixado na versão `0.27.0`. Segundo o `PRIVACY.md` do projeto, ele roda na máquina, não envia telemetria e não precisa de chave. Só consulta o npm para checar versão nova (desligável com `NO_UPDATE_NOTIFIER=1`). O catálogo opcional Niblet só é usado se `NIBLET_TOKEN` estiver definido; não definimos.

## Como atualizar

1. Clonar a origem no commit desejado.
2. Comparar os arquivos copiados com a versão nova e ler o que mudou antes de aceitar.
3. Atualizar a tabela acima com o novo commit e a data.
4. Subir a versão fixada no `.mcp.json` só depois de revisar.
