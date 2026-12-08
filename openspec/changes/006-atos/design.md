# Design

## Context

Campos da tela legada, na ordem em que devem ser renderizados. A coluna *Componente* usa os nomes
genéricos mapeados para shadcn/ui no design da fundação.

| Campo | Rótulo | Componente | Máscara | Comportamento | Obrigatório | Coluna da lista |
|---|---|---|---|---|---|---|
| descricaoato | Descriçãoato | input | — | — | não | sim |
| idato | Idato | input | — | — | sim | sim |

## Goals / Non-Goals

**Goals:**
- Reproduzir o cadastro do legado sem inventar campo, tela ou regra.
- Cada `RK-…` aplicada em um ponto único e comentado do código.

**Non-Goals:**
- Migrar dados do legado.
- Funcionalidades que o legado não tinha.

## Decisions

- **Onde cada regra vale** — `RK-5b3dd71f9676`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-f754f2e0880d`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-762d008c06ca`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-f7fc59c19d67`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-6cc0d991b2fc`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-84a2d35272ef`, `RK-b288bc5bff3a`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-28f787aba740`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-e4cf3a4ecb07`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-2f8f67f9809b`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-ca9e0a161ec7`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-17ee52d90010`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-5fd2ea900d26`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-cb4032cb65d5`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-2dc9784e2d94`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-804e96529d15`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-76439e494f31`: a definir — ler a regra antes de escolher a camada
- **Validação dupla** — campos obrigatórios validados no formulário e na API; a API é a última palavra.

## Evidência do legado

Condições que o gerador não conseguiu expressar em linguagem de domínio. São evidência para quem implementa, não comportamento a reproduzir; o cenário usa o gatilho genérico.

- `RK-5b3dd71f9676` — origem (origem: `UAcertaAtos.pas:78`); condição legada: `(TRIM(QBrEdMovAto.FIELDBYNAME('IDATO').ASSTRING) = 'OK') OR (TRIM(QBrEdMovAto.FIELDBYNAME('IDATO').ASSTRING) = 'FAX') OR…`
- `RK-f754f2e0880d` — origem (origem: `UMenuPrincipal.pas:456`); condição legada: `FSenha.ConfirmaSenha('CADASTRO DE ATOS', 'ACE')`
- `RK-762d008c06ca` — origem (origem: `UMenuPrincipal.pas:570`); condição legada: `FSenha.ConfirmaSenha('CONCLUSÃO / ATOS', 'ACE')`
- `RK-f7fc59c19d67` — origem (origem: `UMenuPrincipal.pas:1252`); condição legada: `FSenha.ConfirmaSenha('RELATORIO ESTATISTICO DE ATOS', 'ACE')`
- `RK-6cc0d991b2fc` — origem (origem: `UMenuPrincipal.pas:1354`); condição legada: `FSenha.ConfirmaSenha('GRAFICO DE ATOS', 'ACE')`
- `RK-28f787aba740` — origem (origem: `UMovProcessos2.pas:564`); condição legada: `Exit handler on EditAto`
- `RK-e4cf3a4ecb07` — origem (origem: `UMovProcessos2.pas:590`); condição legada: `sn('Ato já lançado para esta placa, deseja excluir ?')`
- `RK-2f8f67f9809b` — origem (origem: `UMovProcessos2.pas:648`); condição legada: `Change handler on EditAto`
- `RK-ca9e0a161ec7` — origem (origem: `UDmd.pas:870`); condição legada: `Change handler on QEdMovAtoIDATO`
- `RK-17ee52d90010` — origem (origem: `UDmd.pas:885`); condição legada: `Change handler on QEdAtoIDATO`
- `RK-5fd2ea900d26` — origem (origem: `UCadAto.pas:139`); condição legada: `FSenha.ConfirmaSenha('CADASTRO DE ATOS', 'INC')`
- `RK-cb4032cb65d5` — origem (origem: `UCadAto.pas:152`); condição legada: `Change handler on EditCodigo`
- `RK-2dc9784e2d94` — origem (origem: `UCadAto.pas:180`); condição legada: `FSenha.ConfirmaSenha('CADASTRO DE ATOS', 'ALT')`
- `RK-804e96529d15` — origem (origem: `UCadAto.pas:195`); condição legada: `FSenha.ConfirmaSenha('CADASTRO DE ATOS', 'EXC')`
- `RK-76439e494f31` — origem (origem: `UCadAto.pas:256`); condição legada: `Exit handler on EditCodigo`

## Risks / Trade-offs

- [Regra ambígua implementada errado] → cada NEEDS REVIEW leva `// TODO(review): RK-…`; QA confere pelo MCP.
- [Coluna inventada para campo a confirmar] → sem origem confirmada, o campo não vira coluna.

## Open Questions

- **NEEDS REVIEW** `RK-5b3dd71f9676` — Condition: (TRIM(QBrEdMovAto.FIELDBYNAME('IDATO').ASSTRING) = 'OK') OR (TRIM(QBrEdMovAto.FIELDBYNAME('IDATO').ASSTRING) = 'FAX') OR (TRIM(QBrEdMovAto.FIELDBYNAME('IDATO').ASSTRING) = 'OF') OR (TRIM(QBrEdMovAto.FIELDBYNAME('IDATO').ASSTRING) = 'UC') OR (TRIM(QBrEdMovAto.FIELDBYNAME('IDATO').ASSTRING) = 'DIE') OR (TRIM(QBrEdMovAto.FIELDBYNAME('IDATO').ASSTRING) = 'ENCIN') OR (TRIM(QBrEdMovAto.FIELDBYNAME('IDATO').ASSTRING) = 'ANAL') OR (TRIM(QBrEdMovAto.FIELDBYNAME('IDATO').ASSTRING) = 'CIENC') OR (TRIM(QBrEdMovAto.FIELDBYNAME('IDATO').ASSTRING) = 'DE') OR (TRIM(QBrEdMovAto.FIELDBYNAME('IDATO').ASSTRING) = 'SINF') OR (TRIM(QBrEdMovAto.FIELDBYNAME('IDATO').ASSTRING) = 'SA') OR (TRIM(QBrEdMovAto.FIELDBYNAME('IDATO').ASSTRING) = 'SAP')
- **NEEDS REVIEW** `RK-84a2d35272ef`, `RK-b288bc5bff3a` — Condition: TipoOp = 'ATO'
- **NEEDS REVIEW** `RK-28f787aba740` — Exit: EditAto
- **NEEDS REVIEW** `RK-e4cf3a4ecb07` — Condition: sn('Ato já lançado para esta placa, deseja excluir ?')
- **NEEDS REVIEW** `RK-2f8f67f9809b` — Change: EditAto
- **NEEDS REVIEW** `RK-ca9e0a161ec7` — Change: QEdMovAtoIDATO
- **NEEDS REVIEW** `RK-17ee52d90010` — Change: QEdAtoIDATO
- **NEEDS REVIEW** `RK-cb4032cb65d5` — Change: EditCodigo
- **NEEDS REVIEW** `RK-76439e494f31` — Exit: EditCodigo
