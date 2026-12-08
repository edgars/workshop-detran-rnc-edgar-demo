# Spec Delta

## Purpose

Cadastro de Processos: a aplicação SHALL manter os registros de `processo` como o sistema legado mantinha — listar, criar, editar e excluir — aplicando as regras de negócio extraídas do legado.

## ADDED Requirements

### Requirement: Listar Processos
O sistema SHALL exibir em `/processos` uma lista paginada de Processos com busca e as colunas: `setororigem`, `idassunto`, `setordestino`.

#### Scenario: Abrir a lista
- **WHEN** o operador abre `/processos`
- **THEN** vê a tabela com as colunas `setororigem`, `idassunto`, `setordestino`, paginada
- **AND** pode filtrar pela busca

### Requirement: Criar Processos
O sistema SHALL permitir criar um registro de Processos em `/processos/new` com os campos, nesta ordem: `numeroprocesso`, `idprocesso`, `setororigem`, `idassunto`, `numguiaentrada`, `requerente`, `telrequerente`, `horaentrada`, `analise`, `analista`, `portadoratual`, `numguiasaida`, `setordestino`, `tipodocto`, `numdocto`, `apensos`, `dataconclusao`, `datainicio`, `dataentrada`, `dataanalise`, `datasaida`, `tipoprocesso`, `obs`, `obsconclusao`.

#### Scenario: Salvar um registro válido
- **WHEN** o operador preenche o formulário e salva
- **THEN** o registro é gravado em `processo` e a lista o exibe

### Requirement: Editar Processos
O sistema SHALL permitir editar um registro existente de Processos em `/processos/[id]/edit`, com o formulário pré-preenchido.

#### Scenario: Alterar um registro
- **WHEN** o operador abre um registro da lista, altera um campo e salva
- **THEN** o registro é atualizado e a lista reflete a alteração

### Requirement: Excluir Processos
O sistema SHALL permitir excluir um registro de Processos após confirmação explícita.

#### Scenario: Excluir com confirmação
- **GIVEN** um registro aberto para edição
- **WHEN** o operador aciona *Excluir* e confirma
- **THEN** o registro é removido de `processo` e a lista não o exibe
- **AND** cancelar a confirmação não altera nada

### Requirement: IDASSUNTO deve existir em ASSUNTO
O sistema SHALL aplicar as regras `RK-1718e1c13312`, `RK-d9b5fccba10f`, `RK-abd789c055df`, `RK-e5af6712ad0e`, `RK-1b358abd7a85`, `RK-483966a90b5c`, `RK-db4547b7c36d`, `RK-eb81a598f311`, `RK-c49caa3348b6`, `RK-234c54e9396b`, `RK-6fa7504acb1a`, `RK-5120dd85ee56`, `RK-cf0737cd56d6`, `RK-597be89fd4eb`, `RK-97042e4ce313`, `RK-11f61efbecbe`, `RK-e989b8fd7e0f`, `RK-322dc33e1724`, `RK-f53280368985`, `RK-fd2fe9100eae`, `RK-0277d8ec3e05`, `RK-f453b6dedea3`, `RK-ba6b11e5f6a0`,…

#### Scenario: Regra aplicada
- **WHEN** o operador salva com `IDASSUNTO` que não aponta para um ASSUNTO existente
- **THEN** o formulário marca o campo, a API responde `400` e nada é gravado
- **AND** também as regras equivalentes: `RK-6fe35b87f516`, `RK-ed3695038ebe`, `RK-dc027add86c9`, `RK-6a0cd4ffaf45`, `RK-8c0dfc3f32d7`, `RK-004b0326b108`, `RK-042899b965a3`

### Requirement: Condition: (dmd.iddosetor <> '02') and…
O sistema SHALL aplicar a regra `RK-01c8eaeb62b4`: Condition: (dmd.iddosetor <> '02') and (QMuda.fieldbyname('TIPOPROCESSO').ASString = 'E') and ((QMuda.fieldbyname('DATACONCLUSAO').isnull)) and ((tipoport = 'EXP') or (port2 = 'DAD') or (port2 = 'SERV')) (origem: `UMenuPrincipal.pas:760`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `TIPOPROCESSO`, `DATACONCLUSAO`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: (dmd.iddosetor <> '02') and (QMuda.fieldbyname('TIPOPROCESSO').ASString = 'E') and ((QMuda.fieldbyname('DATACONCLUSAO').isnull)) and ((tipoport = 'EXP') or (port2 = 'DAD') or (port2 = 'SERV'))

### Requirement: Condition: (dmd.iddosetor <> '02') and… — TIPOPROCESSO
O sistema SHALL aplicar a regra `RK-6323caba4ee5`: Condition: (dmd.iddosetor <> '02') and (QMuda.fieldbyname('TIPOPROCESSO').ASString = 'A') and ((QMuda.fieldbyname('DATAANALISE').isnull)) and ((tipoport = 'EXP') or (port2 = 'DAD') or (port2 = 'SERV')) and (dmd.codigousuario <> 5061) (origem: `UMenuPrincipal.pas:767`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `TIPOPROCESSO`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: (dmd.iddosetor <> '02') and (QMuda.fieldbyname('TIPOPROCESSO').ASString = 'A') and ((QMuda.fieldbyname('DATAANALISE').isnull)) and ((tipoport = 'EXP') or (port2 = 'DAD') or (port2 = 'SERV')) and (dmd.codigousuario <> 5061)

### Requirement: Autorização exigida: operação 'ACE' no módulo 'SAÍDA DE PROCESSOS DE…
O sistema SHALL aplicar a regra `RK-4391dfa8f2cf`: Autorização exigida: operação 'ACE' no módulo 'SAÍDA DE PROCESSOS DE EMPLACAMENTO' (origem: `UMenuPrincipal.pas:795`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Autorização exigida: operação 'ACE' no módulo 'SAÍDA DE PROCESSOS DE EMPLACAMENTO'

### Requirement: Condition: sn(setoraux + ' É o setor de origem dos processos ?')
O sistema SHALL aplicar as regras `RK-f5f46ce9a26f`, `RK-20ba2988a4f2`, `RK-68c2cdd769c4`: Condition: sn(setoraux + ' É o setor de origem dos processos ?') (origem: `UMenuPrincipal.pas:809`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: sn(setoraux + ' É o setor de origem dos processos ?')
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Autorização exigida: operação 'ACE' no módulo 'SAÍDA DE PROCESSOS…
O sistema SHALL aplicar as regras `RK-6615f3905bfc`, `RK-46d25d33ea59`: Autorização exigida: operação 'ACE' no módulo 'SAÍDA DE PROCESSOS ADMINISTRATIVOS' (origem: `UMenuPrincipal.pas:865`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Autorização exigida: operação 'ACE' no módulo 'SAÍDA DE PROCESSOS ADMINISTRATIVOS'

### Requirement: Autorização exigida: operação 'ACE' no módulo 'MANUTENÇÃO DE PROCESSOS'
O sistema SHALL aplicar a regra `RK-6aa5bb106501`: Autorização exigida: operação 'ACE' no módulo 'MANUTENÇÃO DE PROCESSOS' (origem: `UMenuPrincipal.pas:938`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Autorização exigida: operação 'ACE' no módulo 'MANUTENÇÃO DE PROCESSOS'

### Requirement: Autorização exigida: operação 'ACE' no módulo 'ENTRADA DE PROCESSOS'
O sistema SHALL aplicar a regra `RK-924b057b8bfa`: Autorização exigida: operação 'ACE' no módulo 'ENTRADA DE PROCESSOS' (origem: `UMenuPrincipal.pas:961`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Autorização exigida: operação 'ACE' no módulo 'ENTRADA DE PROCESSOS'

### Requirement: Condition: fieldbyname('PORTADORATUAL').AsString = 'DST'
O sistema SHALL aplicar a regra `RK-41abab61c3e9`: Condition: fieldbyname('PORTADORATUAL').AsString = 'DST' (origem: `UMenuPrincipal.pas:1093`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `PORTADORATUAL`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: fieldbyname('PORTADORATUAL').AsString = 'DST'

### Requirement: Autorização exigida: operação 'ACE' no módulo 'RELATORIO DE PROCESSOS POR ATO'
O sistema SHALL aplicar a regra `RK-69235e7353bc`: Autorização exigida: operação 'ACE' no módulo 'RELATORIO DE PROCESSOS POR ATO' (origem: `UMenuPrincipal.pas:1220`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Autorização exigida: operação 'ACE' no módulo 'RELATORIO DE PROCESSOS POR ATO'

### Requirement: Autorização exigida: operação 'ACE' no módulo 'RELATORIO DE TEMPO MEDIO DE…
O sistema SHALL aplicar a regra `RK-d9657f94b2f0`: Autorização exigida: operação 'ACE' no módulo 'RELATORIO DE TEMPO MEDIO DE PROCESSO' (origem: `UMenuPrincipal.pas:1279`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Autorização exigida: operação 'ACE' no módulo 'RELATORIO DE TEMPO MEDIO DE PROCESSO'

### Requirement: Condition: sn('Deseja imprimir todos os tipos de processos ?')
O sistema SHALL aplicar a regra `RK-580ed7e78816`: Condition: sn('Deseja imprimir todos os tipos de processos ?') (origem: `UMenuPrincipal.pas:1285`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: sn('Deseja imprimir todos os tipos de processos ?')
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Autorização exigida: operação 'ACE' no módulo 'RELATORIO DE PROCESSOS SEM…
O sistema SHALL aplicar a regra `RK-dd66af13bea7`: Autorização exigida: operação 'ACE' no módulo 'RELATORIO DE PROCESSOS SEM TRANSFERENCIA' (origem: `UMenuPrincipal.pas:1490`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Autorização exigida: operação 'ACE' no módulo 'RELATORIO DE PROCESSOS SEM TRANSFERENCIA'

### Requirement: Autorização exigida: operação 'ACE' no módulo 'RELATORIO DE PROCESSOS POR GUIA'
O sistema SHALL aplicar a regra `RK-a923d765ce0a`: Autorização exigida: operação 'ACE' no módulo 'RELATORIO DE PROCESSOS POR GUIA' (origem: `UMenuPrincipal.pas:1541`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Autorização exigida: operação 'ACE' no módulo 'RELATORIO DE PROCESSOS POR GUIA'

### Requirement: Autorização exigida: operação 'ACE' no módulo 'RELATORIO DE ESTATISTICA DE…
O sistema SHALL aplicar as regras `RK-0d238d92dadf`, `RK-1d3d8e1c9bfa`: Autorização exigida: operação 'ACE' no módulo 'RELATORIO DE ESTATISTICA DE ENTRADA DE PROCESSOS' (origem: `UMenuPrincipal.pas:1589`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Autorização exigida: operação 'ACE' no módulo 'RELATORIO DE ESTATISTICA DE ENTRADA DE PROCESSOS'

### Requirement: Condition: InputQuery('Confirmar Recebimento de Processos', 'Informar o…
O sistema SHALL aplicar a regra `RK-75492cfa899c`: Condition: InputQuery('Confirmar Recebimento de Processos', 'Informar o Portador:', portadorrec) (origem: `UMenuPrincipal.pas:1977`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: InputQuery('Confirmar Recebimento de Processos', 'Informar o Portador:', portadorrec)
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Condition: InputQuery('Cancelar envio de Processos', 'Informar o Portador:',…
O sistema SHALL aplicar a regra `RK-5311b1499c67`: Condition: InputQuery('Cancelar envio de Processos', 'Informar o Portador:', portadorrec) (origem: `UMenuPrincipal.pas:1993`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: InputQuery('Cancelar envio de Processos', 'Informar o Portador:', portadorrec)
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Condition: ((idportador <> 'EXPD') and (datatrans >…
O sistema SHALL aplicar a regra `RK-06877e43b716`: Condition: ((idportador <> 'EXPD') and (datatrans > QMuda.fieldbyname('DATA').AsDateTime + 3)) or ((idportador = 'EXPD') and (datatrans > QMuda.fieldbyname('DATA').AsDateTime + 5)) (origem: `UConfirmaRecebimento.pas:197`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `IDPORTADOR`, `DATA`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: ((idportador <> 'EXPD') and (datatrans > QMuda.fieldbyname('DATA').AsDateTime + 3)) or ((idportador = 'EXPD') and (datatrans > QMuda.fieldbyname('DATA').AsDateTime + 5))
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Condition: procant = Qry.fieldbyname('IDPROCESSO').AsString
O sistema SHALL aplicar as regras `RK-116fcbf36873`, `RK-db6a51a97c2f`, `RK-c7a07338025a`: Condition: procant = Qry.fieldbyname('IDPROCESSO').AsString (origem: `UEmiteGuiaSaida2.pas:119`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `IDPROCESSO`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: procant = Qry.fieldbyname('IDPROCESSO').AsString
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Condition: (fieldbyname('PORTADORATUAL').AsString <> EXPED) and…
O sistema SHALL aplicar a regra `RK-b095a200133b`: Condition: (fieldbyname('PORTADORATUAL').AsString <> EXPED) and (fieldbyname('PORTADORATUAL').AsString <> 'EXPDS') and (fieldbyname('IDASSUNTO').AsString <> 'AP') and (dmd.IDDOSETOR <> '02') (origem: `UMovProcessos2.pas:264`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `PORTADORATUAL`, `IDASSUNTO`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: (fieldbyname('PORTADORATUAL').AsString <> EXPED) and (fieldbyname('PORTADORATUAL').AsString <> 'EXPDS') and (fieldbyname('IDASSUNTO').AsString <> 'AP') and (dmd.IDDOSETOR <> '02')
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Condition: (fieldbyname('PORTADORATUAL').AsString <> EXPED) and (dmd.IDDOSETOR…
O sistema SHALL aplicar a regra `RK-ed8f354c8d25`: Condition: (fieldbyname('PORTADORATUAL').AsString <> EXPED) and (dmd.IDDOSETOR <> '00') and (fieldbyname('IDASSUNTO').AsString <> 'AP') (origem: `UMovProcessos2.pas:268`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `PORTADORATUAL`, `IDASSUNTO`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: (fieldbyname('PORTADORATUAL').AsString <> EXPED) and (dmd.IDDOSETOR <> '00') and (fieldbyname('IDASSUNTO').AsString <> 'AP')
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Condition: (fieldbyname('TIPOPROCESSO').AsString = 'A') and…
O sistema SHALL aplicar a regra `RK-7c88e36dc886`: Condition: (fieldbyname('TIPOPROCESSO').AsString = 'A') and (fieldbyname('DATAANALISE').ISNULL) and (dmd.codigousuario <> 1) (origem: `UMovProcessos2.pas:275`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `TIPOPROCESSO`, `DATAANALISE`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: (fieldbyname('TIPOPROCESSO').AsString = 'A') and (fieldbyname('DATAANALISE').ISNULL) and (dmd.codigousuario <> 1)

### Requirement: Condition: fieldbyname('SETORDESTINO').isnull
O sistema SHALL aplicar a regra `RK-16cf0a93c838`: Condition: fieldbyname('SETORDESTINO').isnull (origem: `UMovProcessos2.pas:287`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `SETORDESTINO`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: fieldbyname('SETORDESTINO').isnull

### Requirement: Condition: Sn('Deseja Abandonar este Processo ?')
O sistema SHALL aplicar a regra `RK-2d14e95bc7db`: Condition: Sn('Deseja Abandonar este Processo ?') (origem: `UMovProcessos2.pas:343`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: Sn('Deseja Abandonar este Processo ?')
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Change: EditAnalise
O sistema SHALL aplicar a regra `RK-69c4fe232d6b`: Change: EditAnalise (origem: `UMovProcessos2.pas:545`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `ANALISE`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Change: EditAnalise

### Requirement: Change: EditObsConclusao
O sistema SHALL aplicar a regra `RK-93ec850bf3cc`: Change: EditObsConclusao (origem: `UMovProcessos2.pas:643`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `OBSCONCLUSAO`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Change: EditObsConclusao

### Requirement: Exit: EditSetorDestino
O sistema SHALL aplicar a regra `RK-06f253ae5de0`: Exit: EditSetorDestino (origem: `UMovProcessos2.pas:680`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `SETORDESTINO`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** o formulário mostra "Exit: EditSetorDestino" no campo, a API responde `400` e nada é gravado

### Requirement: Change: EditGuiaSaida
O sistema SHALL aplicar a regra `RK-2e95fe4ed4ea`: Change: EditGuiaSaida (origem: `UMovProcessos2.pas:686`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `NUMGUIASAIDA`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Change: EditGuiaSaida

### Requirement: Condition: sn('Processo não existe ou já saiu do setor há mais de um ano, deseja…
O sistema SHALL aplicar a regra `RK-3e2aefc921b6`: Condition: sn('Processo não existe ou já saiu do setor há mais de um ano, deseja pesquisar no histórico !!!') (origem: `UMovProcessos.pas:206`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: sn('Processo não existe ou já saiu do setor há mais de um ano, deseja pesquisar no histórico !!!')
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Condition: (dmd.QEdProcesso.fieldbyname('TIPOPROCESSO').Asstring = 'D') and…
O sistema SHALL aplicar a regra `RK-673d99e8fd55`: Condition: (dmd.QEdProcesso.fieldbyname('TIPOPROCESSO').Asstring = 'D') and (param = true) (origem: `UMovProcessos.pas:329`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `TIPOPROCESSO`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: (dmd.QEdProcesso.fieldbyname('TIPOPROCESSO').Asstring = 'D') and (param = true)

### Requirement: Autorização exigida: operação 'ALT' no módulo 'MANUTENÇÃO DE PROCESSOS'
O sistema SHALL aplicar a regra `RK-26a6999eeb20`: Autorização exigida: operação 'ALT' no módulo 'MANUTENÇÃO DE PROCESSOS' (origem: `UMovProcessos.pas:1099`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Autorização exigida: operação 'ALT' no módulo 'MANUTENÇÃO DE PROCESSOS'

### Requirement: Autorização exigida: operação 'EXC' no módulo 'MANUTENÇÃO DE PROCESSOS'
O sistema SHALL aplicar as regras `RK-3ec1601b3313`, `RK-845d98ec12cd`: Autorização exigida: operação 'EXC' no módulo 'MANUTENÇÃO DE PROCESSOS' (origem: `UMovProcessos.pas:1122`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Autorização exigida: operação 'EXC' no módulo 'MANUTENÇÃO DE PROCESSOS'

### Requirement: Condition: InputQuery('Pesquisa por Numero de Processo', 'Numero :', Str)
O sistema SHALL aplicar a regra `RK-38aca1bb6b19`: Condition: InputQuery('Pesquisa por Numero de Processo', 'Numero :', Str) (origem: `UMovProcessos.pas:1313`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: InputQuery('Pesquisa por Numero de Processo', 'Numero :', Str)
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Exit: EditNumeroProcesso
O sistema SHALL aplicar a regra `RK-b83d39c44f1c`: Exit: EditNumeroProcesso (origem: `UMovProcessos.pas:1613`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `NUMEROPROCESSO`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** o formulário mostra "Exit: EditNumeroProcesso" no campo, a API responde `400` e nada é gravado

### Requirement: Aplica-se quando o registro está em [dsedit, dsinsert]
O sistema SHALL aplicar a regra `RK-e40507bec882`: Aplica-se quando o registro está em [dsedit, dsinsert] (origem: `UMovProcessos.pas:1617`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `NUMEROPROCESSO`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Aplica-se quando o registro está em [dsedit, dsinsert]

### Requirement: Condition: sn('Este número de processo já existe deseja puxar os dados ?')
O sistema SHALL aplicar a regra `RK-36da0ddd44bf`: Condition: sn('Este número de processo já existe deseja puxar os dados ?') (origem: `UMovProcessos.pas:1629`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: sn('Este número de processo já existe deseja puxar os dados ?')
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Exit: TipoProcesso
O sistema SHALL aplicar a regra `RK-5f3eb45edf94`: Exit: TipoProcesso (origem: `UMovProcessos.pas:1651`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `TIPOPROCESSO`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** o formulário mostra "Exit: TipoProcesso" no campo, a API responde `400` e nada é gravado

### Requirement: Exit: EditRequerente
O sistema SHALL aplicar a regra `RK-eca1ec6505fe`: Exit: EditRequerente (origem: `UMovProcessos.pas:1801`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `REQUERENTE`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** o formulário mostra "Exit: EditRequerente" no campo, a API responde `400` e nada é gravado

### Requirement: Condition: InputQuery('Pesquisa por Tipo de Processo', 'Tipo :', Str)
O sistema SHALL aplicar a regra `RK-1639cea3c0b2`: Condition: InputQuery('Pesquisa por Tipo de Processo', 'Tipo :', Str) (origem: `UMovProcessos.pas:1851`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: InputQuery('Pesquisa por Tipo de Processo', 'Tipo :', Str)
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Verifica preenchimento de EditObsProc
O sistema SHALL aplicar a regra `RK-ced57bb0693a`: Verifica preenchimento de EditObsProc (origem: `UMovProcessos.pas:2026`)

#### Scenario: Regra aplicada
- **WHEN** o operador salva enquanto `EditObsProc` vazio
- **THEN** o formulário mostra "Verifica preenchimento de EditObsProc" no campo, a API responde `400` e nada é gravado

### Requirement: Condition: (TipoProcesso.ItemIndex < 0)
O sistema SHALL aplicar a regra `RK-cd942b6f3b8b`: Condition: (TipoProcesso.ItemIndex < 0) (origem: `UMovProcessos.pas:2031`)

#### Scenario: Regra aplicada
- **WHEN** `ItemIndex` menor que `0`
- **THEN** o sistema responde com "Condition: (TipoProcesso.ItemIndex < 0)"

### Requirement: Condition: (dmd.iddosetor <> '02') and… — DATACONCLUSAO
O sistema SHALL aplicar a regra `RK-dd7cb8f50e43`: Condition: (dmd.iddosetor <> '02') and (dmd.QEdProcesso.fieldbyname('DATACONCLUSAO').isnull) and (dmd.QEdProcesso.fieldbyname('TIPOPROCESSO').ASString = 'E') and ((tipoport = 'EXP') or (editportador = 'DAD')) (origem: `UMudaPort2.pas:80`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `DATACONCLUSAO`, `TIPOPROCESSO`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: (dmd.iddosetor <> '02') and (dmd.QEdProcesso.fieldbyname('DATACONCLUSAO').isnull) and (dmd.QEdProcesso.fieldbyname('TIPOPROCESSO').ASString = 'E') and ((tipoport = 'EXP') or (editportador = 'DAD'))

### Requirement: Condition: (dmd.iddosetor <> '02') and… — RK-3d9da636a088
O sistema SHALL aplicar a regra `RK-3d9da636a088`: Condition: (dmd.iddosetor <> '02') and (dmd.QEdProcesso.fieldbyname('DATAANALISE').isnull) and (dmd.QEdProcesso.fieldbyname('TIPOPROCESSO').ASString = 'A') and ((TIPOPORT = 'EXP') or (editportador = 'DAD')) (origem: `UMudaPort2.pas:89`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `TIPOPROCESSO`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: (dmd.iddosetor <> '02') and (dmd.QEdProcesso.fieldbyname('DATAANALISE').isnull) and (dmd.QEdProcesso.fieldbyname('TIPOPROCESSO').ASString = 'A') and ((TIPOPORT = 'EXP') or (editportador = 'DAD'))

### Requirement: Condition: (dmd.QEdProcesso.fieldbyname('PORTADORATUAL').asstring =…
O sistema SHALL aplicar a regra `RK-c9037bd32dc7`: Condition: (dmd.QEdProcesso.fieldbyname('PORTADORATUAL').asstring = editportador) (origem: `UMudaPort2.pas:126`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `PORTADORATUAL`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: (dmd.QEdProcesso.fieldbyname('PORTADORATUAL').asstring = editportador)

### Requirement: Condition: (dmd.QEdProcesso.fieldbyname('PORTDST').asstring = editportador)
O sistema SHALL aplicar a regra `RK-10e25a7fd30b`: Condition: (dmd.QEdProcesso.fieldbyname('PORTDST').asstring = editportador) (origem: `UMudaPort2.pas:131`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `PORTDST`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: (dmd.QEdProcesso.fieldbyname('PORTDST').asstring = editportador)

### Requirement: Exit: EditCodigo
O sistema SHALL aplicar a regra `RK-b93c3f0e556a`: Exit: EditCodigo (origem: `UMudaPort2.pas:173`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `PORTADORATUAL`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** o formulário mostra "Exit: EditCodigo" no campo, a API responde `400` e nada é gravado

### Requirement: Condition: (fieldbyname('PORTADORATUAL').asstring = dmd.portadorusuario) or…
O sistema SHALL aplicar a regra `RK-225debd4630a`: Condition: (fieldbyname('PORTADORATUAL').asstring = dmd.portadorusuario) or (dmd.codigousuario = 1) or (dmd.codigousuario = 5024) or (dmd.codigousuario = 5004) or (dmd.tipoportadorusuario = 'SVG') or (fieldbyname('PORTADORATUAL').asstring = dmd.portadoraux1) or (fieldbyname('PORTADORATUAL').asstring = dmd.portadoraux2) (origem: `UMudaPort2.pas:201`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `PORTADORATUAL`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: (fieldbyname('PORTADORATUAL').asstring = dmd.portadorusuario) or (dmd.codigousuario = 1) or (dmd.codigousuario = 5024) or (dmd.codigousuario = 5004) or (dmd.tipoportadorusuario = 'SVG') or (fieldbyname('PORTADORATUAL').asstring = dmd.portadoraux1) or (fieldbyname('PORTADORATUAL').asstring = dmd.portadoraux2)

### Requirement: Condition: ((fieldbyname('PORTADORATUAL').asstring <> 'DST') and…
O sistema SHALL aplicar a regra `RK-aad1087966dd`: Condition: ((fieldbyname('PORTADORATUAL').asstring <> 'DST') and ((fieldbyname('PORTADORATUAL').asstring <> 'NID') or (dmd.tipoportadorusuario = 'SVG'))) or (dmd.codigousuario = 1) (origem: `UMudaPort2.pas:212`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `PORTADORATUAL`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: ((fieldbyname('PORTADORATUAL').asstring <> 'DST') and ((fieldbyname('PORTADORATUAL').asstring <> 'NID') or (dmd.tipoportadorusuario = 'SVG'))) or (dmd.codigousuario = 1)

### Requirement: Condition: Q1.fieldbyname('TIPOPROCESSO').AsString = 'A'
O sistema SHALL aplicar as regras `RK-04f104a2ca55`, `RK-d40b26403801`, `RK-1090deb73bd6`, `RK-cc189e8a27a3`, `RK-afdbe6e23d7e`, `RK-6b1c5f52de44`: Condition: Q1.fieldbyname('TIPOPROCESSO').AsString = 'A' (origem: `URelEstatisticaMovPortador.pas:92`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `TIPOPROCESSO`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: Q1.fieldbyname('TIPOPROCESSO').AsString = 'A'

### Requirement: Condition: Q1.fieldbyname('TIPOPROCESSO').AsString = 'E'
O sistema SHALL aplicar as regras `RK-302e1dd54579`, `RK-34f87a937019`, `RK-1ddd9ca726c5`, `RK-0fa7836d82b4`, `RK-384651d9944d`, `RK-956fb15063c7`: Condition: Q1.fieldbyname('TIPOPROCESSO').AsString = 'E' (origem: `URelEstatisticaMovPortador.pas:94`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `TIPOPROCESSO`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: Q1.fieldbyname('TIPOPROCESSO').AsString = 'E'

### Requirement: Condition: Q1.fieldbyname('TIPOPROCESSO').AsString = 'D'
O sistema SHALL aplicar as regras `RK-c0b18ea0addd`, `RK-dbd8b5f7923d`, `RK-98caf3a0acd7`, `RK-5dc89cd7e148`, `RK-764daa7399c1`, `RK-f29125d56f43`: Condition: Q1.fieldbyname('TIPOPROCESSO').AsString = 'D' (origem: `URelEstatisticaMovPortador.pas:96`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `TIPOPROCESSO`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: Q1.fieldbyname('TIPOPROCESSO').AsString = 'D'

### Requirement: Exit: EditCodigo — ANALISE
O sistema SHALL aplicar a regra `RK-d74678b69bb6`: Exit: EditCodigo (origem: `UAnalise.pas:130`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `ANALISE`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** o formulário mostra "Exit: EditCodigo" no campo, a API responde `400` e nada é gravado

### Requirement: Condition: (fieldbyname('PORTADORATUAL').asstring = dmd.portadorusuario) or… — PORTADORATUAL
O sistema SHALL aplicar a regra `RK-0e563273104a`: Condition: (fieldbyname('PORTADORATUAL').asstring = dmd.portadorusuario) or (dmd.codigousuario = 1) or (dmd.tipoportadorusuario = 'SVG') or (dmd.tipoportadorusuario = 'COO') or ((dmd.tipoportadorusuario = 'LAU') and (fieldbyname('PORTADORATUAL').asstring = 'LAU')) (origem: `UAnalise.pas:142`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `PORTADORATUAL`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: (fieldbyname('PORTADORATUAL').asstring = dmd.portadorusuario) or (dmd.codigousuario = 1) or (dmd.tipoportadorusuario = 'SVG') or (dmd.tipoportadorusuario = 'COO') or ((dmd.tipoportadorusuario = 'LAU') and (fieldbyname('PORTADORATUAL').asstring = 'LAU'))

### Requirement: Condition: (fieldbyname('PORTADORATUAL').asstring <> 'DST') or…
O sistema SHALL aplicar a regra `RK-cd684ff72a66`: Condition: (fieldbyname('PORTADORATUAL').asstring <> 'DST') or (dmd.codigousuario = 1) (origem: `UAnalise.pas:146`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `PORTADORATUAL`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: (fieldbyname('PORTADORATUAL').asstring <> 'DST') or (dmd.codigousuario = 1)

### Requirement: Condition: (fieldbyname('PORTADORATUAL').asstring <> dmd.portadorusuario) and…
O sistema SHALL aplicar a regra `RK-efc154b87d61`: Condition: (fieldbyname('PORTADORATUAL').asstring <> dmd.portadorusuario) and (fieldbyname('PORTADORATUAL').asstring <> dmd.tipoportadorusuario) and (dmd.codigousuario <> 1) (origem: `UAnalise.pas:148`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `PORTADORATUAL`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: (fieldbyname('PORTADORATUAL').asstring <> dmd.portadorusuario) and (fieldbyname('PORTADORATUAL').asstring <> dmd.tipoportadorusuario) and (dmd.codigousuario <> 1)

### Requirement: Condition: proc <> q.fieldbyname('IDPROCESSO').asstring
O sistema SHALL aplicar a regra `RK-03fba233892d`: Condition: proc <> q.fieldbyname('IDPROCESSO').asstring (origem: `UBM.pas:204`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `IDPROCESSO`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: proc <> q.fieldbyname('IDPROCESSO').asstring
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Condition: Q1.fieldbyname('TIPOPROCESSO').AsString = 'O'
O sistema SHALL aplicar as regras `RK-f105885b5c98`, `RK-6ad1ee3f7772`: Condition: Q1.fieldbyname('TIPOPROCESSO').AsString = 'O' (origem: `URelEstatisticaEntrada.pas:96`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `TIPOPROCESSO`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: Q1.fieldbyname('TIPOPROCESSO').AsString = 'O'

### Requirement: Condition: COPY(Q1.fieldbyname('DATASAIDA').AsString, 1, 10) <>…
O sistema SHALL aplicar a regra `RK-57bfe4c1fc26`: Condition: COPY(Q1.fieldbyname('DATASAIDA').AsString, 1, 10) <> copy(DATASAIDAANT, 1, 10) (origem: `URelEstatisticaSaida.pas:211`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `DATASAIDA`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: COPY(Q1.fieldbyname('DATASAIDA').AsString, 1, 10) <> copy(DATASAIDAANT, 1, 10)

### Requirement: Condition: (fieldbyname('PORTADORATUAL').asstring = 'DST')
O sistema SHALL aplicar a regra `RK-e1c33cc4eaeb`: Condition: (fieldbyname('PORTADORATUAL').asstring = 'DST') (origem: `UVistoriaEmTransito.pas:187`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `PORTADORATUAL`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: (fieldbyname('PORTADORATUAL').asstring = 'DST')

### Requirement: Condition: SaidaEmplacamento or ((not SaidaAdministrativo) and ((portorg =…
O sistema SHALL aplicar a regra `RK-a97d2ab85f95`: Condition: SaidaEmplacamento or ((not SaidaAdministrativo) and ((portorg = 'DAD') or (portorg = 'SERV') OR (portdst = 'SERV') OR (portorg = 'DIF') OR (portorg = 'ACS1') OR (portdst = 'DAD') or (portdst = 'DIF') OR (portdst = 'ACS1'))) (origem: `UMudaPortador.pas:70`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `PORTDST`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: SaidaEmplacamento or ((not SaidaAdministrativo) and ((portorg = 'DAD') or (portorg = 'SERV') OR (portdst = 'SERV') OR (portorg = 'DIF') OR (portorg = 'ACS1') OR (portdst = 'DAD') or (portdst = 'DIF') OR (portdst = 'ACS1')))

### Requirement: Condition: (not SaidaEmplacamento) and (not SaidaAdministrativo) and ((portorg =…
O sistema SHALL aplicar a regra `RK-b1d7663d3ae7`: Condition: (not SaidaEmplacamento) and (not SaidaAdministrativo) and ((portorg = 'DAD') or (portorg = 'DIF') OR (portorg = 'ACS1') OR (portdst = 'DAD') OR (portorg = 'SERV') OR (portdst = 'SERV') OR (portdst = 'DIF') OR (portdst = 'ACS1')) (origem: `UMudaPortador.pas:117`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `PORTDST`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: (not SaidaEmplacamento) and (not SaidaAdministrativo) and ((portorg = 'DAD') or (portorg = 'DIF') OR (portorg = 'ACS1') OR (portdst = 'DAD') OR (portorg = 'SERV') OR (portdst = 'SERV') OR (portdst = 'DIF') OR (portdst = 'ACS1'))

### Requirement: Condition: ((portorg = 'DAD') or (portorg = 'DIF') OR (portorg = 'ACS1') OR…
O sistema SHALL aplicar a regra `RK-d8cc0103170d`: Condition: ((portorg = 'DAD') or (portorg = 'DIF') OR (portorg = 'ACS1') OR (portdst = 'DAD') OR (portorg = 'SERV') OR (portdst = 'SERV') OR (portdst = 'DIF') or (portdst = 'ACS1')) and (not SaidaAdministrativo) (origem: `UMudaPortador.pas:194`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `PORTDST`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: ((portorg = 'DAD') or (portorg = 'DIF') OR (portorg = 'ACS1') OR (portdst = 'DAD') OR (portorg = 'SERV') OR (portdst = 'SERV') OR (portdst = 'DIF') or (portdst = 'ACS1')) and (not SaidaAdministrativo)

### Requirement: Campos obrigatórios de Processos
O sistema SHALL rejeitar a gravação de Processos sem os campos obrigatórios: `idprocesso`.

#### Scenario: Salvar sem um campo obrigatório
- **WHEN** o operador salva com `idprocesso` vazio
- **THEN** o formulário mostra erro inline no campo e nada é gravado
- **AND** a API responde `400` com a mensagem do campo

### Requirement: `idassunto` referencia Assunto
O campo `idassunto` de Processos SHALL ser escolhido entre os registros de Assunto (lista de `/api/assuntos`) e gravar o id do registro escolhido.

#### Scenario: Escolher um registro relacionado
- **WHEN** o operador abre o campo `idassunto`
- **THEN** vê os registros de Assunto e, ao escolher um, o id é gravado em `idassunto`

### Requirement: `setororigem` referencia Setor
O campo `setororigem` de Processos SHALL ser escolhido entre os registros de Setor (lista de `/api/setor`) e gravar o id do registro escolhido.

#### Scenario: Escolher um registro relacionado
- **WHEN** o operador abre o campo `setororigem`
- **THEN** vê os registros de Setor e, ao escolher um, o id é gravado em `setororigem`

### Requirement: `analista` referencia Portador
O campo `analista` de Processos SHALL ser escolhido entre os registros de Portador (lista de `/api/portadors`) e gravar o id do registro escolhido.

#### Scenario: Escolher um registro relacionado
- **WHEN** o operador abre o campo `analista`
- **THEN** vê os registros de Portador e, ao escolher um, o id é gravado em `analista`

### Requirement: `portadoratual` referencia Portador
O campo `portadoratual` de Processos SHALL ser escolhido entre os registros de Portador (lista de `/api/portadors`) e gravar o id do registro escolhido.

#### Scenario: Escolher um registro relacionado
- **WHEN** o operador abre o campo `portadoratual`
- **THEN** vê os registros de Portador e, ao escolher um, o id é gravado em `portadoratual`

### Requirement: `setordestino` referencia Setor
O campo `setordestino` de Processos SHALL ser escolhido entre os registros de Setor (lista de `/api/setor`) e gravar o id do registro escolhido.

#### Scenario: Escolher um registro relacionado
- **WHEN** o operador abre o campo `setordestino`
- **THEN** vê os registros de Setor e, ao escolher um, o id é gravado em `setordestino`

### Requirement: Entrada formatada em Processos
O formulário de Processos SHALL aplicar as máscaras e os serviços de endereço da fundação (`locale-and-formats`) aos seus campos: `telrequerente` `(##) ####-####`, `numdocto` `(##) ####-####`.

#### Scenario: `telrequerente` é digitado
- **WHEN** o usuário digita em `telrequerente`
- **THEN** o valor é formatado como `(##) ####-####`

#### Scenario: `numdocto` é digitado
- **WHEN** o usuário digita em `numdocto`
- **THEN** o valor é formatado como `(##) ####-####`

