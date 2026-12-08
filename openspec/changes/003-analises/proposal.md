# Gestão de Analises

## Why

O sistema legado mantém Analises na tela "Análises" sobre a tabela `analise` (3 campo(s)). A aplicação
moderna precisa preservar esse cadastro — listar, criar, editar e excluir — com as regras de
negócio que o legado aplica, citadas pela chave `RK-…`.

## What Changes

- Rotas `/analises`, `/analises/new`, `/analises/[id]/edit` e API `/api/analises`.
- 9 requirement(s) de negócio do legado, 2 marcado(s) **NEEDS REVIEW**.
- 0 lookup(s) para outras entidades.

## Capabilities

### New Capabilities

- `analises`: cadastro de Analises: lista, formulários, exclusão e regras de negócio

### Modified Capabilities

_none_

## Impact

- Tabela `analise` (migração própria).
- API `/api/analises` e páginas de lista/formulário.
- Depende da change de fundação.

## Fora de escopo — comportamentos legados a confirmar

Rotinas do legado ligadas a esta entidade (impressões, conexões, diálogos). Não são
requirements: confirme com o produto antes de portar.

- `RK-98d37d7221e0` Procedure: TFCadAnalise.TrocaPaginas
- `RK-b8b0d463d668` Procedure: TFCadAnalise.BtAlterarClick
- `RK-7128fe8b6caa` Procedure: Tdmd.QEdAnaliseAfterInsert
