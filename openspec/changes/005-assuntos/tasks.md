# Tasks

## 1. Modelo de dados

- [ ] 1.1 Migração criando `assunto` com as colunas de `design.md` (tipos e nulidade); entidade/modelo no ORM.

## 2. API

- [ ] 2.1 `GET /api/assuntos` paginado com buscapor `descricaoassunto`, `idassunto`; teste de paginação.
- [ ] 2.2 `POST /api/assuntos` validando o corpo (obrigatórios: `idassunto`); teste rejeitando corpo inválido com `400`.
- [ ] 2.3 `GET /api/assuntos/:id`, `PUT /api/assuntos/:id`, `DELETE /api/assuntos/:id`; testes de cada verbo.

## 3. Telas

- [ ] 3.1 Página `/assuntos`: tabela com as colunas de lista (`descricaoassunto`, `idassunto`), busca e paginação, botão *Novo*.
- [ ] 3.2 Formulário `/assuntos/new` com os campos na ordem de `design.md`; obrigatórios com erro inline.
- [ ] 3.3 Formulário `/assuntos/[id]/edit` pré-preenchido, com salvar e excluir (confirmação).

## 4. Regras de negócio

- [ ] 4.1 Enforce `RK-24eb3c41433d` — Autorização exigida: operação 'ACE' no módulo 'CADASTRO DE ASSUNTOS'; comentário `// RK-24eb3c41433d` no ponto do código onde a regra vale.
- [ ] 4.2 Enforce `RK-773da80922a4` — Autorização exigida: operação 'ACE' no módulo 'RELATORIO ESTATISTICO DE ASSUNTOS'; comentário `// RK-773da80922a4` no ponto do código onde a regra vale.
- [ ] 4.3 Enforce `RK-254b55579db0` — Autorização exigida: operação 'INC' no módulo 'CADASTRO DE ASSUNTOS'; comentário `// RK-254b55579db0` no ponto do código onde a regra vale.
- [ ] 4.4 Enforce `RK-e6af236a9113` — Autorização exigida: operação 'ALT' no módulo 'CADASTRO DE ASSUNTOS'; comentário `// RK-e6af236a9113` no ponto do código onde a regra vale.
- [ ] 4.5 Enforce `RK-68b5240e465e` — Autorização exigida: operação 'EXC' no módulo 'CADASTRO DE ASSUNTOS'; comentário `// RK-68b5240e465e` no ponto do código onde a regra vale.

## 5. Verificação

- [ ] 5.1 Um teste por `#### Scenario:` de `specs/assuntos/spec.md`, todos verdes.
- [ ] 5.2 `openspec validate 005-assuntos --strict` passa; com o MCP da RNC conectado, `getRule` conferido para cada `RK-…` acima.
