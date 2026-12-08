# Gestão de Processos

## Why

O sistema legado mantém Processos na tela "Processos" sobre a tabela `processo` (24 campo(s)). A aplicação
moderna precisa preservar esse cadastro — listar, criar, editar e excluir — com as regras de
negócio que o legado aplica, citadas pela chave `RK-…`.

## What Changes

- Rotas `/processos`, `/processos/new`, `/processos/[id]/edit` e API `/api/processos`.
- 62 requirement(s) de negócio do legado, 14 marcado(s) **NEEDS REVIEW**.
- 5 lookup(s) para outras entidades.

## Capabilities

### New Capabilities

- `processos`: cadastro de Processos: lista, formulários, exclusão e regras de negócio

### Modified Capabilities

_none_

## Impact

- Tabela `processo` (migração própria).
- API `/api/processos` e páginas de lista/formulário.
- Depende da change de fundação.
- 1 campo(s) de tela sem coluna de origem rastreada — ver `design.md` § Open Questions.

## Fora de escopo — comportamentos legados a confirmar

Rotinas do legado ligadas a esta entidade (impressões, conexões, diálogos). Não são
requirements: confirme com o produto antes de portar.

- `RK-28eb2a6d54de` Procedure: TForm1.Button1Click
- `RK-79f17a82699e` Procedure: TFMain.Entrada2Click
- `RK-389cddbde226` Procedure: TFMain.EstornodeProcessos1Click
- `RK-aa1f53ff4429` Procedure: TFMain.ReemissodeGuiadeSaida1Click
- `RK-444c2df2c0e0` Procedure: TFConfirmaRecebimento.BtConfirmaClick
- `RK-162ea5c6c6d1` Procedure: TFConfirmaRecebimento.TimerTimer
- `RK-a2b579aea064` Não há processos transferidos por seu portador sem confirmação !!!!!!
- `RK-d41ee5d62866` Procedure: TFMovProcessos2.HabCab
- `RK-9a1d3e2e056a` Procedure: TFMovProcessos2.FormShow
- `RK-040706d4d41c` Procedure: TFMovProcessos2.UltimoCampoDoCabecalho
- `RK-94e09ab46927` Procedure: TFMovProcessos2.BtConfirmaClick
- `RK-ceaaf6f81762` Procedure: TFMovProcessos2.BtHelpSetorClick
- `RK-3cecdb09d5f2` Procedure: TFMovProcessos.BtIncluirClick
- `RK-ab54b49f0675` Procedure: TFMovProcessos.BtAlteraClick
- `RK-085b400a87f5` Procedure: TFMudaPort2.FormShow
- `RK-e1466b746f4f` Procedure: TFMudaPort2.BtGravarClick
- `RK-902a25f06a68` Procedure: Tdmd.QEdProcessoAfterInsert
- `RK-3275d56503f1` Procedure: Tdmd.QEdMovVeiculoAfterInsert
- `RK-a232fe88a147` Procedure: TFAnalise.BtGravarClick
- `RK-2ccef9bc6fe7` Procedure: TFAnalise.ReorganizaAnalise
- `RK-16599dc12f11` Procedure: Faz3
- `RK-e3de77776430` Procedure: Faz4
- `RK-480bc72f4033` Procedure: Faz5
- `RK-1018bb8785d6` Procedure: TFMudaPortador.BtConfirmaClick
