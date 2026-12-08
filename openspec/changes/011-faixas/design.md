# Design

## Context

Campos da tela legada, na ordem em que devem ser renderizados. A coluna *Componente* usa os nomes
genéricos mapeados para shadcn/ui no design da fundação.

| Campo | Rótulo | Componente | Máscara | Comportamento | Obrigatório | Coluna da lista |
|---|---|---|---|---|---|---|
| numeroinicial | Númeroinicial | input | — | — | não | sim |
| numerofinal | Númerofinal | input | — | — | não | sim |
| dataliberacao | Dataliberacao | date | — | — | sim | sim |

## Goals / Non-Goals

**Goals:**
- Reproduzir o cadastro do legado sem inventar campo, tela ou regra.
- Cada `RK-…` aplicada em um ponto único e comentado do código.

**Non-Goals:**
- Migrar dados do legado.
- Funcionalidades que o legado não tinha.

## Decisions

- **Onde cada regra vale** — `RK-342c79492b35`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-daba553c7a3e`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-59c58c5f9851`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-d39ba7a6ac91`: a definir — ler a regra antes de escolher a camada
- **Validação dupla** — campos obrigatórios validados no formulário e na API; a API é a última palavra.

## Evidência do legado

Condições que o gerador não conseguiu expressar em linguagem de domínio. São evidência para quem implementa, não comportamento a reproduzir; o cenário usa o gatilho genérico.

- `RK-342c79492b35` — origem (origem: `UMenuPrincipal.pas:1787`); condição legada: `FSenha.ConfirmaSenha('CADASTRA FAIXAS DE LAUDOS', 'ACE')`
- `RK-daba553c7a3e` — origem (origem: `UMenuPrincipal.pas:1797`); condição legada: `FSenha.ConfirmaSenha('CHECKUP DE FAIXAS DE LAUDOS', 'ACE')`
- `RK-59c58c5f9851` — origem (origem: `UCadLiberacaoDoc.pas:240`); condição legada: `Exit handler on DataLiberacao`
- `RK-d39ba7a6ac91` — origem (origem: `UCadLiberacaoDoc.pas:252`); condição legada: `Change handler on NumeroFinal`

## Risks / Trade-offs

- [Regra ambígua implementada errado] → cada NEEDS REVIEW leva `// TODO(review): RK-…`; QA confere pelo MCP.
- [Coluna inventada para campo a confirmar] → sem origem confirmada, o campo não vira coluna.
