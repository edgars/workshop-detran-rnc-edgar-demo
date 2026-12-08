# Spec Delta

## Purpose

Cadastro de Doctos: a aplicação SHALL manter os registros de `doctos` como o sistema legado mantinha — listar, criar, editar e excluir — aplicando as regras de negócio extraídas do legado.

## ADDED Requirements

### Requirement: Listar Doctos
O sistema SHALL exibir em `/doctos` uma lista paginada de Doctos com busca e as colunas: `idsetor`.

#### Scenario: Abrir a lista
- **WHEN** o operador abre `/doctos`
- **THEN** vê a tabela com as colunas `idsetor`, paginada
- **AND** pode filtrar pela busca

### Requirement: Criar Doctos
O sistema SHALL permitir criar um registro de Doctos em `/doctos/new` com os campos, nesta ordem: `numero`, `assunto`, `idsetor`, `dataem`, `tipo`, `tipoassunto`, `obsdoc`.

#### Scenario: Salvar um registro válido
- **WHEN** o operador preenche o formulário e salva
- **THEN** o registro é gravado em `doctos` e a lista o exibe

### Requirement: Editar Doctos
O sistema SHALL permitir editar um registro existente de Doctos em `/doctos/[id]/edit`, com o formulário pré-preenchido.

#### Scenario: Alterar um registro
- **WHEN** o operador abre um registro da lista, altera um campo e salva
- **THEN** o registro é atualizado e a lista reflete a alteração

### Requirement: Excluir Doctos
O sistema SHALL permitir excluir um registro de Doctos após confirmação explícita.

#### Scenario: Excluir com confirmação
- **GIVEN** um registro aberto para edição
- **WHEN** o operador aciona *Excluir* e confirma
- **THEN** o registro é removido de `doctos` e a lista não o exibe
- **AND** cancelar a confirmação não altera nada

### Requirement: Condition: (DBRTipo.itemindex = 6)
O sistema SHALL aplicar a regra `RK-e22a830fb4c8`: Condition: (DBRTipo.itemindex = 6) (origem: `UCadDocumentos.pas:179`)

#### Scenario: Regra aplicada
- **WHEN** `itemindex` igual a `6`
- **THEN** o sistema responde com "Condition: (DBRTipo.itemindex = 6)"
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Condition: DBRTipo.itemindex = 0
O sistema SHALL aplicar a regra `RK-006625496a34`: Condition: DBRTipo.itemindex = 0 (origem: `UCadDocumentos.pas:223`)

#### Scenario: Regra aplicada
- **WHEN** `itemindex` igual a `0`
- **THEN** o sistema responde com "Condition: DBRTipo.itemindex = 0"
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Condition: DBRTipo.itemindex = 1
O sistema SHALL aplicar a regra `RK-1eaa86f53992`: Condition: DBRTipo.itemindex = 1 (origem: `UCadDocumentos.pas:225`)

#### Scenario: Regra aplicada
- **WHEN** `itemindex` igual a `1`
- **THEN** o sistema responde com "Condition: DBRTipo.itemindex = 1"
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Condition: DBRTipo.itemindex = 2
O sistema SHALL aplicar a regra `RK-44aac599abb1`: Condition: DBRTipo.itemindex = 2 (origem: `UCadDocumentos.pas:227`)

#### Scenario: Regra aplicada
- **WHEN** `itemindex` igual a `2`
- **THEN** o sistema responde com "Condition: DBRTipo.itemindex = 2"
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Condition: DBRTipo.itemindex = 3
O sistema SHALL aplicar a regra `RK-d992b52935ec`: Condition: DBRTipo.itemindex = 3 (origem: `UCadDocumentos.pas:229`)

#### Scenario: Regra aplicada
- **WHEN** `itemindex` igual a `3`
- **THEN** o sistema responde com "Condition: DBRTipo.itemindex = 3"
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Condition: DBRTipo.itemindex = 4
O sistema SHALL aplicar a regra `RK-1fbbe2158e49`: Condition: DBRTipo.itemindex = 4 (origem: `UCadDocumentos.pas:231`)

#### Scenario: Regra aplicada
- **WHEN** `itemindex` igual a `4`
- **THEN** o sistema responde com "Condition: DBRTipo.itemindex = 4"
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Condition: DBRTipo.itemindex = 5
O sistema SHALL aplicar a regra `RK-05c755ccb0cd`: Condition: DBRTipo.itemindex = 5 (origem: `UCadDocumentos.pas:233`)

#### Scenario: Regra aplicada
- **WHEN** `itemindex` igual a `5`
- **THEN** o sistema responde com "Condition: DBRTipo.itemindex = 5"
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Condition: DBRTipo.itemindex = 6
O sistema SHALL aplicar as regras `RK-8d0948fb4295`, `RK-8334ab30d312`: Condition: DBRTipo.itemindex = 6 (origem: `UCadDocumentos.pas:235`)

#### Scenario: Regra aplicada
- **WHEN** `itemindex` igual a `6`
- **THEN** o sistema responde com "Condition: DBRTipo.itemindex = 6"
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Condition: (DBRTipo.itemindex = 6) or…
O sistema SHALL aplicar a regra `RK-2662c607389d`: Condition: (DBRTipo.itemindex = 6) or (dmd.QEdDoctos.fieldbyname('TIPO').AsString = 'DQ') (origem: `UCadDocumentos.pas:255`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `Tipo`, `TIPO`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: (DBRTipo.itemindex = 6) or (dmd.QEdDoctos.fieldbyname('TIPO').AsString = 'DQ')
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Condition: DBRTipo.itemindex = -1
O sistema SHALL aplicar a regra `RK-858ccf254a8a`: Condition: DBRTipo.itemindex = -1 (origem: `UCadDocumentos.pas:348`)

#### Scenario: Regra aplicada
- **WHEN** `itemindex` igual a `-1`
- **THEN** o sistema responde com "Condition: DBRTipo.itemindex = -1"
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Condition: DBRTipo.itemindex < 7
O sistema SHALL aplicar a regra `RK-d65ba17e9c11`: Condition: DBRTipo.itemindex < 7 (origem: `UCadDocumentos.pas:369`)

#### Scenario: Regra aplicada
- **WHEN** `itemindex` menor que `7`
- **THEN** o sistema responde com "Condition: DBRTipo.itemindex < 7"
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Condition: Dmd.QBrDoctos.fieldbyname('TIPO').ASSTRING = 'CI'
O sistema SHALL aplicar a regra `RK-6f41c9e9c2cf`: Condition: Dmd.QBrDoctos.fieldbyname('TIPO').ASSTRING = 'CI' (origem: `UCadDocumentos.pas:554`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `TIPO`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: Dmd.QBrDoctos.fieldbyname('TIPO').ASSTRING = 'CI'
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Condition: Dmd.QBrDoctos.fieldbyname('TIPO').ASSTRING = 'OF'
O sistema SHALL aplicar a regra `RK-4d5eff4eb004`: Condition: Dmd.QBrDoctos.fieldbyname('TIPO').ASSTRING = 'OF' (origem: `UCadDocumentos.pas:557`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `TIPO`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: Dmd.QBrDoctos.fieldbyname('TIPO').ASSTRING = 'OF'
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: IDUSR deve existir em USUARIO
O sistema SHALL aplicar as regras `RK-78f94bddea8f`, `RK-314d69ad10d4`: IDUSR must reference an existing USUARIO (origem: schema, `DOCTOS.IDUSR`)

#### Scenario: Regra aplicada
- **WHEN** o operador salva com `IDUSR` que não aponta para um USUARIO existente
- **THEN** o formulário marca o campo, a API responde `400` e nada é gravado

### Requirement: IDSETOR deve existir em SETOR
O sistema SHALL aplicar as regras `RK-0e7b8fb747da`, `RK-d11abf3f0e43`, `RK-c0f00867bb9d`: IDSETOR must reference an existing SETOR (origem: schema, `DOCTOS.IDSETOR`)

#### Scenario: Regra aplicada
- **WHEN** o operador salva com `IDSETOR` que não aponta para um SETOR existente
- **THEN** o formulário marca o campo, a API responde `400` e nada é gravado

### Requirement: Condition: Tipo = 'NUMPROCESSO'
O sistema SHALL aplicar as regras `RK-fe8543cc211b`, `RK-f04bbd7340df`, `RK-265ad53b4740`, `RK-793a14d27fd5`: Condition: Tipo = 'NUMPROCESSO' (origem: `UDmd.pas:595`)

#### Scenario: Regra aplicada
- **WHEN** `Tipo` igual a "NUMPROCESSO"
- **THEN** o sistema responde com "Condition: Tipo = 'NUMPROCESSO'"
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Condition: Tipo = 'NUMSAIDA'
O sistema SHALL aplicar as regras `RK-61cd8990af5a`, `RK-7327acc311d8`, `RK-69a598b5dce7`, `RK-6de65123739c`: Condition: Tipo = 'NUMSAIDA' (origem: `UDmd.pas:597`)

#### Scenario: Regra aplicada
- **WHEN** `Tipo` igual a "NUMSAIDA"
- **THEN** o sistema responde com "Condition: Tipo = 'NUMSAIDA'"
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Condition: Tipo = 'NUMFAX'
O sistema SHALL aplicar as regras `RK-0c7e210aca59`, `RK-53a1f7b38a9a`, `RK-b6717e1a56ec`, `RK-b86fd1867270`: Condition: Tipo = 'NUMFAX' (origem: `UDmd.pas:599`)

#### Scenario: Regra aplicada
- **WHEN** `Tipo` igual a "NUMFAX"
- **THEN** o sistema responde com "Condition: Tipo = 'NUMFAX'"
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Condition: Tipo = 'NUMOFICIO'
O sistema SHALL aplicar as regras `RK-296b2f6ac009`, `RK-3a4c826cc324`, `RK-c8601c12b7c8`, `RK-52023da92ee6`: Condition: Tipo = 'NUMOFICIO' (origem: `UDmd.pas:601`)

#### Scenario: Regra aplicada
- **WHEN** `Tipo` igual a "NUMOFICIO"
- **THEN** o sistema responde com "Condition: Tipo = 'NUMOFICIO'"
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Condition: Tipo = 'NUMCI'
O sistema SHALL aplicar as regras `RK-f46db7ca2d58`, `RK-df742a0abc8e`, `RK-9487a41ff1ae`, `RK-6553b9fc7f58`: Condition: Tipo = 'NUMCI' (origem: `UDmd.pas:603`)

#### Scenario: Regra aplicada
- **WHEN** `Tipo` igual a "NUMCI"
- **THEN** o sistema responde com "Condition: Tipo = 'NUMCI'"
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Condition: Tipo = 'NUMOFLIBVEIC'
O sistema SHALL aplicar as regras `RK-a1ab54e4ba8d`, `RK-6df2c4e9449e`, `RK-a40e3cdfa91c`, `RK-2ce8ed9ba174`: Condition: Tipo = 'NUMOFLIBVEIC' (origem: `UDmd.pas:605`)

#### Scenario: Regra aplicada
- **WHEN** `Tipo` igual a "NUMOFLIBVEIC"
- **THEN** o sistema responde com "Condition: Tipo = 'NUMOFLIBVEIC'"
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Condition: Tipo = 'NUMOFREMMOTOR'
O sistema SHALL aplicar as regras `RK-cf90dbade501`, `RK-719846c116d1`, `RK-84bc3c5e7ffc`, `RK-b10d6c86c6f4`: Condition: Tipo = 'NUMOFREMMOTOR' (origem: `UDmd.pas:607`)

#### Scenario: Regra aplicada
- **WHEN** `Tipo` igual a "NUMOFREMMOTOR"
- **THEN** o sistema responde com "Condition: Tipo = 'NUMOFREMMOTOR'"
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Condition: Tipo = 'NUMDESARQUIV'
O sistema SHALL aplicar as regras `RK-3e2fec36a5cd`, `RK-b427f7c357f3`, `RK-70927e7e6620`, `RK-ce927eb8c816`: Condition: Tipo = 'NUMDESARQUIV' (origem: `UDmd.pas:609`)

#### Scenario: Regra aplicada
- **WHEN** `Tipo` igual a "NUMDESARQUIV"
- **THEN** o sistema responde com "Condition: Tipo = 'NUMDESARQUIV'"
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Condition: not Q1.fieldbyname('DATAENTREGA').isnull and not…
O sistema SHALL aplicar a regra `RK-a8d3be2676c6`: Condition: not Q1.fieldbyname('DATAENTREGA').isnull and not Q1.fieldbyname('DATARESPOSTA').isnull (origem: `URelDoctos.pas:227`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `DATAENTREGA`, `DATARESPOSTA`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: not Q1.fieldbyname('DATAENTREGA').isnull and not Q1.fieldbyname('DATARESPOSTA').isnull

### Requirement: Campos obrigatórios de Doctos
O sistema SHALL rejeitar a gravação de Doctos sem os campos obrigatórios: `numero`, `tipo`.

#### Scenario: Salvar sem um campo obrigatório
- **WHEN** o operador salva com `numero` vazio
- **THEN** o formulário mostra erro inline no campo e nada é gravado
- **AND** a API responde `400` com a mensagem do campo

### Requirement: `idsetor` referencia Setor
O campo `idsetor` de Doctos SHALL ser escolhido entre os registros de Setor (lista de `/api/setors`) e gravar o id do registro escolhido.

#### Scenario: Escolher um registro relacionado
- **WHEN** o operador abre o campo `idsetor`
- **THEN** vê os registros de Setor e, ao escolher um, o id é gravado em `idsetor`

