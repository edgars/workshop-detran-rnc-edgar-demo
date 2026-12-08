# Gestão de Doctos

## Why

O sistema legado mantém Doctos na tela "Doctos" sobre a tabela `doctos` (7 campo(s)). A aplicação
moderna precisa preservar esse cadastro — listar, criar, editar e excluir — com as regras de
negócio que o legado aplica, citadas pela chave `RK-…`.

## What Changes

- Rotas `/doctos`, `/doctos/new`, `/doctos/[id]/edit` e API `/api/doctos`.
- 24 requirement(s) de negócio do legado, 21 marcado(s) **NEEDS REVIEW**.
- 1 lookup(s) para outras entidades.

## Capabilities

### New Capabilities

- `doctos`: cadastro de Doctos: lista, formulários, exclusão e regras de negócio

### Modified Capabilities

_none_

## Impact

- Tabela `doctos` (migração própria).
- API `/api/doctos` e páginas de lista/formulário.
- Depende da change de fundação.

## Fora de escopo — comportamentos legados a confirmar

Rotinas do legado ligadas a esta entidade (impressões, conexões, diálogos). Não são
requirements: confirme com o produto antes de portar.

- `RK-e141d1a4628b` Procedure: TFCadDocumentos.TrocaPaginas
- `RK-3246c660996e` Procedure: TFCadDocumentos.BtAlterarClick
- `RK-d016769af4a8` Procedure: TFCadDocumentos.BtExcluirClick
- `RK-b2200a30f2e1` Procedure: TFCadDocumentos.BtRespostaClick
- `RK-d53087acf8da` Procedure: Tdmd.CancelaProcessoChaveBD
- `RK-d1118df67fff` Procedure: Tdmd.QEdDoctosAfterInsert
- `RK-eb5091f10777` Procedure: Tdmd.QEdMovVTAfterInsert
- `RK-b6fc5c187a69` Procedure: TFVistoriaEmTransito.BtGravarClick
