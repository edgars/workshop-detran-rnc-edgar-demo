# Gestão de Acessos

## Why

O sistema legado mantém Acessos na tela "Acessos" sobre a tabela `acesso` (7 campo(s)). A aplicação
moderna precisa preservar esse cadastro — listar, criar, editar e excluir — com as regras de
negócio que o legado aplica, citadas pela chave `RK-…`.

## What Changes

- Rotas `/acessos`, `/acessos/new`, `/acessos/[id]/edit` e API `/api/acessos`.
- 10 requirement(s) de negócio do legado.
- 0 lookup(s) para outras entidades.

## Capabilities

### New Capabilities

- `acessos`: cadastro de Acessos: lista, formulários, exclusão e regras de negócio

### Modified Capabilities

_none_

## Impact

- Tabela `acesso` (migração própria).
- API `/api/acessos` e páginas de lista/formulário.
- Depende da change de fundação.

## Fora de escopo — comportamentos legados a confirmar

Rotinas do legado ligadas a esta entidade (impressões, conexões, diálogos). Não são
requirements: confirme com o produto antes de portar.

- `RK-97b3d560b872` Procedure: Tdmd.QEdAcessoAfterInsert
