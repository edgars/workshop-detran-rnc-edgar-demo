# Design

## Context

Campos da tela legada, na ordem em que devem ser renderizados. A coluna *Componente* usa os nomes
genéricos mapeados para shadcn/ui no design da fundação.

| Campo | Rótulo | Componente | Máscara | Comportamento | Obrigatório | Coluna da lista |
|---|---|---|---|---|---|---|
| nomeusr | Nomeusr | input | — | — | não | não |
| field4 | Field 4 | input | — | — | não | não |
| idportador | Idportador | lookup | — | — | não | sim |
| portaux1 | Portaux1 | lookup | — | — | não | sim |
| portaux2 | Portaux2 | lookup | — | — | não | sim |
| statususuario | Statususuário | select | — | — | não | não |
| idusr | Idusr | read-only | — | — | sim | não |

## Goals / Non-Goals

**Goals:**
- Reproduzir o cadastro do legado sem inventar campo, tela ou regra.
- Cada `RK-…` aplicada em um ponto único e comentado do código.

**Non-Goals:**
- Migrar dados do legado.
- Funcionalidades que o legado não tinha.

## Decisions

- **Onde cada regra vale** — `RK-8146709f1e85`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-7b37ecbc34d6`, `RK-08232e0b1a8a`, `RK-f7a741a9a4a8`: a definir — ler a regra antes de escolher a camada
- **`idportador` é um lookup de Portador** — select carregado de `/api/portadors`; grava o id do registro escolhido.
- **`portaux1` é um lookup de Portador** — select carregado de `/api/portador`; grava o id do registro escolhido.
- **`portaux2` é um lookup de Portador** — select carregado de `/api/portador`; grava o id do registro escolhido.
- **Validação dupla** — campos obrigatórios validados no formulário e na API; a API é a última palavra.

## Evidência do legado

Condições que o gerador não conseguiu expressar em linguagem de domínio. São evidência para quem implementa, não comportamento a reproduzir; o cenário usa o gatilho genérico.

- `RK-8146709f1e85` — origem (origem: `UDmd.pas:1012`); condição legada: `Change handler on QEdUsrSENHA`

## Risks / Trade-offs

- [Regra ambígua implementada errado] → cada NEEDS REVIEW leva `// TODO(review): RK-…`; QA confere pelo MCP.
- [Coluna inventada para campo a confirmar] → sem origem confirmada, o campo não vira coluna.
