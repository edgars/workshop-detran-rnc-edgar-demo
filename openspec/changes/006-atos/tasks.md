# Tasks

## 1. Modelo de dados

- [ ] 1.1 Migração criando `ato` com as colunas de `design.md` (tipos e nulidade); entidade/modelo no ORM.

## 2. API

- [ ] 2.1 `GET /api/atos` paginado com buscapor `descricaoato`, `idato`; teste de paginação.
- [ ] 2.2 `POST /api/atos` validando o corpo (obrigatórios: `idato`); teste rejeitando corpo inválido com `400`.
- [ ] 2.3 `GET /api/atos/:id`, `PUT /api/atos/:id`, `DELETE /api/atos/:id`; testes de cada verbo.

## 3. Telas

- [ ] 3.1 Página `/atos`: tabela com as colunas de lista (`descricaoato`, `idato`), busca e paginação, botão *Novo*.
- [ ] 3.2 Formulário `/atos/new` com os campos na ordem de `design.md`; obrigatórios com erro inline.
- [ ] 3.3 Formulário `/atos/[id]/edit` pré-preenchido, com salvar e excluir (confirmação).

## 4. Regras de negócio

- [ ] 4.1 Enforce `RK-5b3dd71f9676` — Condition: (TRIM(QBrEdMovAto.FIELDBYNAME('IDATO').ASSTRING) = 'OK') OR (TRIM(QBrEdMovAto.FIELDBYNAME('IDATO').ASSTRING) = 'FAX') OR…; comentário `// RK-5b3dd71f9676` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-5b3dd71f9676`)
- [ ] 4.2 Enforce `RK-f754f2e0880d` — Autorização exigida: operação 'ACE' no módulo 'CADASTRO DE ATOS'; comentário `// RK-f754f2e0880d` no ponto do código onde a regra vale.
- [ ] 4.3 Enforce `RK-762d008c06ca` — Autorização exigida: operação 'ACE' no módulo 'CONCLUSÃO / ATOS'; comentário `// RK-762d008c06ca` no ponto do código onde a regra vale.
- [ ] 4.4 Enforce `RK-f7fc59c19d67` — Autorização exigida: operação 'ACE' no módulo 'RELATORIO ESTATISTICO DE ATOS'; comentário `// RK-f7fc59c19d67` no ponto do código onde a regra vale.
- [ ] 4.5 Enforce `RK-6cc0d991b2fc` — Autorização exigida: operação 'ACE' no módulo 'GRAFICO DE ATOS'; comentário `// RK-6cc0d991b2fc` no ponto do código onde a regra vale.
- [ ] 4.6 Enforce `RK-84a2d35272ef`, `RK-b288bc5bff3a` — Condition: TipoOp = 'ATO'; comentário `// RK-84a2d35272ef` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-84a2d35272ef`)
- [ ] 4.7 Enforce `RK-28f787aba740` — Exit: EditAto; comentário `// RK-28f787aba740` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-28f787aba740`)
- [ ] 4.8 Enforce `RK-e4cf3a4ecb07` — Condition: sn('Ato já lançado para esta placa, deseja excluir ?'); comentário `// RK-e4cf3a4ecb07` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-e4cf3a4ecb07`)
- [ ] 4.9 Enforce `RK-2f8f67f9809b` — Change: EditAto; comentário `// RK-2f8f67f9809b` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-2f8f67f9809b`)
- [ ] 4.10 Enforce `RK-ca9e0a161ec7` — Change: QEdMovAtoIDATO; comentário `// RK-ca9e0a161ec7` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-ca9e0a161ec7`)
- [ ] 4.11 Enforce `RK-17ee52d90010` — Change: QEdAtoIDATO; comentário `// RK-17ee52d90010` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-17ee52d90010`)
- [ ] 4.12 Enforce `RK-5fd2ea900d26` — Autorização exigida: operação 'INC' no módulo 'CADASTRO DE ATOS'; comentário `// RK-5fd2ea900d26` no ponto do código onde a regra vale.
- [ ] 4.13 Enforce `RK-cb4032cb65d5` — Change: EditCodigo; comentário `// RK-cb4032cb65d5` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-cb4032cb65d5`)
- [ ] 4.14 Enforce `RK-2dc9784e2d94` — Autorização exigida: operação 'ALT' no módulo 'CADASTRO DE ATOS'; comentário `// RK-2dc9784e2d94` no ponto do código onde a regra vale.
- [ ] 4.15 Enforce `RK-804e96529d15` — Autorização exigida: operação 'EXC' no módulo 'CADASTRO DE ATOS'; comentário `// RK-804e96529d15` no ponto do código onde a regra vale.
- [ ] 4.16 Enforce `RK-76439e494f31` — Exit: EditCodigo; comentário `// RK-76439e494f31` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-76439e494f31`)

## 5. Verificação

- [ ] 5.1 Um teste por `#### Scenario:` de `specs/atos/spec.md`, todos verdes.
- [ ] 5.2 `openspec validate 006-atos --strict` passa; com o MCP da RNC conectado, `getRule` conferido para cada `RK-…` acima.
