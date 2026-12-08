# Spec Delta

## Purpose

Cadastro de Acessos: a aplicação SHALL manter os registros de `acesso` como o sistema legado mantinha — listar, criar, editar e excluir — aplicando as regras de negócio extraídas do legado.

## ADDED Requirements

### Requirement: Listar Acessos
O sistema SHALL exibir em `/acessos` uma lista paginada de Acessos com busca e as colunas: `idusr`.

#### Scenario: Abrir a lista
- **WHEN** o operador abre `/acessos`
- **THEN** vê a tabela com as colunas `idusr`, paginada
- **AND** pode filtrar pela busca

### Requirement: Criar Acessos
O sistema SHALL permitir criar um registro de Acessos em `/acessos/new` com os campos, nesta ordem: `idusr`, `idmodulo`, `acesso`, `inclusao`, `alteracao`, `exclusao`, `consulta`.

#### Scenario: Salvar um registro válido
- **WHEN** o operador preenche o formulário e salva
- **THEN** o registro é gravado em `acesso` e a lista o exibe

### Requirement: Editar Acessos
O sistema SHALL permitir editar um registro existente de Acessos em `/acessos/[id]/edit`, com o formulário pré-preenchido.

#### Scenario: Alterar um registro
- **WHEN** o operador abre um registro da lista, altera um campo e salva
- **THEN** o registro é atualizado e a lista reflete a alteração

### Requirement: Excluir Acessos
O sistema SHALL permitir excluir um registro de Acessos após confirmação explícita.

#### Scenario: Excluir com confirmação
- **GIVEN** um registro aberto para edição
- **WHEN** o operador aciona *Excluir* e confirma
- **THEN** o registro é removido de `acesso` e a lista não o exibe
- **AND** cancelar a confirmação não altera nada

### Requirement: Autorização exigida: operação 'ACE' no módulo 'CADASTRO DE ACESSOS'
O sistema SHALL aplicar a regra `RK-7887c1e2c453`: Autorização exigida: operação 'ACE' no módulo 'CADASTRO DE ACESSOS' (origem: `UMenuPrincipal.pas:337`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Autorização exigida: operação 'ACE' no módulo 'CADASTRO DE ACESSOS'

### Requirement: IDUSR deve existir em USUARIO
O sistema SHALL aplicar as regras `RK-aa19a2e6f0cd`, `RK-40b3d89147ea`: IDUSR must reference an existing USUARIO (origem: schema, `ACESSO.IDUSR`)

#### Scenario: Regra aplicada
- **WHEN** o operador salva com `IDUSR` que não aponta para um USUARIO existente
- **THEN** o formulário marca o campo, a API responde `400` e nada é gravado

### Requirement: Condition: (operacao = 'ACE') and (Q.fieldbyname('ACESSO').asboolean)
O sistema SHALL aplicar a regra `RK-8be4ddb1cdff`: Condition: (operacao = 'ACE') and (Q.fieldbyname('ACESSO').asboolean) (origem: `USenha.pas:66`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `ACESSO`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: (operacao = 'ACE') and (Q.fieldbyname('ACESSO').asboolean)

### Requirement: Condition: (operacao = 'INC') and (Q.fieldbyname('INCLUSAO').asboolean)
O sistema SHALL aplicar a regra `RK-480276173e12`: Condition: (operacao = 'INC') and (Q.fieldbyname('INCLUSAO').asboolean) (origem: `USenha.pas:68`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `INCLUSAO`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: (operacao = 'INC') and (Q.fieldbyname('INCLUSAO').asboolean)

### Requirement: Condition: (operacao = 'ALT') and (Q.fieldbyname('ALTERACAO').asboolean)
O sistema SHALL aplicar a regra `RK-9f5bf2c13071`: Condition: (operacao = 'ALT') and (Q.fieldbyname('ALTERACAO').asboolean) (origem: `USenha.pas:70`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `ALTERACAO`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: (operacao = 'ALT') and (Q.fieldbyname('ALTERACAO').asboolean)

### Requirement: Condition: (operacao = 'EXC') and (Q.fieldbyname('EXCLUSAO').asboolean)
O sistema SHALL aplicar a regra `RK-10d36f1bf94b`: Condition: (operacao = 'EXC') and (Q.fieldbyname('EXCLUSAO').asboolean) (origem: `USenha.pas:72`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `EXCLUSAO`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: (operacao = 'EXC') and (Q.fieldbyname('EXCLUSAO').asboolean)

### Requirement: Condition: (operacao = 'CON') and (Q.fieldbyname('CONSULTA').asboolean)
O sistema SHALL aplicar a regra `RK-3d5e1a78a867`: Condition: (operacao = 'CON') and (Q.fieldbyname('CONSULTA').asboolean) (origem: `USenha.pas:74`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `CONSULTA`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Condition: (operacao = 'CON') and (Q.fieldbyname('CONSULTA').asboolean)

### Requirement: Autorização exigida: operação 'INC' no módulo 'CADASTRO DE ACESSOS'
O sistema SHALL aplicar a regra `RK-c225c8650a93`: Autorização exigida: operação 'INC' no módulo 'CADASTRO DE ACESSOS' (origem: `UCadAcesso.pas:140`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Autorização exigida: operação 'INC' no módulo 'CADASTRO DE ACESSOS'

### Requirement: Autorização exigida: operação 'ALT' no módulo 'CADASTRO DE ACESSOS'
O sistema SHALL aplicar a regra `RK-74f61a980f25`: Autorização exigida: operação 'ALT' no módulo 'CADASTRO DE ACESSOS' (origem: `UCadAcesso.pas:194`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Autorização exigida: operação 'ALT' no módulo 'CADASTRO DE ACESSOS'

### Requirement: Autorização exigida: operação 'EXC' no módulo 'CADASTRO DE ACESSOS'
O sistema SHALL aplicar a regra `RK-0ee7a98bb88e`: Autorização exigida: operação 'EXC' no módulo 'CADASTRO DE ACESSOS' (origem: `UCadAcesso.pas:211`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Autorização exigida: operação 'EXC' no módulo 'CADASTRO DE ACESSOS'

### Requirement: Campos obrigatórios de Acessos
O sistema SHALL rejeitar a gravação de Acessos sem os campos obrigatórios: `idusr`, `idmodulo`.

#### Scenario: Salvar sem um campo obrigatório
- **WHEN** o operador salva com `idusr` vazio
- **THEN** o formulário mostra erro inline no campo e nada é gravado
- **AND** a API responde `400` com a mensagem do campo

