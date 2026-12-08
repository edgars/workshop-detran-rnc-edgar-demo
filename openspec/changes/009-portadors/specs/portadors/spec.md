# Spec Delta

## Purpose

Cadastro de Portadors: a aplicação SHALL manter os registros de `portador` como o sistema legado mantinha — listar, criar, editar e excluir — aplicando as regras de negócio extraídas do legado.

## ADDED Requirements

### Requirement: Listar Portadors
O sistema SHALL exibir em `/portadors` uma lista paginada de Portadors com busca e as colunas: `portdst1`, `portdst2`, `portdst3`, `portdst4`, `portdst5`.

#### Scenario: Abrir a lista
- **WHEN** o operador abre `/portadors`
- **THEN** vê a tabela com as colunas `portdst1`, `portdst2`, `portdst3`, `portdst4`, `portdst5`, paginada
- **AND** pode filtrar pela busca

### Requirement: Criar Portadors
O sistema SHALL permitir criar um registro de Portadors em `/portadors/new` com os campos, nesta ordem: `descricaoportador`, `idportador`, `portdst1`, `portdst2`, `portdst3`, `portdst4`, `portdst5`, `portdst6`, `tipoportador`, `situacao`.

#### Scenario: Salvar um registro válido
- **WHEN** o operador preenche o formulário e salva
- **THEN** o registro é gravado em `portador` e a lista o exibe

### Requirement: Editar Portadors
O sistema SHALL permitir editar um registro existente de Portadors em `/portadors/[id]/edit`, com o formulário pré-preenchido.

#### Scenario: Alterar um registro
- **WHEN** o operador abre um registro da lista, altera um campo e salva
- **THEN** o registro é atualizado e a lista reflete a alteração

### Requirement: Excluir Portadors
O sistema SHALL permitir excluir um registro de Portadors após confirmação explícita.

#### Scenario: Excluir com confirmação
- **GIVEN** um registro aberto para edição
- **WHEN** o operador aciona *Excluir* e confirma
- **THEN** o registro é removido de `portador` e a lista não o exibe
- **AND** cancelar a confirmação não altera nada

### Requirement: Autorização exigida: operação 'ACE' no módulo 'MUDANÇA DE PORTADOR'
O sistema SHALL aplicar as regras `RK-8190f1c56fc6`, `RK-62e8dd4a794f`: Autorização exigida: operação 'ACE' no módulo 'MUDANÇA DE PORTADOR' (origem: `UMenuPrincipal.pas:597`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Autorização exigida: operação 'ACE' no módulo 'MUDANÇA DE PORTADOR'

### Requirement: Condition: Q.fieldbyname('SITUACAO').Asstring = 'C'
O sistema SHALL aplicar as regras `RK-ae03a4d0b615`, `RK-e34727da79ce`: Condition: Q.fieldbyname('SITUACAO').Asstring = 'C' (origem: `UPortInicial.pas:58`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `SITUACAO`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: Q.fieldbyname('SITUACAO').Asstring = 'C'

### Requirement: Change: QEdPortadorPORTDST1
O sistema SHALL aplicar a regra `RK-8f7ae55a0dae`: Change: QEdPortadorPORTDST1 (origem: `UDmd.pas:1007`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `PORTDST1`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Change: QEdPortadorPORTDST1

### Requirement: Exit: DBRadioGroup1
O sistema SHALL aplicar a regra `RK-2acbe1e75eb6`: Exit: DBRadioGroup1 (origem: `UCadPortador.pas:283`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `TIPOPORTADOR`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** o formulário mostra "Exit: DBRadioGroup1" no campo, a API responde `400` e nada é gravado

### Requirement: Condition: DbRadioGroup1.itemindex > -1
O sistema SHALL aplicar a regra `RK-dd43db9f8ced`: Condition: DbRadioGroup1.itemindex > -1 (origem: `UCadPortador.pas:287`)

#### Scenario: Regra aplicada
- **WHEN** `itemindex` maior que `-1`
- **THEN** o sistema responde com "Condition: DbRadioGroup1.itemindex > -1"

### Requirement: Condition: DbRadioGroup1.itemindex = 0
O sistema SHALL aplicar a regra `RK-34e091257066`: Condition: DbRadioGroup1.itemindex = 0 (origem: `UCadPortador.pas:289`)

#### Scenario: Regra aplicada
- **WHEN** `itemindex` igual a `0`
- **THEN** o sistema responde com "Condition: DbRadioGroup1.itemindex = 0"

### Requirement: Campos obrigatórios de Portadors
O sistema SHALL rejeitar a gravação de Portadors sem os campos obrigatórios: `idportador`.

#### Scenario: Salvar sem um campo obrigatório
- **WHEN** o operador salva com `idportador` vazio
- **THEN** o formulário mostra erro inline no campo e nada é gravado
- **AND** a API responde `400` com a mensagem do campo

