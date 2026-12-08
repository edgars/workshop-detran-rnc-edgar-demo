# Spec Delta

## Purpose

Cadastro de Usuarios: a aplicação SHALL manter os registros de `usuario` como o sistema legado mantinha — listar, criar, editar e excluir — aplicando as regras de negócio extraídas do legado.

## ADDED Requirements

### Requirement: Listar Usuarios
O sistema SHALL exibir em `/usuarios` uma lista paginada de Usuarios com busca e as colunas: `idportador`, `portaux1`, `portaux2`.

#### Scenario: Abrir a lista
- **WHEN** o operador abre `/usuarios`
- **THEN** vê a tabela com as colunas `idportador`, `portaux1`, `portaux2`, paginada
- **AND** pode filtrar pela busca

### Requirement: Criar Usuarios
O sistema SHALL permitir criar um registro de Usuarios em `/usuarios/new` com os campos, nesta ordem: `nomeusr`, `field4`, `idportador`, `portaux1`, `portaux2`, `statususuario`, `idusr`.

#### Scenario: Salvar um registro válido
- **WHEN** o operador preenche o formulário e salva
- **THEN** o registro é gravado em `usuario` e a lista o exibe

### Requirement: Editar Usuarios
O sistema SHALL permitir editar um registro existente de Usuarios em `/usuarios/[id]/edit`, com o formulário pré-preenchido.

#### Scenario: Alterar um registro
- **WHEN** o operador abre um registro da lista, altera um campo e salva
- **THEN** o registro é atualizado e a lista reflete a alteração

### Requirement: Excluir Usuarios
O sistema SHALL permitir excluir um registro de Usuarios após confirmação explícita.

#### Scenario: Excluir com confirmação
- **GIVEN** um registro aberto para edição
- **WHEN** o operador aciona *Excluir* e confirma
- **THEN** o registro é removido de `usuario` e a lista não o exibe
- **AND** cancelar a confirmação não altera nada

### Requirement: Change: QEdUsrSENHA
O sistema SHALL aplicar a regra `RK-8146709f1e85`: Change: QEdUsrSENHA (origem: `UDmd.pas:1012`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `SENHA`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Change: QEdUsrSENHA

### Requirement: IDPORTADOR deve existir em PORTADOR
O sistema SHALL aplicar as regras `RK-7b37ecbc34d6`, `RK-08232e0b1a8a`, `RK-f7a741a9a4a8`: IDPORTADOR must reference an existing PORTADOR (origem: schema, `USUARIO.IDPORTADOR`)

#### Scenario: Regra aplicada
- **WHEN** o operador salva com `IDPORTADOR` que não aponta para um PORTADOR existente
- **THEN** o formulário marca o campo, a API responde `400` e nada é gravado

### Requirement: Campos obrigatórios de Usuarios
O sistema SHALL rejeitar a gravação de Usuarios sem os campos obrigatórios: `idusr`.

#### Scenario: Salvar sem um campo obrigatório
- **WHEN** o operador salva com `idusr` vazio
- **THEN** o formulário mostra erro inline no campo e nada é gravado
- **AND** a API responde `400` com a mensagem do campo

### Requirement: `idportador` referencia Portador
O campo `idportador` de Usuarios SHALL ser escolhido entre os registros de Portador (lista de `/api/portadors`) e gravar o id do registro escolhido.

#### Scenario: Escolher um registro relacionado
- **WHEN** o operador abre o campo `idportador`
- **THEN** vê os registros de Portador e, ao escolher um, o id é gravado em `idportador`

### Requirement: `portaux1` referencia Portador
O campo `portaux1` de Usuarios SHALL ser escolhido entre os registros de Portador (lista de `/api/portador`) e gravar o id do registro escolhido.

#### Scenario: Escolher um registro relacionado
- **WHEN** o operador abre o campo `portaux1`
- **THEN** vê os registros de Portador e, ao escolher um, o id é gravado em `portaux1`

### Requirement: `portaux2` referencia Portador
O campo `portaux2` de Usuarios SHALL ser escolhido entre os registros de Portador (lista de `/api/portador`) e gravar o id do registro escolhido.

#### Scenario: Escolher um registro relacionado
- **WHEN** o operador abre o campo `portaux2`
- **THEN** vê os registros de Portador e, ao escolher um, o id é gravado em `portaux2`

