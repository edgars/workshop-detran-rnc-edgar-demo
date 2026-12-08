# Gestão de Portadors

## Why

O sistema legado mantém Portadors na tela "Portadors" sobre a tabela `portador` (10 campo(s)). A aplicação
moderna precisa preservar esse cadastro — listar, criar, editar e excluir — com as regras de
negócio que o legado aplica, citadas pela chave `RK-…`.

## What Changes

- Rotas `/portadors`, `/portadors/new`, `/portadors/[id]/edit` e API `/api/portadors`.
- 6 requirement(s) de negócio do legado.
- 0 lookup(s) para outras entidades.

## Capabilities

### New Capabilities

- `portadors`: cadastro de Portadors: lista, formulários, exclusão e regras de negócio

### Modified Capabilities

_none_

## Impact

- Tabela `portador` (migração própria).
- API `/api/portadors` e páginas de lista/formulário.
- Depende da change de fundação.

## Fora de escopo — comportamentos legados a confirmar

Rotinas do legado ligadas a esta entidade (impressões, conexões, diálogos). Não são
requirements: confirme com o produto antes de portar.

- `RK-66567d9ed1d6` Procedure: Tdmd.QEdPortadorAfterInsert
