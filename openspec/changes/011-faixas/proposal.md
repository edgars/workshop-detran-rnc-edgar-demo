# Gestão de Faixas

## Why

O sistema legado mantém Faixas na tela "Faixas" sobre a tabela `faixa` (3 campo(s)). A aplicação
moderna precisa preservar esse cadastro — listar, criar, editar e excluir — com as regras de
negócio que o legado aplica, citadas pela chave `RK-…`.

## What Changes

- Rotas `/faixas`, `/faixas/new`, `/faixas/[id]/edit` e API `/api/faixas`.
- 4 requirement(s) de negócio do legado.
- 0 lookup(s) para outras entidades.

## Capabilities

### New Capabilities

- `faixas`: cadastro de Faixas: lista, formulários, exclusão e regras de negócio

### Modified Capabilities

_none_

## Impact

- Tabela `faixa` (migração própria).
- API `/api/faixas` e páginas de lista/formulário.
- Depende da change de fundação.

## Fora de escopo — comportamentos legados a confirmar

Rotinas do legado ligadas a esta entidade (impressões, conexões, diálogos). Não são
requirements: confirme com o produto antes de portar.

- `RK-52d4a6a98d71` Procedure: TFCadLiberacao.TrocaPaginas
- `RK-7cc56de49d2a` Procedure: TFCadLiberacao.BtIncluirClick
- `RK-f5d987b5ca30` Procedure: TFCadLiberacao.BtAlterarClick
- `RK-db3c38362805` Faixa muito extensa, usar no máximo 1000 laudos !!
- `RK-dc067e7dce3c` Não há laudos não utilizados nesta faixa!!!
