# Tasks

## 1. Modelo de dados

- [ ] 1.1 Migração criando `doctos` com as colunas de `design.md` (tipos e nulidade); entidade/modelo no ORM.
- [ ] 1.2 FK `idsetor` → `Setor`; teste de integridade.

## 2. API

- [ ] 2.1 `GET /api/doctos` paginado com buscapor `idsetor`; teste de paginação.
- [ ] 2.2 `POST /api/doctos` validando o corpo (obrigatórios: `numero`, `tipo`); teste rejeitando corpo inválido com `400`.
- [ ] 2.3 `GET /api/doctos/:id`, `PUT /api/doctos/:id`, `DELETE /api/doctos/:id`; testes de cada verbo.

## 3. Telas

- [ ] 3.1 Página `/doctos`: tabela com as colunas de lista (`idsetor`), busca e paginação, botão *Novo*.
- [ ] 3.2 Formulário `/doctos/new` com os campos na ordem de `design.md`; obrigatórios com erro inline.
- [ ] 3.3 Formulário `/doctos/[id]/edit` pré-preenchido, com salvar e excluir (confirmação).
- [ ] 3.4 Select de `idsetor` carregado de `/api/setors` exibindo `descricaosetor`.

## 4. Regras de negócio

- [ ] 4.1 Enforce `RK-e22a830fb4c8` — Condition: (DBRTipo.itemindex = 6); comentário `// RK-e22a830fb4c8` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-e22a830fb4c8`)
- [ ] 4.2 Enforce `RK-006625496a34` — Condition: DBRTipo.itemindex = 0; comentário `// RK-006625496a34` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-006625496a34`)
- [ ] 4.3 Enforce `RK-1eaa86f53992` — Condition: DBRTipo.itemindex = 1; comentário `// RK-1eaa86f53992` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-1eaa86f53992`)
- [ ] 4.4 Enforce `RK-44aac599abb1` — Condition: DBRTipo.itemindex = 2; comentário `// RK-44aac599abb1` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-44aac599abb1`)
- [ ] 4.5 Enforce `RK-d992b52935ec` — Condition: DBRTipo.itemindex = 3; comentário `// RK-d992b52935ec` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-d992b52935ec`)
- [ ] 4.6 Enforce `RK-1fbbe2158e49` — Condition: DBRTipo.itemindex = 4; comentário `// RK-1fbbe2158e49` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-1fbbe2158e49`)
- [ ] 4.7 Enforce `RK-05c755ccb0cd` — Condition: DBRTipo.itemindex = 5; comentário `// RK-05c755ccb0cd` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-05c755ccb0cd`)
- [ ] 4.8 Enforce `RK-8d0948fb4295`, `RK-8334ab30d312` — Condition: DBRTipo.itemindex = 6; comentário `// RK-8d0948fb4295` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-8d0948fb4295`)
- [ ] 4.9 Enforce `RK-2662c607389d` — Condition: (DBRTipo.itemindex = 6) or (dmd.QEdDoctos.fieldbyname('TIPO').AsString = 'DQ'); comentário `// RK-2662c607389d` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-2662c607389d`)
- [ ] 4.10 Enforce `RK-858ccf254a8a` — Condition: DBRTipo.itemindex = -1; comentário `// RK-858ccf254a8a` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-858ccf254a8a`)
- [ ] 4.11 Enforce `RK-d65ba17e9c11` — Condition: DBRTipo.itemindex < 7; comentário `// RK-d65ba17e9c11` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-d65ba17e9c11`)
- [ ] 4.12 Enforce `RK-6f41c9e9c2cf` — Condition: Dmd.QBrDoctos.fieldbyname('TIPO').ASSTRING = 'CI'; comentário `// RK-6f41c9e9c2cf` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-6f41c9e9c2cf`)
- [ ] 4.13 Enforce `RK-4d5eff4eb004` — Condition: Dmd.QBrDoctos.fieldbyname('TIPO').ASSTRING = 'OF'; comentário `// RK-4d5eff4eb004` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-4d5eff4eb004`)
- [ ] 4.14 Enforce `RK-78f94bddea8f`, `RK-314d69ad10d4` — IDUSR must reference an existing USUARIO; comentário `// RK-78f94bddea8f` no ponto do código onde a regra vale.
- [ ] 4.15 Enforce `RK-0e7b8fb747da`, `RK-d11abf3f0e43`, `RK-c0f00867bb9d` — IDSETOR must reference an existing SETOR; comentário `// RK-0e7b8fb747da` no ponto do código onde a regra vale.
- [ ] 4.16 Enforce `RK-fe8543cc211b`, `RK-f04bbd7340df`, `RK-265ad53b4740`, `RK-793a14d27fd5` — Condition: Tipo = 'NUMPROCESSO'; comentário `// RK-fe8543cc211b` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-fe8543cc211b`)
- [ ] 4.17 Enforce `RK-61cd8990af5a`, `RK-7327acc311d8`, `RK-69a598b5dce7`, `RK-6de65123739c` — Condition: Tipo = 'NUMSAIDA'; comentário `// RK-61cd8990af5a` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-61cd8990af5a`)
- [ ] 4.18 Enforce `RK-0c7e210aca59`, `RK-53a1f7b38a9a`, `RK-b6717e1a56ec`, `RK-b86fd1867270` — Condition: Tipo = 'NUMFAX'; comentário `// RK-0c7e210aca59` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-0c7e210aca59`)
- [ ] 4.19 Enforce `RK-296b2f6ac009`, `RK-3a4c826cc324`, `RK-c8601c12b7c8`, `RK-52023da92ee6` — Condition: Tipo = 'NUMOFICIO'; comentário `// RK-296b2f6ac009` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-296b2f6ac009`)
- [ ] 4.20 Enforce `RK-f46db7ca2d58`, `RK-df742a0abc8e`, `RK-9487a41ff1ae`, `RK-6553b9fc7f58` — Condition: Tipo = 'NUMCI'; comentário `// RK-f46db7ca2d58` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-f46db7ca2d58`)
- [ ] 4.21 Enforce `RK-a1ab54e4ba8d`, `RK-6df2c4e9449e`, `RK-a40e3cdfa91c`, `RK-2ce8ed9ba174` — Condition: Tipo = 'NUMOFLIBVEIC'; comentário `// RK-a1ab54e4ba8d` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-a1ab54e4ba8d`)
- [ ] 4.22 Enforce `RK-cf90dbade501`, `RK-719846c116d1`, `RK-84bc3c5e7ffc`, `RK-b10d6c86c6f4` — Condition: Tipo = 'NUMOFREMMOTOR'; comentário `// RK-cf90dbade501` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-cf90dbade501`)
- [ ] 4.23 Enforce `RK-3e2fec36a5cd`, `RK-b427f7c357f3`, `RK-70927e7e6620`, `RK-ce927eb8c816` — Condition: Tipo = 'NUMDESARQUIV'; comentário `// RK-3e2fec36a5cd` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-3e2fec36a5cd`)
- [ ] 4.24 Enforce `RK-a8d3be2676c6` — Condition: not Q1.fieldbyname('DATAENTREGA').isnull and not Q1.fieldbyname('DATARESPOSTA').isnull; comentário `// RK-a8d3be2676c6` no ponto do código onde a regra vale.

## 5. Verificação

- [ ] 5.1 Um teste por `#### Scenario:` de `specs/doctos/spec.md`, todos verdes.
- [ ] 5.2 `openspec validate 004-doctos --strict` passa; com o MCP da RNC conectado, `getRule` conferido para cada `RK-…` acima.
