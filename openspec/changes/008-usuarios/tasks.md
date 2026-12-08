# Tasks

## 1. Modelo de dados

- [ ] 1.1 Migração criando `usuario` com as colunas de `design.md` (tipos e nulidade); entidade/modelo no ORM.
- [ ] 1.2 FK `idportador` → `Portador`; teste de integridade.
- [ ] 1.3 FK `portaux1` → `Portador`; teste de integridade.
- [ ] 1.4 FK `portaux2` → `Portador`; teste de integridade.

## 2. API

- [ ] 2.1 `GET /api/usuarios` paginado com buscapor `idportador`, `portaux1`, `portaux2`; teste de paginação.
- [ ] 2.2 `POST /api/usuarios` validando o corpo (obrigatórios: `idusr`); teste rejeitando corpo inválido com `400`.
- [ ] 2.3 `GET /api/usuarios/:id`, `PUT /api/usuarios/:id`, `DELETE /api/usuarios/:id`; testes de cada verbo.

## 3. Telas

- [ ] 3.1 Página `/usuarios`: tabela com as colunas de lista (`idportador`, `portaux1`, `portaux2`), busca e paginação, botão *Novo*.
- [ ] 3.2 Formulário `/usuarios/new` com os campos na ordem de `design.md`; obrigatórios com erro inline.
- [ ] 3.3 Formulário `/usuarios/[id]/edit` pré-preenchido, com salvar e excluir (confirmação).
- [ ] 3.4 Select de `idportador` carregado de `/api/portadors` exibindo `descricaoportador`.
- [ ] 3.5 Select de `portaux1` carregado de `/api/portador` exibindo `id`.
- [ ] 3.6 Select de `portaux2` carregado de `/api/portador` exibindo `id`.

## 4. Regras de negócio

- [ ] 4.1 Enforce `RK-8146709f1e85` — Change: QEdUsrSENHA; comentário `// RK-8146709f1e85` no ponto do código onde a regra vale.
- [ ] 4.2 Enforce `RK-7b37ecbc34d6`, `RK-08232e0b1a8a`, `RK-f7a741a9a4a8` — IDPORTADOR must reference an existing PORTADOR; comentário `// RK-7b37ecbc34d6` no ponto do código onde a regra vale.

## 5. Verificação

- [ ] 5.1 Um teste por `#### Scenario:` de `specs/usuarios/spec.md`, todos verdes.
- [ ] 5.2 `openspec validate 008-usuarios --strict` passa; com o MCP da RNC conectado, `getRule` conferido para cada `RK-…` acima.
