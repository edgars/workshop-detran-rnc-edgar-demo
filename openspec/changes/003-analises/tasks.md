# Tasks

## 1. Modelo de dados

- [ ] 1.1 Migração criando `analise` com as colunas de `design.md` (tipos e nulidade); entidade/modelo no ORM.

## 2. API

- [ ] 2.1 `GET /api/analises` paginado com buscapor `descricaoanalise`, `resumo`, `idanalise`; teste de paginação.
- [ ] 2.2 `POST /api/analises` validando o corpo (obrigatórios: `idanalise`); teste rejeitando corpo inválido com `400`.
- [ ] 2.3 `GET /api/analises/:id`, `PUT /api/analises/:id`, `DELETE /api/analises/:id`; testes de cada verbo.

## 3. Telas

- [ ] 3.1 Página `/analises`: tabela com as colunas de lista (`descricaoanalise`, `resumo`, `idanalise`), busca e paginação, botão *Novo*.
- [ ] 3.2 Formulário `/analises/new` com os campos na ordem de `design.md`; obrigatórios com erro inline.
- [ ] 3.3 Formulário `/analises/[id]/edit` pré-preenchido, com salvar e excluir (confirmação).

## 4. Regras de negócio

- [ ] 4.1 Enforce `RK-7044d60e3fa7` — Autorização exigida: operação 'ACE' no módulo 'CADASTRO DE ANALISE'; comentário `// RK-7044d60e3fa7` no ponto do código onde a regra vale.
- [ ] 4.2 Enforce `RK-b9afbed7dbf8` — Autorização exigida: operação 'INC' no módulo 'CADASTRO DE ANALISE'; comentário `// RK-b9afbed7dbf8` no ponto do código onde a regra vale.
- [ ] 4.3 Enforce `RK-184ac11f83cf` — Change: EditCodigo; comentário `// RK-184ac11f83cf` no ponto do código onde a regra vale.
- [ ] 4.4 Enforce `RK-5d523f856b15` — Autorização exigida: operação 'ALT' no módulo 'CADASTRO DE ANALISE'; comentário `// RK-5d523f856b15` no ponto do código onde a regra vale.
- [ ] 4.5 Enforce `RK-1bfe3e8dcf03` — Autorização exigida: operação 'EXC' no módulo 'CADASTRO DE ANALISE'; comentário `// RK-1bfe3e8dcf03` no ponto do código onde a regra vale.
- [ ] 4.6 Enforce `RK-8146e2216f3d` — IDUSR must reference an existing USUARIO; comentário `// RK-8146e2216f3d` no ponto do código onde a regra vale.
- [ ] 4.7 Enforce `RK-177445982591` — Condition: TipoOp = 'ANALISE'; comentário `// RK-177445982591` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-177445982591`)
- [ ] 4.8 Enforce `RK-04515040279a` — Condition: TipoOp <> 'ANALISE'; comentário `// RK-04515040279a` no ponto do código onde a regra vale.
- [ ] 4.9 Enforce `RK-43f5b8aa0736` — Condition: (TipoOp = 'ANALISE') or (TipoOp = 'SAIDA'); comentário `// RK-43f5b8aa0736` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-43f5b8aa0736`)

## 5. Verificação

- [ ] 5.1 Um teste por `#### Scenario:` de `specs/analises/spec.md`, todos verdes.
- [ ] 5.2 `openspec validate 003-analises --strict` passa; com o MCP da RNC conectado, `getRule` conferido para cada `RK-…` acima.
