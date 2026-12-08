# Tasks

## 1. Modelo de dados

- [ ] 1.1 Migração criando `portador` com as colunas de `design.md` (tipos e nulidade); entidade/modelo no ORM.

## 2. API

- [ ] 2.1 `GET /api/portadors` paginado com buscapor `portdst1`, `portdst2`, `portdst3`, `portdst4`, `portdst5`; teste de paginação.
- [ ] 2.2 `POST /api/portadors` validando o corpo (obrigatórios: `idportador`); teste rejeitando corpo inválido com `400`.
- [ ] 2.3 `GET /api/portadors/:id`, `PUT /api/portadors/:id`, `DELETE /api/portadors/:id`; testes de cada verbo.

## 3. Telas

- [ ] 3.1 Página `/portadors`: tabela com as colunas de lista (`portdst1`, `portdst2`, `portdst3`, `portdst4`, `portdst5`), busca e paginação, botão *Novo*.
- [ ] 3.2 Formulário `/portadors/new` com os campos na ordem de `design.md`; obrigatórios com erro inline.
- [ ] 3.3 Formulário `/portadors/[id]/edit` pré-preenchido, com salvar e excluir (confirmação).

## 4. Regras de negócio

- [ ] 4.1 Enforce `RK-8190f1c56fc6`, `RK-62e8dd4a794f` — Autorização exigida: operação 'ACE' no módulo 'MUDANÇA DE PORTADOR'; comentário `// RK-8190f1c56fc6` no ponto do código onde a regra vale.
- [ ] 4.2 Enforce `RK-ae03a4d0b615`, `RK-e34727da79ce` — Condition: Q.fieldbyname('SITUACAO').Asstring = 'C'; comentário `// RK-ae03a4d0b615` no ponto do código onde a regra vale.
- [ ] 4.3 Enforce `RK-8f7ae55a0dae` — Change: QEdPortadorPORTDST1; comentário `// RK-8f7ae55a0dae` no ponto do código onde a regra vale.
- [ ] 4.4 Enforce `RK-2acbe1e75eb6` — Exit: DBRadioGroup1; comentário `// RK-2acbe1e75eb6` no ponto do código onde a regra vale.
- [ ] 4.5 Enforce `RK-dd43db9f8ced` — Condition: DbRadioGroup1.itemindex > -1; comentário `// RK-dd43db9f8ced` no ponto do código onde a regra vale.
- [ ] 4.6 Enforce `RK-34e091257066` — Condition: DbRadioGroup1.itemindex = 0; comentário `// RK-34e091257066` no ponto do código onde a regra vale.

## 5. Verificação

- [ ] 5.1 Um teste por `#### Scenario:` de `specs/portadors/spec.md`, todos verdes.
- [ ] 5.2 `openspec validate 009-portadors --strict` passa; com o MCP da RNC conectado, `getRule` conferido para cada `RK-…` acima.
