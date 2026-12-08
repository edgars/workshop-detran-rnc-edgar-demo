# Design

## Context

Campos da tela legada, na ordem em que devem ser renderizados. A coluna *Componente* usa os nomes
genéricos mapeados para shadcn/ui no design da fundação.

| Campo | Rótulo | Componente | Máscara | Comportamento | Obrigatório | Coluna da lista |
|---|---|---|---|---|---|---|
| numero | Número | input | — | — | sim | não |
| assunto | Assunto | input | — | — | não | não |
| idsetor | ID Setor | lookup | — | — | não | sim |
| dataem | Dataem | date | — | — | não | não |
| tipo | Tipo | select | — | — | sim | não |
| tipoassunto | Tipoassunto | select | — | — | não | não |
| obsdoc | Obsdoc | textarea | — | — | não | não |

## Goals / Non-Goals

**Goals:**
- Reproduzir o cadastro do legado sem inventar campo, tela ou regra.
- Cada `RK-…` aplicada em um ponto único e comentado do código.

**Non-Goals:**
- Migrar dados do legado.
- Funcionalidades que o legado não tinha.

## Decisions

- **Onde cada regra vale** — `RK-e22a830fb4c8`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-006625496a34`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-1eaa86f53992`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-44aac599abb1`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-d992b52935ec`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-1fbbe2158e49`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-05c755ccb0cd`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-8d0948fb4295`, `RK-8334ab30d312`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-2662c607389d`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-858ccf254a8a`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-d65ba17e9c11`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-6f41c9e9c2cf`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-4d5eff4eb004`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-78f94bddea8f`, `RK-314d69ad10d4`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-0e7b8fb747da`, `RK-d11abf3f0e43`, `RK-c0f00867bb9d`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-fe8543cc211b`, `RK-f04bbd7340df`, `RK-265ad53b4740`, `RK-793a14d27fd5`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-61cd8990af5a`, `RK-7327acc311d8`, `RK-69a598b5dce7`, `RK-6de65123739c`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-0c7e210aca59`, `RK-53a1f7b38a9a`, `RK-b6717e1a56ec`, `RK-b86fd1867270`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-296b2f6ac009`, `RK-3a4c826cc324`, `RK-c8601c12b7c8`, `RK-52023da92ee6`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-f46db7ca2d58`, `RK-df742a0abc8e`, `RK-9487a41ff1ae`, `RK-6553b9fc7f58`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-a1ab54e4ba8d`, `RK-6df2c4e9449e`, `RK-a40e3cdfa91c`, `RK-2ce8ed9ba174`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-cf90dbade501`, `RK-719846c116d1`, `RK-84bc3c5e7ffc`, `RK-b10d6c86c6f4`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-3e2fec36a5cd`, `RK-b427f7c357f3`, `RK-70927e7e6620`, `RK-ce927eb8c816`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-a8d3be2676c6`: a definir — ler a regra antes de escolher a camada
- **`idsetor` é um lookup de Setor** — select carregado de `/api/setors`; grava o id do registro escolhido.
- **Validação dupla** — campos obrigatórios validados no formulário e na API; a API é a última palavra.

## Evidência do legado

Condições que o gerador não conseguiu expressar em linguagem de domínio. São evidência para quem implementa, não comportamento a reproduzir; o cenário usa o gatilho genérico.

- `RK-2662c607389d` — origem (origem: `UCadDocumentos.pas:255`); condição legada: `(DBRTipo.itemindex = 6) or (dmd.QEdDoctos.fieldbyname('TIPO').AsString = 'DQ')`
- `RK-6f41c9e9c2cf` — origem (origem: `UCadDocumentos.pas:554`); condição legada: `Dmd.QBrDoctos.fieldbyname('TIPO').ASSTRING = 'CI'`
- `RK-4d5eff4eb004` — origem (origem: `UCadDocumentos.pas:557`); condição legada: `Dmd.QBrDoctos.fieldbyname('TIPO').ASSTRING = 'OF'`
- `RK-a8d3be2676c6` — origem (origem: `URelDoctos.pas:227`); condição legada: `not Q1.fieldbyname('DATAENTREGA').isnull and not Q1.fieldbyname('DATARESPOSTA').isnull`

## Risks / Trade-offs

- [Regra ambígua implementada errado] → cada NEEDS REVIEW leva `// TODO(review): RK-…`; QA confere pelo MCP.
- [Coluna inventada para campo a confirmar] → sem origem confirmada, o campo não vira coluna.

## Open Questions

- **NEEDS REVIEW** `RK-e22a830fb4c8` — Condition: (DBRTipo.itemindex = 6)
- **NEEDS REVIEW** `RK-006625496a34` — Condition: DBRTipo.itemindex = 0
- **NEEDS REVIEW** `RK-1eaa86f53992` — Condition: DBRTipo.itemindex = 1
- **NEEDS REVIEW** `RK-44aac599abb1` — Condition: DBRTipo.itemindex = 2
- **NEEDS REVIEW** `RK-d992b52935ec` — Condition: DBRTipo.itemindex = 3
- **NEEDS REVIEW** `RK-1fbbe2158e49` — Condition: DBRTipo.itemindex = 4
- **NEEDS REVIEW** `RK-05c755ccb0cd` — Condition: DBRTipo.itemindex = 5
- **NEEDS REVIEW** `RK-8d0948fb4295`, `RK-8334ab30d312` — Condition: DBRTipo.itemindex = 6
- **NEEDS REVIEW** `RK-2662c607389d` — Condition: (DBRTipo.itemindex = 6) or (dmd.QEdDoctos.fieldbyname('TIPO').AsString = 'DQ')
- **NEEDS REVIEW** `RK-858ccf254a8a` — Condition: DBRTipo.itemindex = -1
- **NEEDS REVIEW** `RK-d65ba17e9c11` — Condition: DBRTipo.itemindex < 7
- **NEEDS REVIEW** `RK-6f41c9e9c2cf` — Condition: Dmd.QBrDoctos.fieldbyname('TIPO').ASSTRING = 'CI'
- **NEEDS REVIEW** `RK-4d5eff4eb004` — Condition: Dmd.QBrDoctos.fieldbyname('TIPO').ASSTRING = 'OF'
- **NEEDS REVIEW** `RK-fe8543cc211b`, `RK-f04bbd7340df`, `RK-265ad53b4740`, `RK-793a14d27fd5` — Condition: Tipo = 'NUMPROCESSO'
- **NEEDS REVIEW** `RK-61cd8990af5a`, `RK-7327acc311d8`, `RK-69a598b5dce7`, `RK-6de65123739c` — Condition: Tipo = 'NUMSAIDA'
- **NEEDS REVIEW** `RK-0c7e210aca59`, `RK-53a1f7b38a9a`, `RK-b6717e1a56ec`, `RK-b86fd1867270` — Condition: Tipo = 'NUMFAX'
- **NEEDS REVIEW** `RK-296b2f6ac009`, `RK-3a4c826cc324`, `RK-c8601c12b7c8`, `RK-52023da92ee6` — Condition: Tipo = 'NUMOFICIO'
- **NEEDS REVIEW** `RK-f46db7ca2d58`, `RK-df742a0abc8e`, `RK-9487a41ff1ae`, `RK-6553b9fc7f58` — Condition: Tipo = 'NUMCI'
- **NEEDS REVIEW** `RK-a1ab54e4ba8d`, `RK-6df2c4e9449e`, `RK-a40e3cdfa91c`, `RK-2ce8ed9ba174` — Condition: Tipo = 'NUMOFLIBVEIC'
- **NEEDS REVIEW** `RK-cf90dbade501`, `RK-719846c116d1`, `RK-84bc3c5e7ffc`, `RK-b10d6c86c6f4` — Condition: Tipo = 'NUMOFREMMOTOR'
- **NEEDS REVIEW** `RK-3e2fec36a5cd`, `RK-b427f7c357f3`, `RK-70927e7e6620`, `RK-ce927eb8c816` — Condition: Tipo = 'NUMDESARQUIV'
