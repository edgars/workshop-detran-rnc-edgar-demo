# Design

## Context

Campos da tela legada, na ordem em que devem ser renderizados. A coluna *Componente* usa os nomes
genéricos mapeados para shadcn/ui no design da fundação.

| Campo | Rótulo | Componente | Máscara | Comportamento | Obrigatório | Coluna da lista |
|---|---|---|---|---|---|---|
| descricaoanalise | Descriçãoanálise | input | — | — | não | sim |
| resumo | Resumo | input | — | — | não | sim |
| idanalise | Idanalise | input | — | — | sim | sim |

## Goals / Non-Goals

**Goals:**
- Reproduzir o cadastro do legado sem inventar campo, tela ou regra.
- Cada `RK-…` aplicada em um ponto único e comentado do código.

**Non-Goals:**
- Migrar dados do legado.
- Funcionalidades que o legado não tinha.

## Decisions

- **Onde cada regra vale** — `RK-7044d60e3fa7`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-b9afbed7dbf8`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-184ac11f83cf`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-5d523f856b15`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-1bfe3e8dcf03`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-8146e2216f3d`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-177445982591`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-04515040279a`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-43f5b8aa0736`: a definir — ler a regra antes de escolher a camada
- **Validação dupla** — campos obrigatórios validados no formulário e na API; a API é a última palavra.

## Evidência do legado

Condições que o gerador não conseguiu expressar em linguagem de domínio. São evidência para quem implementa, não comportamento a reproduzir; o cenário usa o gatilho genérico.

- `RK-7044d60e3fa7` — origem (origem: `UMenuPrincipal.pas:1391`); condição legada: `FSenha.ConfirmaSenha('CADASTRO DE ANALISE', 'ACE')`
- `RK-b9afbed7dbf8` — origem (origem: `UCadAnalise.pas:139`); condição legada: `FSenha.ConfirmaSenha('CADASTRO DE ANALISE', 'INC')`
- `RK-184ac11f83cf` — origem (origem: `UCadAnalise.pas:156`); condição legada: `Change handler on EditCodigo`
- `RK-5d523f856b15` — origem (origem: `UCadAnalise.pas:194`); condição legada: `FSenha.ConfirmaSenha('CADASTRO DE ANALISE', 'ALT')`
- `RK-1bfe3e8dcf03` — origem (origem: `UCadAnalise.pas:211`); condição legada: `FSenha.ConfirmaSenha('CADASTRO DE ANALISE', 'EXC')`

## Risks / Trade-offs

- [Regra ambígua implementada errado] → cada NEEDS REVIEW leva `// TODO(review): RK-…`; QA confere pelo MCP.
- [Coluna inventada para campo a confirmar] → sem origem confirmada, o campo não vira coluna.

## Open Questions

- **NEEDS REVIEW** `RK-177445982591` — Condition: TipoOp = 'ANALISE'
- **NEEDS REVIEW** `RK-43f5b8aa0736` — Condition: (TipoOp = 'ANALISE') or (TipoOp = 'SAIDA')
