# Spec Delta

## Purpose

Cadastro de Assuntos: a aplicação SHALL manter os registros de `assunto` como o sistema legado mantinha — listar, criar, editar e excluir — aplicando as regras de negócio extraídas do legado.

## ADDED Requirements

### Requirement: Listar Assuntos
O sistema SHALL exibir em `/assuntos` uma lista paginada de Assuntos com busca e as colunas: `descricaoassunto`, `idassunto`.

#### Scenario: Abrir a lista
- **WHEN** o operador abre `/assuntos`
- **THEN** vê a tabela com as colunas `descricaoassunto`, `idassunto`, paginada
- **AND** pode filtrar pela busca

### Requirement: Criar Assuntos
O sistema SHALL permitir criar um registro de Assuntos em `/assuntos/new` com os campos, nesta ordem: `descricaoassunto`, `idassunto`.

#### Scenario: Salvar um registro válido
- **WHEN** o operador preenche o formulário e salva
- **THEN** o registro é gravado em `assunto` e a lista o exibe

### Requirement: Editar Assuntos
O sistema SHALL permitir editar um registro existente de Assuntos em `/assuntos/[id]/edit`, com o formulário pré-preenchido.

#### Scenario: Alterar um registro
- **WHEN** o operador abre um registro da lista, altera um campo e salva
- **THEN** o registro é atualizado e a lista reflete a alteração

### Requirement: Excluir Assuntos
O sistema SHALL permitir excluir um registro de Assuntos após confirmação explícita.

#### Scenario: Excluir com confirmação
- **GIVEN** um registro aberto para edição
- **WHEN** o operador aciona *Excluir* e confirma
- **THEN** o registro é removido de `assunto` e a lista não o exibe
- **AND** cancelar a confirmação não altera nada

### Requirement: Autorização exigida: operação 'ACE' no módulo 'CADASTRO DE ASSUNTOS'
O sistema SHALL aplicar a regra `RK-24eb3c41433d`: Autorização exigida: operação 'ACE' no módulo 'CADASTRO DE ASSUNTOS' (origem: `UMenuPrincipal.pas:464`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Autorização exigida: operação 'ACE' no módulo 'CADASTRO DE ASSUNTOS'

### Requirement: Autorização exigida: operação 'ACE' no módulo 'RELATORIO ESTATISTICO DE…
O sistema SHALL aplicar a regra `RK-773da80922a4`: Autorização exigida: operação 'ACE' no módulo 'RELATORIO ESTATISTICO DE ASSUNTOS' (origem: `UMenuPrincipal.pas:1753`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Autorização exigida: operação 'ACE' no módulo 'RELATORIO ESTATISTICO DE ASSUNTOS'

### Requirement: Autorização exigida: operação 'INC' no módulo 'CADASTRO DE ASSUNTOS'
O sistema SHALL aplicar a regra `RK-254b55579db0`: Autorização exigida: operação 'INC' no módulo 'CADASTRO DE ASSUNTOS' (origem: `UCadAssunto.pas:139`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Autorização exigida: operação 'INC' no módulo 'CADASTRO DE ASSUNTOS'

### Requirement: Autorização exigida: operação 'ALT' no módulo 'CADASTRO DE ASSUNTOS'
O sistema SHALL aplicar a regra `RK-e6af236a9113`: Autorização exigida: operação 'ALT' no módulo 'CADASTRO DE ASSUNTOS' (origem: `UCadAssunto.pas:180`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Autorização exigida: operação 'ALT' no módulo 'CADASTRO DE ASSUNTOS'

### Requirement: Autorização exigida: operação 'EXC' no módulo 'CADASTRO DE ASSUNTOS'
O sistema SHALL aplicar a regra `RK-68b5240e465e`: Autorização exigida: operação 'EXC' no módulo 'CADASTRO DE ASSUNTOS' (origem: `UCadAssunto.pas:195`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Autorização exigida: operação 'EXC' no módulo 'CADASTRO DE ASSUNTOS'

### Requirement: Campos obrigatórios de Assuntos
O sistema SHALL rejeitar a gravação de Assuntos sem os campos obrigatórios: `idassunto`.

#### Scenario: Salvar sem um campo obrigatório
- **WHEN** o operador salva com `idassunto` vazio
- **THEN** o formulário mostra erro inline no campo e nada é gravado
- **AND** a API responde `400` com a mensagem do campo

