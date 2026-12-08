# Tasks

## 1. Modelo de dados

- [ ] 1.1 Migração criando `faixa` com as colunas de `design.md` (tipos e nulidade); entidade/modelo no ORM.

## 2. API

- [ ] 2.1 `GET /api/faixas` paginado com buscapor `numeroinicial`, `numerofinal`, `dataliberacao`; teste de paginação.
- [ ] 2.2 `POST /api/faixas` validando o corpo (obrigatórios: `dataliberacao`); teste rejeitando corpo inválido com `400`.
- [ ] 2.3 `GET /api/faixas/:id`, `PUT /api/faixas/:id`, `DELETE /api/faixas/:id`; testes de cada verbo.

## 3. Telas

- [ ] 3.1 Página `/faixas`: tabela com as colunas de lista (`numeroinicial`, `numerofinal`, `dataliberacao`), busca e paginação, botão *Novo*.
- [ ] 3.2 Formulário `/faixas/new` com os campos na ordem de `design.md`; obrigatórios com erro inline.
- [ ] 3.3 Formulário `/faixas/[id]/edit` pré-preenchido, com salvar e excluir (confirmação).

## 4. Regras de negócio

- [ ] 4.1 Enforce `RK-342c79492b35` — Autorização exigida: operação 'ACE' no módulo 'CADASTRA FAIXAS DE LAUDOS'; comentário `// RK-342c79492b35` no ponto do código onde a regra vale.
- [ ] 4.2 Enforce `RK-daba553c7a3e` — Autorização exigida: operação 'ACE' no módulo 'CHECKUP DE FAIXAS DE LAUDOS'; comentário `// RK-daba553c7a3e` no ponto do código onde a regra vale.
- [ ] 4.3 Enforce `RK-59c58c5f9851` — Exit: DataLiberacao; comentário `// RK-59c58c5f9851` no ponto do código onde a regra vale.
- [ ] 4.4 Enforce `RK-d39ba7a6ac91` — Change: NumeroFinal; comentário `// RK-d39ba7a6ac91` no ponto do código onde a regra vale.

## 5. Verificação

- [ ] 5.1 Um teste por `#### Scenario:` de `specs/faixas/spec.md`, todos verdes.
- [ ] 5.2 `openspec validate 011-faixas --strict` passa; com o MCP da RNC conectado, `getRule` conferido para cada `RK-…` acima.
