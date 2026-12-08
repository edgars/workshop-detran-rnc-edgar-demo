# Spec Delta

## Purpose

Cadastro de Analises: a aplicação SHALL manter os registros de `analise` como o sistema legado mantinha — listar, criar, editar e excluir — aplicando as regras de negócio extraídas do legado.

## ADDED Requirements

### Requirement: Listar Analises
O sistema SHALL exibir em `/analises` uma lista paginada de Analises com busca e as colunas: `descricaoanalise`, `resumo`, `idanalise`.

#### Scenario: Abrir a lista
- **WHEN** o operador abre `/analises`
- **THEN** vê a tabela com as colunas `descricaoanalise`, `resumo`, `idanalise`, paginada
- **AND** pode filtrar pela busca

### Requirement: Criar Analises
O sistema SHALL permitir criar um registro de Analises em `/analises/new` com os campos, nesta ordem: `descricaoanalise`, `resumo`, `idanalise`.

#### Scenario: Salvar um registro válido
- **WHEN** o operador preenche o formulário e salva
- **THEN** o registro é gravado em `analise` e a lista o exibe

### Requirement: Editar Analises
O sistema SHALL permitir editar um registro existente de Analises em `/analises/[id]/edit`, com o formulário pré-preenchido.

#### Scenario: Alterar um registro
- **WHEN** o operador abre um registro da lista, altera um campo e salva
- **THEN** o registro é atualizado e a lista reflete a alteração

### Requirement: Excluir Analises
O sistema SHALL permitir excluir um registro de Analises após confirmação explícita.

#### Scenario: Excluir com confirmação
- **GIVEN** um registro aberto para edição
- **WHEN** o operador aciona *Excluir* e confirma
- **THEN** o registro é removido de `analise` e a lista não o exibe
- **AND** cancelar a confirmação não altera nada

### Requirement: Autorização exigida: operação 'ACE' no módulo 'CADASTRO DE ANALISE'
O sistema SHALL aplicar a regra `RK-7044d60e3fa7`: Autorização exigida: operação 'ACE' no módulo 'CADASTRO DE ANALISE' (origem: `UMenuPrincipal.pas:1391`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Autorização exigida: operação 'ACE' no módulo 'CADASTRO DE ANALISE'

### Requirement: Autorização exigida: operação 'INC' no módulo 'CADASTRO DE ANALISE'
O sistema SHALL aplicar a regra `RK-b9afbed7dbf8`: Autorização exigida: operação 'INC' no módulo 'CADASTRO DE ANALISE' (origem: `UCadAnalise.pas:139`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Autorização exigida: operação 'INC' no módulo 'CADASTRO DE ANALISE'

### Requirement: Change: EditCodigo
O sistema SHALL aplicar a regra `RK-184ac11f83cf`: Change: EditCodigo (origem: `UCadAnalise.pas:156`)

#### Scenario: Regra aplicada
- **GIVEN** os campos `IDANALISE`
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Change: EditCodigo

### Requirement: Autorização exigida: operação 'ALT' no módulo 'CADASTRO DE ANALISE'
O sistema SHALL aplicar a regra `RK-5d523f856b15`: Autorização exigida: operação 'ALT' no módulo 'CADASTRO DE ANALISE' (origem: `UCadAnalise.pas:194`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Autorização exigida: operação 'ALT' no módulo 'CADASTRO DE ANALISE'

### Requirement: Autorização exigida: operação 'EXC' no módulo 'CADASTRO DE ANALISE'
O sistema SHALL aplicar a regra `RK-1bfe3e8dcf03`: Autorização exigida: operação 'EXC' no módulo 'CADASTRO DE ANALISE' (origem: `UCadAnalise.pas:211`)

#### Scenario: Regra aplicada
- **WHEN** a operação que o legado controla por esta regra é executada
- **THEN** Autorização exigida: operação 'EXC' no módulo 'CADASTRO DE ANALISE'

### Requirement: IDUSR deve existir em USUARIO
O sistema SHALL aplicar a regra `RK-8146e2216f3d`: IDUSR must reference an existing USUARIO (origem: schema, `ANALISE.IDUSR`)

#### Scenario: Regra aplicada
- **WHEN** o operador salva com `IDUSR` que não aponta para um USUARIO existente
- **THEN** o formulário marca o campo, a API responde `400` e nada é gravado

### Requirement: Condition: TipoOp = 'ANALISE'
O sistema SHALL aplicar a regra `RK-177445982591`: Condition: TipoOp = 'ANALISE' (origem: `UMovProcessos2.pas:239`)

#### Scenario: Regra aplicada
- **WHEN** `TipoOp` igual a "ANALISE"
- **THEN** o sistema responde com "Condition: TipoOp = 'ANALISE'"
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Condition: TipoOp <> 'ANALISE'
O sistema SHALL aplicar a regra `RK-04515040279a`: Condition: TipoOp <> 'ANALISE' (origem: `UMovProcessos2.pas:331`)

#### Scenario: Regra aplicada
- **WHEN** `TipoOp` diferente de "ANALISE"
- **THEN** Condition: TipoOp <> 'ANALISE'

### Requirement: Condition: (TipoOp = 'ANALISE') or (TipoOp = 'SAIDA')
O sistema SHALL aplicar a regra `RK-43f5b8aa0736`: Condition: (TipoOp = 'ANALISE') or (TipoOp = 'SAIDA') (origem: `UMovProcessos2.pas:490`)

#### Scenario: Regra aplicada
- **WHEN** `TipoOp` igual a "ANALISE" ou `TipoOp` igual a "SAIDA"
- **THEN** o sistema responde com "Condition: (TipoOp = 'ANALISE') or (TipoOp = 'SAIDA')"
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Campos obrigatórios de Analises
O sistema SHALL rejeitar a gravação de Analises sem os campos obrigatórios: `idanalise`.

#### Scenario: Salvar sem um campo obrigatório
- **WHEN** o operador salva com `idanalise` vazio
- **THEN** o formulário mostra erro inline no campo e nada é gravado
- **AND** a API responde `400` com a mensagem do campo

