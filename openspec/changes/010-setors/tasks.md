# Tasks

## 1. Modelo de dados

- [ ] 1.1 Migração criando `setor` com as colunas de `design.md` (tipos e nulidade); entidade/modelo no ORM.

## 2. API

- [ ] 2.1 `GET /api/setors` paginado com buscapor `descricaosetor`, `idSetor`; teste de paginação.
- [ ] 2.2 `POST /api/setors` validando o corpo (obrigatórios: `idSetor`); teste rejeitando corpo inválido com `400`.
- [ ] 2.3 `GET /api/setors/:id`, `PUT /api/setors/:id`, `DELETE /api/setors/:id`; testes de cada verbo.

## 3. Telas

- [ ] 3.1 Página `/setors`: tabela com as colunas de lista (`descricaosetor`, `idSetor`), busca e paginação, botão *Novo*.
- [ ] 3.2 Formulário `/setors/new` com os campos na ordem de `design.md`; obrigatórios com erro inline.
- [ ] 3.3 Formulário `/setors/[id]/edit` pré-preenchido, com salvar e excluir (confirmação).

## 4. Regras de negócio

- [ ] 4.1 Enforce `RK-cff831454218` — Condition: Setor.itemindex = 1; comentário `// RK-cff831454218` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-cff831454218`)

## 5. Verificação

- [ ] 5.1 Um teste por `#### Scenario:` de `specs/setors/spec.md`, todos verdes.
- [ ] 5.2 `openspec validate 010-setors --strict` passa; com o MCP da RNC conectado, `getRule` conferido para cada `RK-…` acima.
