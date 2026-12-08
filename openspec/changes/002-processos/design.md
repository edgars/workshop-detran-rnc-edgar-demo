# Design

## Context

Campos da tela legada, na ordem em que devem ser renderizados. A coluna *Componente* usa os nomes
genéricos mapeados para shadcn/ui no design da fundação.

| Campo | Rótulo | Componente | Máscara | Comportamento | Obrigatório | Coluna da lista |
|---|---|---|---|---|---|---|
| numeroprocesso | Númeroprocesso | input | — | — | não | não |
| idprocesso | Idprocesso | input | — | — | sim | não |
| setororigem | Setororigem | lookup | — | — | não | sim |
| idassunto | Idassunto | lookup | — | — | não | sim |
| numguiaentrada | Numguiaentrada | input | — | — | não | não |
| requerente | Requerente | input | — | — | não | não |
| telrequerente | Telrequerente | input | `(##) ####-####` | input mascarado | não | não |
| horaentrada | Horaentrada | input | — | — | não | não |
| analise | Análise | input | — | — | não | não |
| analista | Analista | lookup | — | — | não | não |
| portadoratual | Portadoratual | lookup | — | — | não | não |
| numguiasaida | Numguiasaida | input | — | — | não | não |
| setordestino | Setordestino | lookup | — | — | não | sim |
| tipodocto | Tipodocto | input | — | — | não | não |
| numdocto | Numdocto | input | `(##) ####-####` | input mascarado | não | não |
| apensos | Apensos | input | — | — | não | não |
| dataconclusao | Dataconclusão | date | — | — | não | não |
| datainicio | Datainício | date | — | — | não | não |
| dataentrada | Dataentrada | date | — | — | não | não |
| dataanalise | Dataanálise | date | — | — | não | não |
| datasaida | Datasaída | date | — | — | não | não |
| tipoprocesso | Tipoprocesso | select | — | — | não | não |
| obs | Obs | textarea | — | — | não | não |
| obsconclusao | Obsconclusão | textarea | — | — | não | não |

## Goals / Non-Goals

**Goals:**
- Reproduzir o cadastro do legado sem inventar campo, tela ou regra.
- Cada `RK-…` aplicada em um ponto único e comentado do código.

**Non-Goals:**
- Migrar dados do legado.
- Funcionalidades que o legado não tinha.

## Decisions

- **Onde cada regra vale** — `RK-1718e1c13312`, `RK-d9b5fccba10f`, `RK-abd789c055df`, `RK-e5af6712ad0e`, `RK-1b358abd7a85`, `RK-483966a90b5c`, `RK-db4547b7c36d`, `RK-eb81a598f311`, `RK-c49caa3348b6`, `RK-234c54e9396b`, `RK-6fa7504acb1a`, `RK-5120dd85ee56`, `RK-cf0737cd56d6`, `RK-597be89fd4eb`, `RK-97042e4ce313`, `RK-11f61efbecbe`, `RK-e989b8fd7e0f`, `RK-322dc33e1724`, `RK-f53280368985`, `RK-fd2fe9100eae`, `RK-0277d8ec3e05`, `RK-f453b6dedea3`, `RK-ba6b11e5f6a0`, `RK-6fe35b87f516`, `RK-ed3695038ebe`, `RK-dc027add86c9`, `RK-6a0cd4ffaf45`, `RK-8c0dfc3f32d7`, `RK-004b0326b108`, `RK-042899b965a3`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-01c8eaeb62b4`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-6323caba4ee5`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-4391dfa8f2cf`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-f5f46ce9a26f`, `RK-20ba2988a4f2`, `RK-68c2cdd769c4`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-6615f3905bfc`, `RK-46d25d33ea59`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-6aa5bb106501`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-924b057b8bfa`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-41abab61c3e9`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-69235e7353bc`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-d9657f94b2f0`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-580ed7e78816`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-dd66af13bea7`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-a923d765ce0a`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-0d238d92dadf`, `RK-1d3d8e1c9bfa`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-75492cfa899c`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-5311b1499c67`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-06877e43b716`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-116fcbf36873`, `RK-db6a51a97c2f`, `RK-c7a07338025a`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-b095a200133b`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-ed8f354c8d25`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-7c88e36dc886`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-16cf0a93c838`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-2d14e95bc7db`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-69c4fe232d6b`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-93ec850bf3cc`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-06f253ae5de0`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-2e95fe4ed4ea`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-3e2aefc921b6`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-673d99e8fd55`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-26a6999eeb20`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-3ec1601b3313`, `RK-845d98ec12cd`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-38aca1bb6b19`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-b83d39c44f1c`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-e40507bec882`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-36da0ddd44bf`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-5f3eb45edf94`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-eca1ec6505fe`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-1639cea3c0b2`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-ced57bb0693a`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-cd942b6f3b8b`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-dd7cb8f50e43`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-3d9da636a088`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-c9037bd32dc7`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-10e25a7fd30b`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-b93c3f0e556a`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-225debd4630a`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-aad1087966dd`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-04f104a2ca55`, `RK-d40b26403801`, `RK-1090deb73bd6`, `RK-cc189e8a27a3`, `RK-afdbe6e23d7e`, `RK-6b1c5f52de44`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-302e1dd54579`, `RK-34f87a937019`, `RK-1ddd9ca726c5`, `RK-0fa7836d82b4`, `RK-384651d9944d`, `RK-956fb15063c7`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-c0b18ea0addd`, `RK-dbd8b5f7923d`, `RK-98caf3a0acd7`, `RK-5dc89cd7e148`, `RK-764daa7399c1`, `RK-f29125d56f43`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-d74678b69bb6`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-0e563273104a`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-cd684ff72a66`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-efc154b87d61`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-03fba233892d`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-f105885b5c98`, `RK-6ad1ee3f7772`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-57bfe4c1fc26`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-e1c33cc4eaeb`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-a97d2ab85f95`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-b1d7663d3ae7`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-d8cc0103170d`: a definir — ler a regra antes de escolher a camada
- **`idassunto` é um lookup de Assunto** — select carregado de `/api/assuntos`; grava o id do registro escolhido.
- **`setororigem` é um lookup de Setor** — select carregado de `/api/setor`; grava o id do registro escolhido.
- **`analista` é um lookup de Portador** — select carregado de `/api/portadors`; grava o id do registro escolhido.
- **`portadoratual` é um lookup de Portador** — select carregado de `/api/portadors`; grava o id do registro escolhido.
- **`setordestino` é um lookup de Setor** — select carregado de `/api/setor`; grava o id do registro escolhido.
- **Validação dupla** — campos obrigatórios validados no formulário e na API; a API é a última palavra.

## Evidência do legado

Condições que o gerador não conseguiu expressar em linguagem de domínio. São evidência para quem implementa, não comportamento a reproduzir; o cenário usa o gatilho genérico.

- `RK-01c8eaeb62b4` — origem (origem: `UMenuPrincipal.pas:760`); condição legada: `(dmd.iddosetor <> '02') and (QMuda.fieldbyname('TIPOPROCESSO').ASString = 'E') and ((QMuda.fieldbyname('DATACONCLUSAO').isnull)) and ((tipoport = 'EXP') or…`
- `RK-6323caba4ee5` — origem (origem: `UMenuPrincipal.pas:767`); condição legada: `(dmd.iddosetor <> '02') and (QMuda.fieldbyname('TIPOPROCESSO').ASString = 'A') and ((QMuda.fieldbyname('DATAANALISE').isnull)) and ((tipoport = 'EXP') or…`
- `RK-4391dfa8f2cf` — origem (origem: `UMenuPrincipal.pas:795`); condição legada: `FSenha.ConfirmaSenha('SAÍDA DE PROCESSOS DE EMPLACAMENTO', 'ACE')`
- `RK-f5f46ce9a26f`, `RK-20ba2988a4f2`, `RK-68c2cdd769c4` — origem (origem: `UMenuPrincipal.pas:809`); condição legada: `sn(setoraux + ' É o setor de origem dos processos ?')`
- `RK-6615f3905bfc`, `RK-46d25d33ea59` — origem (origem: `UMenuPrincipal.pas:865`); condição legada: `FSenha.ConfirmaSenha('SAÍDA DE PROCESSOS ADMINISTRATIVOS', 'ACE')`
- `RK-6aa5bb106501` — origem (origem: `UMenuPrincipal.pas:938`); condição legada: `FSenha.ConfirmaSenha('MANUTENÇÃO DE PROCESSOS', 'ACE')`
- `RK-924b057b8bfa` — origem (origem: `UMenuPrincipal.pas:961`); condição legada: `FSenha.ConfirmaSenha('ENTRADA DE PROCESSOS', 'ACE')`
- `RK-41abab61c3e9` — origem (origem: `UMenuPrincipal.pas:1093`); condição legada: `fieldbyname('PORTADORATUAL').AsString = 'DST'`
- `RK-69235e7353bc` — origem (origem: `UMenuPrincipal.pas:1220`); condição legada: `FSenha.ConfirmaSenha('RELATORIO DE PROCESSOS POR ATO', 'ACE')`
- `RK-d9657f94b2f0` — origem (origem: `UMenuPrincipal.pas:1279`); condição legada: `FSenha.ConfirmaSenha('RELATORIO DE TEMPO MEDIO DE PROCESSO', 'ACE')`
- `RK-580ed7e78816` — origem (origem: `UMenuPrincipal.pas:1285`); condição legada: `sn('Deseja imprimir todos os tipos de processos ?')`
- `RK-dd66af13bea7` — origem (origem: `UMenuPrincipal.pas:1490`); condição legada: `FSenha.ConfirmaSenha('RELATORIO DE PROCESSOS SEM TRANSFERENCIA', 'ACE')`
- `RK-a923d765ce0a` — origem (origem: `UMenuPrincipal.pas:1541`); condição legada: `FSenha.ConfirmaSenha('RELATORIO DE PROCESSOS POR GUIA', 'ACE')`
- `RK-0d238d92dadf`, `RK-1d3d8e1c9bfa` — origem (origem: `UMenuPrincipal.pas:1589`); condição legada: `FSenha.ConfirmaSenha('RELATORIO DE ESTATISTICA DE ENTRADA DE PROCESSOS', 'ACE')`
- `RK-75492cfa899c` — origem (origem: `UMenuPrincipal.pas:1977`); condição legada: `InputQuery('Confirmar Recebimento de Processos', 'Informar o Portador:', portadorrec)`
- `RK-5311b1499c67` — origem (origem: `UMenuPrincipal.pas:1993`); condição legada: `InputQuery('Cancelar envio de Processos', 'Informar o Portador:', portadorrec)`
- `RK-06877e43b716` — origem (origem: `UConfirmaRecebimento.pas:197`); condição legada: `((idportador <> 'EXPD') and (datatrans > QMuda.fieldbyname('DATA').AsDateTime + 3)) or ((idportador = 'EXPD') and (datatrans >…`
- `RK-116fcbf36873`, `RK-db6a51a97c2f`, `RK-c7a07338025a` — origem (origem: `UEmiteGuiaSaida2.pas:119`); condição legada: `procant = Qry.fieldbyname('IDPROCESSO').AsString`
- `RK-b095a200133b` — origem (origem: `UMovProcessos2.pas:264`); condição legada: `(fieldbyname('PORTADORATUAL').AsString <> EXPED) and (fieldbyname('PORTADORATUAL').AsString <> 'EXPDS') and (fieldbyname('IDASSUNTO').AsString <> 'AP') and…`
- `RK-ed8f354c8d25` — origem (origem: `UMovProcessos2.pas:268`); condição legada: `(fieldbyname('PORTADORATUAL').AsString <> EXPED) and (dmd.IDDOSETOR <> '00') and (fieldbyname('IDASSUNTO').AsString <> 'AP')`
- `RK-7c88e36dc886` — origem (origem: `UMovProcessos2.pas:275`); condição legada: `(fieldbyname('TIPOPROCESSO').AsString = 'A') and (fieldbyname('DATAANALISE').ISNULL) and (dmd.codigousuario <> 1)`
- `RK-16cf0a93c838` — origem (origem: `UMovProcessos2.pas:287`); condição legada: `fieldbyname('SETORDESTINO').isnull`
- `RK-2d14e95bc7db` — origem (origem: `UMovProcessos2.pas:343`); condição legada: `Sn('Deseja Abandonar este Processo ?')`
- `RK-69c4fe232d6b` — origem (origem: `UMovProcessos2.pas:545`); condição legada: `Change handler on EditAnalise`
- `RK-93ec850bf3cc` — origem (origem: `UMovProcessos2.pas:643`); condição legada: `Change handler on EditObsConclusao`
- `RK-06f253ae5de0` — origem (origem: `UMovProcessos2.pas:680`); condição legada: `Exit handler on EditSetorDestino`
- `RK-2e95fe4ed4ea` — origem (origem: `UMovProcessos2.pas:686`); condição legada: `Change handler on EditGuiaSaida`
- `RK-3e2aefc921b6` — origem (origem: `UMovProcessos.pas:206`); condição legada: `sn('Processo não existe ou já saiu do setor há mais de um ano, deseja pesquisar no histórico !!!')`
- `RK-673d99e8fd55` — origem (origem: `UMovProcessos.pas:329`); condição legada: `(dmd.QEdProcesso.fieldbyname('TIPOPROCESSO').Asstring = 'D') and (param = true)`
- `RK-26a6999eeb20` — origem (origem: `UMovProcessos.pas:1099`); condição legada: `FSenha.ConfirmaSenha('MANUTENÇÃO DE PROCESSOS', 'ALT')`
- `RK-3ec1601b3313`, `RK-845d98ec12cd` — origem (origem: `UMovProcessos.pas:1122`); condição legada: `FSenha.ConfirmaSenha('MANUTENÇÃO DE PROCESSOS', 'EXC')`
- `RK-38aca1bb6b19` — origem (origem: `UMovProcessos.pas:1313`); condição legada: `InputQuery('Pesquisa por Numero de Processo', 'Numero :', Str)`
- `RK-b83d39c44f1c` — origem (origem: `UMovProcessos.pas:1613`); condição legada: `Exit handler on EditNumeroProcesso`
- `RK-e40507bec882` — origem (origem: `UMovProcessos.pas:1617`); condição legada: `estouincluindo and (Trim(EditNumeroProcesso) <> '') And (Dmd.QEdProcesso.State in [dsedit, dsinsert])`
- `RK-36da0ddd44bf` — origem (origem: `UMovProcessos.pas:1629`); condição legada: `sn('Este número de processo já existe deseja puxar os dados ?')`
- `RK-5f3eb45edf94` — origem (origem: `UMovProcessos.pas:1651`); condição legada: `Exit handler on TipoProcesso`
- `RK-eca1ec6505fe` — origem (origem: `UMovProcessos.pas:1801`); condição legada: `Exit handler on EditRequerente`
- `RK-1639cea3c0b2` — origem (origem: `UMovProcessos.pas:1851`); condição legada: `InputQuery('Pesquisa por Tipo de Processo', 'Tipo :', Str)`
- `RK-dd7cb8f50e43` — origem (origem: `UMudaPort2.pas:80`); condição legada: `(dmd.iddosetor <> '02') and (dmd.QEdProcesso.fieldbyname('DATACONCLUSAO').isnull) and (dmd.QEdProcesso.fieldbyname('TIPOPROCESSO').ASString = 'E') and…`
- `RK-3d9da636a088` — origem (origem: `UMudaPort2.pas:89`); condição legada: `(dmd.iddosetor <> '02') and (dmd.QEdProcesso.fieldbyname('DATAANALISE').isnull) and (dmd.QEdProcesso.fieldbyname('TIPOPROCESSO').ASString = 'A') and ((TIPOPORT…`
- `RK-c9037bd32dc7` — origem (origem: `UMudaPort2.pas:126`); condição legada: `(dmd.QEdProcesso.fieldbyname('PORTADORATUAL').asstring = editportador)`
- `RK-10e25a7fd30b` — origem (origem: `UMudaPort2.pas:131`); condição legada: `(dmd.QEdProcesso.fieldbyname('PORTDST').asstring = editportador)`
- `RK-b93c3f0e556a` — origem (origem: `UMudaPort2.pas:173`); condição legada: `Exit handler on EditCodigo`
- `RK-225debd4630a` — origem (origem: `UMudaPort2.pas:201`); condição legada: `(fieldbyname('PORTADORATUAL').asstring = dmd.portadorusuario) or (dmd.codigousuario = 1) or (dmd.codigousuario = 5024) or (dmd.codigousuario = 5004) or…`
- `RK-aad1087966dd` — origem (origem: `UMudaPort2.pas:212`); condição legada: `((fieldbyname('PORTADORATUAL').asstring <> 'DST') and ((fieldbyname('PORTADORATUAL').asstring <> 'NID') or (dmd.tipoportadorusuario = 'SVG'))) or…`
- `RK-04f104a2ca55`, `RK-d40b26403801`, `RK-1090deb73bd6`, `RK-cc189e8a27a3`, `RK-afdbe6e23d7e`, `RK-6b1c5f52de44` — origem (origem: `URelEstatisticaMovPortador.pas:92`); condição legada: `Q1.fieldbyname('TIPOPROCESSO').AsString = 'A'`
- `RK-302e1dd54579`, `RK-34f87a937019`, `RK-1ddd9ca726c5`, `RK-0fa7836d82b4`, `RK-384651d9944d`, `RK-956fb15063c7` — origem (origem: `URelEstatisticaMovPortador.pas:94`); condição legada: `Q1.fieldbyname('TIPOPROCESSO').AsString = 'E'`
- `RK-c0b18ea0addd`, `RK-dbd8b5f7923d`, `RK-98caf3a0acd7`, `RK-5dc89cd7e148`, `RK-764daa7399c1`, `RK-f29125d56f43` — origem (origem: `URelEstatisticaMovPortador.pas:96`); condição legada: `Q1.fieldbyname('TIPOPROCESSO').AsString = 'D'`
- `RK-d74678b69bb6` — origem (origem: `UAnalise.pas:130`); condição legada: `Exit handler on EditCodigo`
- `RK-0e563273104a` — origem (origem: `UAnalise.pas:142`); condição legada: `(fieldbyname('PORTADORATUAL').asstring = dmd.portadorusuario) or (dmd.codigousuario = 1) or (dmd.tipoportadorusuario = 'SVG') or (dmd.tipoportadorusuario =…`
- `RK-cd684ff72a66` — origem (origem: `UAnalise.pas:146`); condição legada: `(fieldbyname('PORTADORATUAL').asstring <> 'DST') or (dmd.codigousuario = 1)`
- `RK-efc154b87d61` — origem (origem: `UAnalise.pas:148`); condição legada: `(fieldbyname('PORTADORATUAL').asstring <> dmd.portadorusuario) and (fieldbyname('PORTADORATUAL').asstring <> dmd.tipoportadorusuario) and (dmd.codigousuario <>…`
- `RK-03fba233892d` — origem (origem: `UBM.pas:204`); condição legada: `proc <> q.fieldbyname('IDPROCESSO').asstring`
- `RK-f105885b5c98`, `RK-6ad1ee3f7772` — origem (origem: `URelEstatisticaEntrada.pas:96`); condição legada: `Q1.fieldbyname('TIPOPROCESSO').AsString = 'O'`
- `RK-57bfe4c1fc26` — origem (origem: `URelEstatisticaSaida.pas:211`); condição legada: `COPY(Q1.fieldbyname('DATASAIDA').AsString, 1, 10) <> copy(DATASAIDAANT, 1, 10)`
- `RK-e1c33cc4eaeb` — origem (origem: `UVistoriaEmTransito.pas:187`); condição legada: `(fieldbyname('PORTADORATUAL').asstring = 'DST')`
- `RK-a97d2ab85f95` — origem (origem: `UMudaPortador.pas:70`); condição legada: `SaidaEmplacamento or ((not SaidaAdministrativo) and ((portorg = 'DAD') or (portorg = 'SERV') OR (portdst = 'SERV') OR (portorg = 'DIF') OR (portorg = 'ACS1')…`
- `RK-b1d7663d3ae7` — origem (origem: `UMudaPortador.pas:117`); condição legada: `(not SaidaEmplacamento) and (not SaidaAdministrativo) and ((portorg = 'DAD') or (portorg = 'DIF') OR (portorg = 'ACS1') OR (portdst = 'DAD') OR (portorg =…`
- `RK-d8cc0103170d` — origem (origem: `UMudaPortador.pas:194`); condição legada: `((portorg = 'DAD') or (portorg = 'DIF') OR (portorg = 'ACS1') OR (portdst = 'DAD') OR (portorg = 'SERV') OR (portdst = 'SERV') OR (portdst = 'DIF') or (portdst…`

## Risks / Trade-offs

- [Regra ambígua implementada errado] → cada NEEDS REVIEW leva `// TODO(review): RK-…`; QA confere pelo MCP.
- [Coluna inventada para campo a confirmar] → sem origem confirmada, o campo não vira coluna.

## Open Questions

- **NEEDS REVIEW** `RK-f5f46ce9a26f`, `RK-20ba2988a4f2`, `RK-68c2cdd769c4` — Condition: sn(setoraux + ' É o setor de origem dos processos ?')
- **NEEDS REVIEW** `RK-580ed7e78816` — Condition: sn('Deseja imprimir todos os tipos de processos ?')
- **NEEDS REVIEW** `RK-75492cfa899c` — Condition: InputQuery('Confirmar Recebimento de Processos', 'Informar o Portador:', portadorrec)
- **NEEDS REVIEW** `RK-5311b1499c67` — Condition: InputQuery('Cancelar envio de Processos', 'Informar o Portador:', portadorrec)
- **NEEDS REVIEW** `RK-06877e43b716` — Condition: ((idportador <> 'EXPD') and (datatrans > QMuda.fieldbyname('DATA').AsDateTime + 3)) or ((idportador = 'EXPD') and (datatrans > QMuda.fieldbyname('DATA').AsDateTime + 5))
- **NEEDS REVIEW** `RK-116fcbf36873`, `RK-db6a51a97c2f`, `RK-c7a07338025a` — Condition: procant = Qry.fieldbyname('IDPROCESSO').AsString
- **NEEDS REVIEW** `RK-b095a200133b` — Condition: (fieldbyname('PORTADORATUAL').AsString <> EXPED) and (fieldbyname('PORTADORATUAL').AsString <> 'EXPDS') and (fieldbyname('IDASSUNTO').AsString <> 'AP') and (dmd.IDDOSETOR <> '02')
- **NEEDS REVIEW** `RK-ed8f354c8d25` — Condition: (fieldbyname('PORTADORATUAL').AsString <> EXPED) and (dmd.IDDOSETOR <> '00') and (fieldbyname('IDASSUNTO').AsString <> 'AP')
- **NEEDS REVIEW** `RK-2d14e95bc7db` — Condition: Sn('Deseja Abandonar este Processo ?')
- **NEEDS REVIEW** `RK-3e2aefc921b6` — Condition: sn('Processo não existe ou já saiu do setor há mais de um ano, deseja pesquisar no histórico !!!')
- **NEEDS REVIEW** `RK-38aca1bb6b19` — Condition: InputQuery('Pesquisa por Numero de Processo', 'Numero :', Str)
- **NEEDS REVIEW** `RK-36da0ddd44bf` — Condition: sn('Este número de processo já existe deseja puxar os dados ?')
- **NEEDS REVIEW** `RK-1639cea3c0b2` — Condition: InputQuery('Pesquisa por Tipo de Processo', 'Tipo :', Str)
- **NEEDS REVIEW** `RK-03fba233892d` — Condition: proc <> q.fieldbyname('IDPROCESSO').asstring
- **Campo a confirmar** `Descricao Ato` — nenhuma coluna de origem rastreada; confirmar antes do schema.
