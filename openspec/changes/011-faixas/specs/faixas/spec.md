# Spec Delta

## Purpose

Cadastro de Faixas: a aplicação SHALL manter os registros de `faixa` como o sistema legado mantinha — listar, criar, editar e excluir — aplicando as regras de negócio extraídas do legado.

## ADDED Requirements

### Requirement: Listar Faixas
O sistema SHALL exibir em `/faixas` uma lista paginada de Faixas com busca e as colunas: `numeroinicial`, `numerofinal`, `dataliberacao`.

#### Scenario: Abrir a lista
- **WHEN** o operador abre `/faixas`
- **THEN** vê a tabela com as colunas `numeroinicial`, `numerofinal`, `dataliberacao`, paginada
- **AND** pode filtrar pela busca

### Requirement: Criar Faixas
O sistema SHALL permitir criar um registro de Faixas em `/faixas/new` com os campos, nesta ordem: `numeroinicial`, `numerofinal`, `dataliberacao`.

#### Scenario: Salvar um registro válido
- **WHEN** o operador preenche o formulário e salva
- **THEN** o registro é gravado em `faixa` e a lista o exibe

### Requirement: Editar Faixas
O sistema SHALL permitir editar um registro existente de Faixas em `/faixas/[id]/edit`, com o formulário pré-preenchido.

#### Scenario: Alterar um registro
- **WHEN** o operador abre um registro da lista, altera um campo e salva
- **THEN** o registro é atualizado e a lista reflete a alteração

### Requirement: Excluir Faixas
O sistema SHALL permitir excluir um registro de Faixas após confirmação explícita.

#### Scenario: Excluir com confirmação
- **GIVEN** um registro aberto para edição
- **WHEN** o operador aciona *Excluir* e confirma
- **THEN** o registro é removido de `faixa` e a lista não o exibe
- **AND** cancelar a confirmação não altera nada

### Requirement: Autorização exigida: operação 'ACE' no módulo 'CADASTRA FAIXAS DE LAUDOS'
O sistema SHALL aplicar a regra `RK-342c79492b35`: Autorização exigida: operação 'ACE' no módulo 'CADASTRA FAIXAS DE LAUDOS' (origem: `UMenuPrincipal.pas:1787`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Autorização exigida: operação 'ACE' no módulo 'CADASTRA FAIXAS DE LAUDOS'

### Requirement: Autorização exigida: operação 'ACE' no módulo 'CHECKUP DE FAIXAS DE LAUDOS'
O sistema SHALL aplicar a regra `RK-daba553c7a3e`: Autorização exigida: operação 'ACE' no módulo 'CHECKUP DE FAIXAS DE LAUDOS' (origem: `UMenuPrincipal.pas:1797`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Autorização exigida: operação 'ACE' no módulo 'CHECKUP DE FAIXAS DE LAUDOS'

### Requirement: Exit: DataLiberacao
O sistema SHALL aplicar a regra `RK-59c58c5f9851`: Exit: DataLiberacao (origem: `UCadLiberacaoDoc.pas:240`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `DATALIBERACAO`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** o formulário mostra "Exit: DataLiberacao" no campo, a API responde `400` e nada é gravado

### Requirement: Change: NumeroFinal
O sistema SHALL aplicar a regra `RK-d39ba7a6ac91`: Change: NumeroFinal (origem: `UCadLiberacaoDoc.pas:252`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `NUMEROFINAL`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Change: NumeroFinal

### Requirement: Campos obrigatórios de Faixas
O sistema SHALL rejeitar a gravação de Faixas sem os campos obrigatórios: `dataliberacao`.

#### Scenario: Salvar sem um campo obrigatório
- **WHEN** o operador salva com `dataliberacao` vazio
- **THEN** o formulário mostra erro inline no campo e nada é gravado
- **AND** a API responde `400` com a mensagem do campo

