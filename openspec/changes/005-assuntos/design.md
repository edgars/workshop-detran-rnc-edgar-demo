# Design

## Context

Campos da tela legada, na ordem em que devem ser renderizados. A coluna *Componente* usa os nomes
genéricos mapeados para shadcn/ui no design da fundação.

| Campo | Rótulo | Componente | Máscara | Comportamento | Obrigatório | Coluna da lista |
|---|---|---|---|---|---|---|
| descricaoassunto | Descriçãoassunto | input | — | — | não | sim |
| idassunto | Idassunto | input | — | — | sim | sim |

## Goals / Non-Goals

**Goals:**
- Reproduzir o cadastro do legado sem inventar campo, tela ou regra.
- Cada `RK-…` aplicada em um ponto único e comentado do código.

**Non-Goals:**
- Migrar dados do legado.
- Funcionalidades que o legado não tinha.

## Decisions

- **Onde cada regra vale** — `RK-24eb3c41433d`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-773da80922a4`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-254b55579db0`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-e6af236a9113`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-68b5240e465e`: a definir — ler a regra antes de escolher a camada
- **Validação dupla** — campos obrigatórios validados no formulário e na API; a API é a última palavra.

## Evidência do legado

Condições que o gerador não conseguiu expressar em linguagem de domínio. São evidência para quem implementa, não comportamento a reproduzir; o cenário usa o gatilho genérico.

- `RK-24eb3c41433d` — origem (origem: `UMenuPrincipal.pas:464`); condição legada: `FSenha.ConfirmaSenha('CADASTRO DE ASSUNTOS', 'ACE')`
- `RK-773da80922a4` — origem (origem: `UMenuPrincipal.pas:1753`); condição legada: `FSenha.ConfirmaSenha('RELATORIO ESTATISTICO DE ASSUNTOS', 'ACE')`
- `RK-254b55579db0` — origem (origem: `UCadAssunto.pas:139`); condição legada: `FSenha.ConfirmaSenha('CADASTRO DE ASSUNTOS', 'INC')`
- `RK-e6af236a9113` — origem (origem: `UCadAssunto.pas:180`); condição legada: `FSenha.ConfirmaSenha('CADASTRO DE ASSUNTOS', 'ALT')`
- `RK-68b5240e465e` — origem (origem: `UCadAssunto.pas:195`); condição legada: `FSenha.ConfirmaSenha('CADASTRO DE ASSUNTOS', 'EXC')`

## Risks / Trade-offs

- [Regra ambígua implementada errado] → cada NEEDS REVIEW leva `// TODO(review): RK-…`; QA confere pelo MCP.
- [Coluna inventada para campo a confirmar] → sem origem confirmada, o campo não vira coluna.
