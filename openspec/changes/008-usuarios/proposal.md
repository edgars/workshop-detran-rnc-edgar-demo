# Gestão de Usuarios

## Why

O sistema legado mantém Usuarios na tela "Usuários" sobre a tabela `usuario` (7 campo(s)). A aplicação
moderna precisa preservar esse cadastro — listar, criar, editar e excluir — com as regras de
negócio que o legado aplica, citadas pela chave `RK-…`.

## What Changes

- Rotas `/usuarios`, `/usuarios/new`, `/usuarios/[id]/edit` e API `/api/usuarios`.
- 2 requirement(s) de negócio do legado.
- 3 lookup(s) para outras entidades.

## Capabilities

### New Capabilities

- `usuarios`: cadastro de Usuarios: lista, formulários, exclusão e regras de negócio

### Modified Capabilities

_none_

## Impact

- Tabela `usuario` (migração própria).
- API `/api/usuarios` e páginas de lista/formulário.
- Depende da change de fundação.

## Fora de escopo — comportamentos legados a confirmar

Rotinas do legado ligadas a esta entidade (impressões, conexões, diálogos). Não são
requirements: confirme com o produto antes de portar.

- `RK-276f7270c4de` Procedure: Tdmd.QEdUsrAfterInsert
- `RK-15edb3335856` Procedure: TFCadUsr.BtAlterarClick
- `RK-bf0ea8062cd1` Procedure: TFCadUsr.SpeedButton1Click
- `RK-776a3c696c39` Procedure: TFCadUsr.SpeedButton2Click
