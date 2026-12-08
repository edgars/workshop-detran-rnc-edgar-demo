# Spec Delta

## Purpose

Cadastro de Atos: a aplicação SHALL manter os registros de `ato` como o sistema legado mantinha — listar, criar, editar e excluir — aplicando as regras de negócio extraídas do legado.

## ADDED Requirements

### Requirement: Listar Atos
O sistema SHALL exibir em `/atos` uma lista paginada de Atos com busca e as colunas: `descricaoato`, `idato`.

#### Scenario: Abrir a lista
- **WHEN** o operador abre `/atos`
- **THEN** vê a tabela com as colunas `descricaoato`, `idato`, paginada
- **AND** pode filtrar pela busca

### Requirement: Criar Atos
O sistema SHALL permitir criar um registro de Atos em `/atos/new` com os campos, nesta ordem: `descricaoato`, `idato`.

#### Scenario: Salvar um registro válido
- **WHEN** o operador preenche o formulário e salva
- **THEN** o registro é gravado em `ato` e a lista o exibe

### Requirement: Editar Atos
O sistema SHALL permitir editar um registro existente de Atos em `/atos/[id]/edit`, com o formulário pré-preenchido.

#### Scenario: Alterar um registro
- **WHEN** o operador abre um registro da lista, altera um campo e salva
- **THEN** o registro é atualizado e a lista reflete a alteração

### Requirement: Excluir Atos
O sistema SHALL permitir excluir um registro de Atos após confirmação explícita.

#### Scenario: Excluir com confirmação
- **GIVEN** um registro aberto para edição
- **WHEN** o operador aciona *Excluir* e confirma
- **THEN** o registro é removido de `ato` e a lista não o exibe
- **AND** cancelar a confirmação não altera nada

### Requirement: Condition: (TRIM(QBrEdMovAto.FIELDBYNAME('IDATO').ASSTRING) = 'OK') OR…
O sistema SHALL aplicar a regra `RK-5b3dd71f9676`: Condition: (TRIM(QBrEdMovAto.FIELDBYNAME('IDATO').ASSTRING) = 'OK') OR (TRIM(QBrEdMovAto.FIELDBYNAME('IDATO').ASSTRING) = 'FAX') OR (TRIM(QBrEdMovAto.FIELDBYNAME('IDATO').ASSTRING) = 'OF') OR (TRIM(QBrEdMovAto.FIELDBYNAME('IDATO').ASSTRING) = 'UC') OR (TRIM(QBrEdMovAto.FIELDBYNAME('IDATO').ASSTRING) = 'DIE') OR (TRIM(QBrEdMovAto.FIELDBYNAME('IDATO').ASSTRING) = 'ENCIN') OR (TRIM(QBrEdMovAto.FIELDBYNAME('IDATO').ASSTRING) =…

#### Scenario: Regra aplicada
- **GIVEN** os campos `IDATO`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: (TRIM(QBrEdMovAto.FIELDBYNAME('IDATO').ASSTRING) = 'OK') OR (TRIM(QBrEdMovAto.FIELDBYNAME('IDATO').ASSTRING) = 'FAX') OR (TRIM(QBrEdMovAto.FIELDBYNAME('IDATO').ASSTRING) = 'OF') OR (TRIM(QBrEdMovAto.FIELDBYNAME('IDATO').ASSTRING) = 'UC') OR (TRIM(QBrEdMovAto.FIELDBYNAME('IDATO').ASSTRING) = 'DIE') OR (TRIM(QBrEdMovAto.FIELDBYNAME('IDATO').ASSTRING) = 'ENCIN') OR (TRIM(QBrEdMovAto.FIELDBYNAME('IDATO').ASSTRING) = 'ANAL') OR (TRIM(QBrEdMovAto.FIELDBYNAME('IDATO').ASSTRING) = 'CIENC') OR (TRIM(QBrEdMovAto.FIELDBYNAME('IDATO').ASSTRING) = 'DE') OR (TRIM(QBrEdMovAto.FIELDBYNAME('IDATO').ASSTRING) = 'SINF') OR (TRIM(QBrEdMovAto.FIELDBYNAME('IDATO').ASSTRING) = 'SA') OR (TRIM(QBrEdMovAto.FIELDBYNAME('IDATO').ASSTRING) = 'SAP')
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Autorização exigida: operação 'ACE' no módulo 'CADASTRO DE ATOS'
O sistema SHALL aplicar a regra `RK-f754f2e0880d`: Autorização exigida: operação 'ACE' no módulo 'CADASTRO DE ATOS' (origem: `UMenuPrincipal.pas:456`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Autorização exigida: operação 'ACE' no módulo 'CADASTRO DE ATOS'

### Requirement: Autorização exigida: operação 'ACE' no módulo 'CONCLUSÃO / ATOS'
O sistema SHALL aplicar a regra `RK-762d008c06ca`: Autorização exigida: operação 'ACE' no módulo 'CONCLUSÃO / ATOS' (origem: `UMenuPrincipal.pas:570`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Autorização exigida: operação 'ACE' no módulo 'CONCLUSÃO / ATOS'

### Requirement: Autorização exigida: operação 'ACE' no módulo 'RELATORIO ESTATISTICO DE ATOS'
O sistema SHALL aplicar a regra `RK-f7fc59c19d67`: Autorização exigida: operação 'ACE' no módulo 'RELATORIO ESTATISTICO DE ATOS' (origem: `UMenuPrincipal.pas:1252`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Autorização exigida: operação 'ACE' no módulo 'RELATORIO ESTATISTICO DE ATOS'

### Requirement: Autorização exigida: operação 'ACE' no módulo 'GRAFICO DE ATOS'
O sistema SHALL aplicar a regra `RK-6cc0d991b2fc`: Autorização exigida: operação 'ACE' no módulo 'GRAFICO DE ATOS' (origem: `UMenuPrincipal.pas:1354`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Autorização exigida: operação 'ACE' no módulo 'GRAFICO DE ATOS'

### Requirement: Condition: TipoOp = 'ATO'
O sistema SHALL aplicar as regras `RK-84a2d35272ef`, `RK-b288bc5bff3a`: Condition: TipoOp = 'ATO' (origem: `UMovProcessos2.pas:248`)

#### Scenario: Regra aplicada
- **WHEN** `TipoOp` igual a "ATO"
- **THEN** o sistema responde com "Condition: TipoOp = 'ATO'"
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Exit: EditAto
O sistema SHALL aplicar a regra `RK-28f787aba740`: Exit: EditAto (origem: `UMovProcessos2.pas:564`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `IDATO`, `PLACA`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** o formulário mostra "Exit: EditAto" no campo, a API responde `400` e nada é gravado
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Condition: sn('Ato já lançado para esta placa, deseja excluir ?')
O sistema SHALL aplicar a regra `RK-e4cf3a4ecb07`: Condition: sn('Ato já lançado para esta placa, deseja excluir ?') (origem: `UMovProcessos2.pas:590`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: sn('Ato já lançado para esta placa, deseja excluir ?')
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Change: EditAto
O sistema SHALL aplicar a regra `RK-2f8f67f9809b`: Change: EditAto (origem: `UMovProcessos2.pas:648`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `IDATO`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Change: EditAto
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Change: QEdMovAtoIDATO
O sistema SHALL aplicar a regra `RK-ca9e0a161ec7`: Change: QEdMovAtoIDATO (origem: `UDmd.pas:870`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `IDATO`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Change: QEdMovAtoIDATO
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Change: QEdAtoIDATO
O sistema SHALL aplicar a regra `RK-17ee52d90010`: Change: QEdAtoIDATO (origem: `UDmd.pas:885`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `IDATO`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Change: QEdAtoIDATO
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Autorização exigida: operação 'INC' no módulo 'CADASTRO DE ATOS'
O sistema SHALL aplicar a regra `RK-5fd2ea900d26`: Autorização exigida: operação 'INC' no módulo 'CADASTRO DE ATOS' (origem: `UCadAto.pas:139`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Autorização exigida: operação 'INC' no módulo 'CADASTRO DE ATOS'

### Requirement: Change: EditCodigo
O sistema SHALL aplicar a regra `RK-cb4032cb65d5`: Change: EditCodigo (origem: `UCadAto.pas:152`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `IDATO`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Change: EditCodigo
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Autorização exigida: operação 'ALT' no módulo 'CADASTRO DE ATOS'
O sistema SHALL aplicar a regra `RK-2dc9784e2d94`: Autorização exigida: operação 'ALT' no módulo 'CADASTRO DE ATOS' (origem: `UCadAto.pas:180`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Autorização exigida: operação 'ALT' no módulo 'CADASTRO DE ATOS'

### Requirement: Autorização exigida: operação 'EXC' no módulo 'CADASTRO DE ATOS'
O sistema SHALL aplicar a regra `RK-804e96529d15`: Autorização exigida: operação 'EXC' no módulo 'CADASTRO DE ATOS' (origem: `UCadAto.pas:195`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Autorização exigida: operação 'EXC' no módulo 'CADASTRO DE ATOS'

### Requirement: Exit: EditCodigo
O sistema SHALL aplicar a regra `RK-76439e494f31`: Exit: EditCodigo (origem: `UCadAto.pas:256`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `IDATO`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** o formulário mostra "Exit: EditCodigo" no campo, a API responde `400` e nada é gravado
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Campos obrigatórios de Atos
O sistema SHALL rejeitar a gravação de Atos sem os campos obrigatórios: `idato`.

#### Scenario: Salvar sem um campo obrigatório
- **WHEN** o operador salva com `idato` vazio
- **THEN** o formulário mostra erro inline no campo e nada é gravado
- **AND** a API responde `400` com a mensagem do campo

