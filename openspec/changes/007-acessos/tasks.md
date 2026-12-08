# Tasks

## 1. Modelo de dados

- [ ] 1.1 Migração criando `acesso` com as colunas de `design.md` (tipos e nulidade); entidade/modelo no ORM.

## 2. API

- [ ] 2.1 `GET /api/acessos` paginado com buscapor `idusr`; teste de paginação.
- [ ] 2.2 `POST /api/acessos` validando o corpo (obrigatórios: `idusr`, `idmodulo`); teste rejeitando corpo inválido com `400`.
- [ ] 2.3 `GET /api/acessos/:id`, `PUT /api/acessos/:id`, `DELETE /api/acessos/:id`; testes de cada verbo.

## 3. Telas

- [ ] 3.1 Página `/acessos`: tabela com as colunas de lista (`idusr`), busca e paginação, botão *Novo*.
- [ ] 3.2 Formulário `/acessos/new` com os campos na ordem de `design.md`; obrigatórios com erro inline.
- [ ] 3.3 Formulário `/acessos/[id]/edit` pré-preenchido, com salvar e excluir (confirmação).

## 4. Regras de negócio

- [ ] 4.1 Enforce `RK-7887c1e2c453` — Autorização exigida: operação 'ACE' no módulo 'CADASTRO DE ACESSOS'; comentário `// RK-7887c1e2c453` no ponto do código onde a regra vale.
- [ ] 4.2 Enforce `RK-aa19a2e6f0cd`, `RK-40b3d89147ea` — IDUSR must reference an existing USUARIO; comentário `// RK-aa19a2e6f0cd` no ponto do código onde a regra vale.
- [ ] 4.3 Enforce `RK-8be4ddb1cdff` — Condition: (operacao = 'ACE') and (Q.fieldbyname('ACESSO').asboolean); comentário `// RK-8be4ddb1cdff` no ponto do código onde a regra vale.
- [ ] 4.4 Enforce `RK-480276173e12` — Condition: (operacao = 'INC') and (Q.fieldbyname('INCLUSAO').asboolean); comentário `// RK-480276173e12` no ponto do código onde a regra vale.
- [ ] 4.5 Enforce `RK-9f5bf2c13071` — Condition: (operacao = 'ALT') and (Q.fieldbyname('ALTERACAO').asboolean); comentário `// RK-9f5bf2c13071` no ponto do código onde a regra vale.
- [ ] 4.6 Enforce `RK-10d36f1bf94b` — Condition: (operacao = 'EXC') and (Q.fieldbyname('EXCLUSAO').asboolean); comentário `// RK-10d36f1bf94b` no ponto do código onde a regra vale.
- [ ] 4.7 Enforce `RK-3d5e1a78a867` — Condition: (operacao = 'CON') and (Q.fieldbyname('CONSULTA').asboolean); comentário `// RK-3d5e1a78a867` no ponto do código onde a regra vale.
- [ ] 4.8 Enforce `RK-c225c8650a93` — Autorização exigida: operação 'INC' no módulo 'CADASTRO DE ACESSOS'; comentário `// RK-c225c8650a93` no ponto do código onde a regra vale.
- [ ] 4.9 Enforce `RK-74f61a980f25` — Autorização exigida: operação 'ALT' no módulo 'CADASTRO DE ACESSOS'; comentário `// RK-74f61a980f25` no ponto do código onde a regra vale.
- [ ] 4.10 Enforce `RK-0ee7a98bb88e` — Autorização exigida: operação 'EXC' no módulo 'CADASTRO DE ACESSOS'; comentário `// RK-0ee7a98bb88e` no ponto do código onde a regra vale.

## 5. Verificação

- [ ] 5.1 Um teste por `#### Scenario:` de `specs/acessos/spec.md`, todos verdes.
- [ ] 5.2 `openspec validate 007-acessos --strict` passa; com o MCP da RNC conectado, `getRule` conferido para cada `RK-…` acima.
