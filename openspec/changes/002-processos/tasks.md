# Tasks

## 1. Modelo de dados

- [ ] 1.1 Migração criando `processo` com as colunas de `design.md` (tipos e nulidade); entidade/modelo no ORM.
- [ ] 1.2 FK `idassunto` → `Assunto`; teste de integridade.
- [ ] 1.3 FK `setororigem` → `Setor`; teste de integridade.
- [ ] 1.4 FK `analista` → `Portador`; teste de integridade.
- [ ] 1.5 FK `portadoratual` → `Portador`; teste de integridade.
- [ ] 1.6 FK `setordestino` → `Setor`; teste de integridade.

## 2. API

- [ ] 2.1 `GET /api/processos` paginado com buscapor `setororigem`, `idassunto`, `setordestino`; teste de paginação.
- [ ] 2.2 `POST /api/processos` validando o corpo (obrigatórios: `idprocesso`); teste rejeitando corpo inválido com `400`.
- [ ] 2.3 `GET /api/processos/:id`, `PUT /api/processos/:id`, `DELETE /api/processos/:id`; testes de cada verbo.

## 3. Telas

- [ ] 3.1 Página `/processos`: tabela com as colunas de lista (`setororigem`, `idassunto`, `setordestino`), busca e paginação, botão *Novo*.
- [ ] 3.2 Formulário `/processos/new` com os campos na ordem de `design.md`; obrigatórios com erro inline.
- [ ] 3.3 Formulário `/processos/[id]/edit` pré-preenchido, com salvar e excluir (confirmação).
- [ ] 3.4 Select de `idassunto` carregado de `/api/assuntos` exibindo `descricaoassunto`.
- [ ] 3.5 Select de `setororigem` carregado de `/api/setor` exibindo `id`.
- [ ] 3.6 Select de `analista` carregado de `/api/portadors` exibindo `descricaoportador`.
- [ ] 3.7 Select de `portadoratual` carregado de `/api/portadors` exibindo `descricaoportador`.
- [ ] 3.8 Select de `setordestino` carregado de `/api/setor` exibindo `id`.
- [ ] 3.9 Máscaras em `/processos`: `telrequerente` `(##) ####-####`, `numdocto` `(##) ####-####`; testar um valor fora de cada máscara.

## 4. Regras de negócio

- [ ] 4.1 Enforce `RK-1718e1c13312`, `RK-d9b5fccba10f`, `RK-abd789c055df`, `RK-e5af6712ad0e`, `RK-1b358abd7a85`, `RK-483966a90b5c`, `RK-db4547b7c36d`, `RK-eb81a598f311`, `RK-c49caa3348b6`, `RK-234c54e9396b`, `RK-6fa7504acb1a`, `RK-5120dd85ee56`, `RK-cf0737cd56d6`, `RK-597be89fd4eb`, `RK-97042e4ce313`, `RK-11f61efbecbe`, `RK-e989b8fd7e0f`, `RK-322dc33e1724`, `RK-f53280368985`, `RK-fd2fe9100eae`, `RK-0277d8ec3e05`, `RK-f453b6dedea3`, `RK-ba6b11e5f6a0`, `RK-6fe35b87f516`, `RK-ed3695038ebe`, `RK-dc027add86c9`, `RK-6a0cd4ffaf45`, `RK-8c0dfc3f32d7`, `RK-004b0326b108`, `RK-042899b965a3` — IDASSUNTO must reference an existing ASSUNTO; comentário `// RK-1718e1c13312` no ponto do código onde a regra vale.
- [ ] 4.2 Enforce `RK-01c8eaeb62b4` — Condition: (dmd.iddosetor <> '02') and (QMuda.fieldbyname('TIPOPROCESSO').ASString = 'E') and ((QMuda.fieldbyname('DATACONCLUSAO').isnull)) and ((tipoport =…; comentário `// RK-01c8eaeb62b4` no ponto do código onde a regra vale.
- [ ] 4.3 Enforce `RK-6323caba4ee5` — Condition: (dmd.iddosetor <> '02') and (QMuda.fieldbyname('TIPOPROCESSO').ASString = 'A') and ((QMuda.fieldbyname('DATAANALISE').isnull)) and ((tipoport =…; comentário `// RK-6323caba4ee5` no ponto do código onde a regra vale.
- [ ] 4.4 Enforce `RK-4391dfa8f2cf` — Autorização exigida: operação 'ACE' no módulo 'SAÍDA DE PROCESSOS DE EMPLACAMENTO'; comentário `// RK-4391dfa8f2cf` no ponto do código onde a regra vale.
- [ ] 4.5 Enforce `RK-f5f46ce9a26f`, `RK-20ba2988a4f2`, `RK-68c2cdd769c4` — Condition: sn(setoraux + ' É o setor de origem dos processos ?'); comentário `// RK-f5f46ce9a26f` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-f5f46ce9a26f`)
- [ ] 4.6 Enforce `RK-6615f3905bfc`, `RK-46d25d33ea59` — Autorização exigida: operação 'ACE' no módulo 'SAÍDA DE PROCESSOS ADMINISTRATIVOS'; comentário `// RK-6615f3905bfc` no ponto do código onde a regra vale.
- [ ] 4.7 Enforce `RK-6aa5bb106501` — Autorização exigida: operação 'ACE' no módulo 'MANUTENÇÃO DE PROCESSOS'; comentário `// RK-6aa5bb106501` no ponto do código onde a regra vale.
- [ ] 4.8 Enforce `RK-924b057b8bfa` — Autorização exigida: operação 'ACE' no módulo 'ENTRADA DE PROCESSOS'; comentário `// RK-924b057b8bfa` no ponto do código onde a regra vale.
- [ ] 4.9 Enforce `RK-41abab61c3e9` — Condition: fieldbyname('PORTADORATUAL').AsString = 'DST'; comentário `// RK-41abab61c3e9` no ponto do código onde a regra vale.
- [ ] 4.10 Enforce `RK-69235e7353bc` — Autorização exigida: operação 'ACE' no módulo 'RELATORIO DE PROCESSOS POR ATO'; comentário `// RK-69235e7353bc` no ponto do código onde a regra vale.
- [ ] 4.11 Enforce `RK-d9657f94b2f0` — Autorização exigida: operação 'ACE' no módulo 'RELATORIO DE TEMPO MEDIO DE PROCESSO'; comentário `// RK-d9657f94b2f0` no ponto do código onde a regra vale.
- [ ] 4.12 Enforce `RK-580ed7e78816` — Condition: sn('Deseja imprimir todos os tipos de processos ?'); comentário `// RK-580ed7e78816` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-580ed7e78816`)
- [ ] 4.13 Enforce `RK-dd66af13bea7` — Autorização exigida: operação 'ACE' no módulo 'RELATORIO DE PROCESSOS SEM TRANSFERENCIA'; comentário `// RK-dd66af13bea7` no ponto do código onde a regra vale.
- [ ] 4.14 Enforce `RK-a923d765ce0a` — Autorização exigida: operação 'ACE' no módulo 'RELATORIO DE PROCESSOS POR GUIA'; comentário `// RK-a923d765ce0a` no ponto do código onde a regra vale.
- [ ] 4.15 Enforce `RK-0d238d92dadf`, `RK-1d3d8e1c9bfa` — Autorização exigida: operação 'ACE' no módulo 'RELATORIO DE ESTATISTICA DE ENTRADA DE PROCESSOS'; comentário `// RK-0d238d92dadf` no ponto do código onde a regra vale.
- [ ] 4.16 Enforce `RK-75492cfa899c` — Condition: InputQuery('Confirmar Recebimento de Processos', 'Informar o Portador:', portadorrec); comentário `// RK-75492cfa899c` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-75492cfa899c`)
- [ ] 4.17 Enforce `RK-5311b1499c67` — Condition: InputQuery('Cancelar envio de Processos', 'Informar o Portador:', portadorrec); comentário `// RK-5311b1499c67` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-5311b1499c67`)
- [ ] 4.18 Enforce `RK-06877e43b716` — Condition: ((idportador <> 'EXPD') and (datatrans > QMuda.fieldbyname('DATA').AsDateTime + 3)) or ((idportador = 'EXPD') and (datatrans >…; comentário `// RK-06877e43b716` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-06877e43b716`)
- [ ] 4.19 Enforce `RK-116fcbf36873`, `RK-db6a51a97c2f`, `RK-c7a07338025a` — Condition: procant = Qry.fieldbyname('IDPROCESSO').AsString; comentário `// RK-116fcbf36873` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-116fcbf36873`)
- [ ] 4.20 Enforce `RK-b095a200133b` — Condition: (fieldbyname('PORTADORATUAL').AsString <> EXPED) and (fieldbyname('PORTADORATUAL').AsString <> 'EXPDS') and (fieldbyname('IDASSUNTO').AsString <>…; comentário `// RK-b095a200133b` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-b095a200133b`)
- [ ] 4.21 Enforce `RK-ed8f354c8d25` — Condition: (fieldbyname('PORTADORATUAL').AsString <> EXPED) and (dmd.IDDOSETOR <> '00') and (fieldbyname('IDASSUNTO').AsString <> 'AP'); comentário `// RK-ed8f354c8d25` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-ed8f354c8d25`)
- [ ] 4.22 Enforce `RK-7c88e36dc886` — Condition: (fieldbyname('TIPOPROCESSO').AsString = 'A') and (fieldbyname('DATAANALISE').ISNULL) and (dmd.codigousuario <> 1); comentário `// RK-7c88e36dc886` no ponto do código onde a regra vale.
- [ ] 4.23 Enforce `RK-16cf0a93c838` — Condition: fieldbyname('SETORDESTINO').isnull; comentário `// RK-16cf0a93c838` no ponto do código onde a regra vale.
- [ ] 4.24 Enforce `RK-2d14e95bc7db` — Condition: Sn('Deseja Abandonar este Processo ?'); comentário `// RK-2d14e95bc7db` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-2d14e95bc7db`)
- [ ] 4.25 Enforce `RK-69c4fe232d6b` — Change: EditAnalise; comentário `// RK-69c4fe232d6b` no ponto do código onde a regra vale.
- [ ] 4.26 Enforce `RK-93ec850bf3cc` — Change: EditObsConclusao; comentário `// RK-93ec850bf3cc` no ponto do código onde a regra vale.
- [ ] 4.27 Enforce `RK-06f253ae5de0` — Exit: EditSetorDestino; comentário `// RK-06f253ae5de0` no ponto do código onde a regra vale.
- [ ] 4.28 Enforce `RK-2e95fe4ed4ea` — Change: EditGuiaSaida; comentário `// RK-2e95fe4ed4ea` no ponto do código onde a regra vale.
- [ ] 4.29 Enforce `RK-3e2aefc921b6` — Condition: sn('Processo não existe ou já saiu do setor há mais de um ano, deseja pesquisar no histórico !!!'); comentário `// RK-3e2aefc921b6` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-3e2aefc921b6`)
- [ ] 4.30 Enforce `RK-673d99e8fd55` — Condition: (dmd.QEdProcesso.fieldbyname('TIPOPROCESSO').Asstring = 'D') and (param = true); comentário `// RK-673d99e8fd55` no ponto do código onde a regra vale.
- [ ] 4.31 Enforce `RK-26a6999eeb20` — Autorização exigida: operação 'ALT' no módulo 'MANUTENÇÃO DE PROCESSOS'; comentário `// RK-26a6999eeb20` no ponto do código onde a regra vale.
- [ ] 4.32 Enforce `RK-3ec1601b3313`, `RK-845d98ec12cd` — Autorização exigida: operação 'EXC' no módulo 'MANUTENÇÃO DE PROCESSOS'; comentário `// RK-3ec1601b3313` no ponto do código onde a regra vale.
- [ ] 4.33 Enforce `RK-38aca1bb6b19` — Condition: InputQuery('Pesquisa por Numero de Processo', 'Numero :', Str); comentário `// RK-38aca1bb6b19` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-38aca1bb6b19`)
- [ ] 4.34 Enforce `RK-b83d39c44f1c` — Exit: EditNumeroProcesso; comentário `// RK-b83d39c44f1c` no ponto do código onde a regra vale.
- [ ] 4.35 Enforce `RK-e40507bec882` — Aplica-se quando o registro está em [dsedit, dsinsert]; comentário `// RK-e40507bec882` no ponto do código onde a regra vale.
- [ ] 4.36 Enforce `RK-36da0ddd44bf` — Condition: sn('Este número de processo já existe deseja puxar os dados ?'); comentário `// RK-36da0ddd44bf` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-36da0ddd44bf`)
- [ ] 4.37 Enforce `RK-5f3eb45edf94` — Exit: TipoProcesso; comentário `// RK-5f3eb45edf94` no ponto do código onde a regra vale.
- [ ] 4.38 Enforce `RK-eca1ec6505fe` — Exit: EditRequerente; comentário `// RK-eca1ec6505fe` no ponto do código onde a regra vale.
- [ ] 4.39 Enforce `RK-1639cea3c0b2` — Condition: InputQuery('Pesquisa por Tipo de Processo', 'Tipo :', Str); comentário `// RK-1639cea3c0b2` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-1639cea3c0b2`)
- [ ] 4.40 Enforce `RK-ced57bb0693a` — Verifica preenchimento de EditObsProc; comentário `// RK-ced57bb0693a` no ponto do código onde a regra vale.
- [ ] 4.41 Enforce `RK-cd942b6f3b8b` — Condition: (TipoProcesso.ItemIndex < 0); comentário `// RK-cd942b6f3b8b` no ponto do código onde a regra vale.
- [ ] 4.42 Enforce `RK-dd7cb8f50e43` — Condition: (dmd.iddosetor <> '02') and (dmd.QEdProcesso.fieldbyname('DATACONCLUSAO').isnull) and (dmd.QEdProcesso.fieldbyname('TIPOPROCESSO').ASString = 'E')…; comentário `// RK-dd7cb8f50e43` no ponto do código onde a regra vale.
- [ ] 4.43 Enforce `RK-3d9da636a088` — Condition: (dmd.iddosetor <> '02') and (dmd.QEdProcesso.fieldbyname('DATAANALISE').isnull) and (dmd.QEdProcesso.fieldbyname('TIPOPROCESSO').ASString = 'A') and…; comentário `// RK-3d9da636a088` no ponto do código onde a regra vale.
- [ ] 4.44 Enforce `RK-c9037bd32dc7` — Condition: (dmd.QEdProcesso.fieldbyname('PORTADORATUAL').asstring = editportador); comentário `// RK-c9037bd32dc7` no ponto do código onde a regra vale.
- [ ] 4.45 Enforce `RK-10e25a7fd30b` — Condition: (dmd.QEdProcesso.fieldbyname('PORTDST').asstring = editportador); comentário `// RK-10e25a7fd30b` no ponto do código onde a regra vale.
- [ ] 4.46 Enforce `RK-b93c3f0e556a` — Exit: EditCodigo; comentário `// RK-b93c3f0e556a` no ponto do código onde a regra vale.
- [ ] 4.47 Enforce `RK-225debd4630a` — Condition: (fieldbyname('PORTADORATUAL').asstring = dmd.portadorusuario) or (dmd.codigousuario = 1) or (dmd.codigousuario = 5024) or (dmd.codigousuario = 5004)…; comentário `// RK-225debd4630a` no ponto do código onde a regra vale.
- [ ] 4.48 Enforce `RK-aad1087966dd` — Condition: ((fieldbyname('PORTADORATUAL').asstring <> 'DST') and ((fieldbyname('PORTADORATUAL').asstring <> 'NID') or (dmd.tipoportadorusuario = 'SVG'))) or…; comentário `// RK-aad1087966dd` no ponto do código onde a regra vale.
- [ ] 4.49 Enforce `RK-04f104a2ca55`, `RK-d40b26403801`, `RK-1090deb73bd6`, `RK-cc189e8a27a3`, `RK-afdbe6e23d7e`, `RK-6b1c5f52de44` — Condition: Q1.fieldbyname('TIPOPROCESSO').AsString = 'A'; comentário `// RK-04f104a2ca55` no ponto do código onde a regra vale.
- [ ] 4.50 Enforce `RK-302e1dd54579`, `RK-34f87a937019`, `RK-1ddd9ca726c5`, `RK-0fa7836d82b4`, `RK-384651d9944d`, `RK-956fb15063c7` — Condition: Q1.fieldbyname('TIPOPROCESSO').AsString = 'E'; comentário `// RK-302e1dd54579` no ponto do código onde a regra vale.
- [ ] 4.51 Enforce `RK-c0b18ea0addd`, `RK-dbd8b5f7923d`, `RK-98caf3a0acd7`, `RK-5dc89cd7e148`, `RK-764daa7399c1`, `RK-f29125d56f43` — Condition: Q1.fieldbyname('TIPOPROCESSO').AsString = 'D'; comentário `// RK-c0b18ea0addd` no ponto do código onde a regra vale.
- [ ] 4.52 Enforce `RK-d74678b69bb6` — Exit: EditCodigo; comentário `// RK-d74678b69bb6` no ponto do código onde a regra vale.
- [ ] 4.53 Enforce `RK-0e563273104a` — Condition: (fieldbyname('PORTADORATUAL').asstring = dmd.portadorusuario) or (dmd.codigousuario = 1) or (dmd.tipoportadorusuario = 'SVG') or…; comentário `// RK-0e563273104a` no ponto do código onde a regra vale.
- [ ] 4.54 Enforce `RK-cd684ff72a66` — Condition: (fieldbyname('PORTADORATUAL').asstring <> 'DST') or (dmd.codigousuario = 1); comentário `// RK-cd684ff72a66` no ponto do código onde a regra vale.
- [ ] 4.55 Enforce `RK-efc154b87d61` — Condition: (fieldbyname('PORTADORATUAL').asstring <> dmd.portadorusuario) and (fieldbyname('PORTADORATUAL').asstring <> dmd.tipoportadorusuario) and…; comentário `// RK-efc154b87d61` no ponto do código onde a regra vale.
- [ ] 4.56 Enforce `RK-03fba233892d` — Condition: proc <> q.fieldbyname('IDPROCESSO').asstring; comentário `// RK-03fba233892d` no ponto do código onde a regra vale. **(NEEDS REVIEW** — ler o fonte legado via MCP `getSourceFile`; deixar `// TODO(review): RK-03fba233892d`)
- [ ] 4.57 Enforce `RK-f105885b5c98`, `RK-6ad1ee3f7772` — Condition: Q1.fieldbyname('TIPOPROCESSO').AsString = 'O'; comentário `// RK-f105885b5c98` no ponto do código onde a regra vale.
- [ ] 4.58 Enforce `RK-57bfe4c1fc26` — Condition: COPY(Q1.fieldbyname('DATASAIDA').AsString, 1, 10) <> copy(DATASAIDAANT, 1, 10); comentário `// RK-57bfe4c1fc26` no ponto do código onde a regra vale.
- [ ] 4.59 Enforce `RK-e1c33cc4eaeb` — Condition: (fieldbyname('PORTADORATUAL').asstring = 'DST'); comentário `// RK-e1c33cc4eaeb` no ponto do código onde a regra vale.
- [ ] 4.60 Enforce `RK-a97d2ab85f95` — Condition: SaidaEmplacamento or ((not SaidaAdministrativo) and ((portorg = 'DAD') or (portorg = 'SERV') OR (portdst = 'SERV') OR (portorg = 'DIF') OR (portorg…; comentário `// RK-a97d2ab85f95` no ponto do código onde a regra vale.
- [ ] 4.61 Enforce `RK-b1d7663d3ae7` — Condition: (not SaidaEmplacamento) and (not SaidaAdministrativo) and ((portorg = 'DAD') or (portorg = 'DIF') OR (portorg = 'ACS1') OR (portdst = 'DAD') OR…; comentário `// RK-b1d7663d3ae7` no ponto do código onde a regra vale.
- [ ] 4.62 Enforce `RK-d8cc0103170d` — Condition: ((portorg = 'DAD') or (portorg = 'DIF') OR (portorg = 'ACS1') OR (portdst = 'DAD') OR (portorg = 'SERV') OR (portdst = 'SERV') OR (portdst = 'DIF')…; comentário `// RK-d8cc0103170d` no ponto do código onde a regra vale.

## 5. Verificação

- [ ] 5.1 Um teste por `#### Scenario:` de `specs/processos/spec.md`, todos verdes.
- [ ] 5.2 `openspec validate 002-processos --strict` passa; com o MCP da RNC conectado, `getRule` conferido para cada `RK-…` acima.
