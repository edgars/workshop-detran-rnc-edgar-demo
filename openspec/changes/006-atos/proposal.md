# Gestão de Atos

## Why

O sistema legado mantém Atos na tela "Atos" sobre a tabela `ato` (2 campo(s)). A aplicação
moderna precisa preservar esse cadastro — listar, criar, editar e excluir — com as regras de
negócio que o legado aplica, citadas pela chave `RK-…`.

## What Changes

- Rotas `/atos`, `/atos/new`, `/atos/[id]/edit` e API `/api/atos`.
- 16 requirement(s) de negócio do legado, 9 marcado(s) **NEEDS REVIEW**.
- 0 lookup(s) para outras entidades.

## Capabilities

### New Capabilities

- `atos`: cadastro de Atos: lista, formulários, exclusão e regras de negócio

### Modified Capabilities

_none_

## Impact

- Tabela `ato` (migração própria).
- API `/api/atos` e páginas de lista/formulário.
- Depende da change de fundação.

## Fora de escopo — comportamentos legados a confirmar

Rotinas do legado ligadas a esta entidade (impressões, conexões, diálogos). Não são
requirements: confirme com o produto antes de portar.

- `RK-4e13e3e6dce5` Procedure: TFMovProcessos2.HabDet
- `RK-9fa01d7ee52a` Procedure: TFMovProcessos2.BtHelpAtoClick
- `RK-1ab967e7dced` Procedure: TFCadAto.TrocaPaginas
