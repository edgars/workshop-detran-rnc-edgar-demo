# Spec Delta

## Purpose

Cadastro de Setors: a aplicação SHALL manter os registros de `setor` como o sistema legado mantinha — listar, criar, editar e excluir — aplicando as regras de negócio extraídas do legado.

## ADDED Requirements

### Requirement: Listar Setors
O sistema SHALL exibir em `/setors` uma lista paginada de Setors com busca e as colunas: `descricaosetor`, `idSetor`.

#### Scenario: Abrir a lista
- **WHEN** o operador abre `/setors`
- **THEN** vê a tabela com as colunas `descricaosetor`, `idSetor`, paginada
- **AND** pode filtrar pela busca

### Requirement: Criar Setors
O sistema SHALL permitir criar um registro de Setors em `/setors/new` com os campos, nesta ordem: `descricaosetor`, `idSetor`.

#### Scenario: Salvar um registro válido
- **WHEN** o operador preenche o formulário e salva
- **THEN** o registro é gravado em `setor` e a lista o exibe

### Requirement: Editar Setors
O sistema SHALL permitir editar um registro existente de Setors em `/setors/[id]/edit`, com o formulário pré-preenchido.

#### Scenario: Alterar um registro
- **WHEN** o operador abre um registro da lista, altera um campo e salva
- **THEN** o registro é atualizado e a lista reflete a alteração

### Requirement: Excluir Setors
O sistema SHALL permitir excluir um registro de Setors após confirmação explícita.

#### Scenario: Excluir com confirmação
- **GIVEN** um registro aberto para edição
- **WHEN** o operador aciona *Excluir* e confirma
- **THEN** o registro é removido de `setor` e a lista não o exibe
- **AND** cancelar a confirmação não altera nada

### Requirement: Condition: Setor.itemindex = 1
O sistema SHALL aplicar a regra `RK-cff831454218`: Condition: Setor.itemindex = 1 (origem: `URelDoctos.pas:112`)

#### Scenario: Regra aplicada
- **WHEN** `itemindex` igual a `1`
- **THEN** o sistema responde com "Condition: Setor.itemindex = 1"
- **AND** **NEEDS REVIEW** — regra ambígua no fonte; ver `design.md` § Open Questions

### Requirement: Campos obrigatórios de Setors
O sistema SHALL rejeitar a gravação de Setors sem os campos obrigatórios: `idSetor`.

#### Scenario: Salvar sem um campo obrigatório
- **WHEN** o operador salva com `idSetor` vazio
- **THEN** o formulário mostra erro inline no campo e nada é gravado
- **AND** a API responde `400` com a mensagem do campo

