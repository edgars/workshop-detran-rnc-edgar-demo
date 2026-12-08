# Gestão de Setors

## Why

O sistema legado mantém Setors na tela "Setors" sobre a tabela `setor` (2 campo(s)). A aplicação
moderna precisa preservar esse cadastro — listar, criar, editar e excluir — com as regras de
negócio que o legado aplica, citadas pela chave `RK-…`.

## What Changes

- Rotas `/setors`, `/setors/new`, `/setors/[id]/edit` e API `/api/setors`.
- 1 requirement(s) de negócio do legado, 1 marcado(s) **NEEDS REVIEW**.
- 0 lookup(s) para outras entidades.

## Capabilities

### New Capabilities

- `setors`: cadastro de Setors: lista, formulários, exclusão e regras de negócio

### Modified Capabilities

_none_

## Impact

- Tabela `setor` (migração própria).
- API `/api/setors` e páginas de lista/formulário.
- Depende da change de fundação.
