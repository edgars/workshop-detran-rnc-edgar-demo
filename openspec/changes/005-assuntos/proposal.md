# Gestão de Assuntos

## Why

O sistema legado mantém Assuntos na tela "Assuntos" sobre a tabela `assunto` (2 campo(s)). A aplicação
moderna precisa preservar esse cadastro — listar, criar, editar e excluir — com as regras de
negócio que o legado aplica, citadas pela chave `RK-…`.

## What Changes

- Rotas `/assuntos`, `/assuntos/new`, `/assuntos/[id]/edit` e API `/api/assuntos`.
- 5 requirement(s) de negócio do legado.
- 0 lookup(s) para outras entidades.

## Capabilities

### New Capabilities

- `assuntos`: cadastro de Assuntos: lista, formulários, exclusão e regras de negócio

### Modified Capabilities

_none_

## Impact

- Tabela `assunto` (migração própria).
- API `/api/assuntos` e páginas de lista/formulário.
- Depende da change de fundação.
