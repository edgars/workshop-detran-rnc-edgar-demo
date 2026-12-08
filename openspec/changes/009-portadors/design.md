# Design

## Context

Campos da tela legada, na ordem em que devem ser renderizados. A coluna *Componente* usa os nomes
genéricos mapeados para shadcn/ui no design da fundação.

| Campo | Rótulo | Componente | Máscara | Comportamento | Obrigatório | Coluna da lista |
|---|---|---|---|---|---|---|
| descricaoportador | Descriçãoportador | input | — | — | não | não |
| idportador | Idportador | input | — | — | sim | não |
| portdst1 | Portdst1 | input | — | — | não | sim |
| portdst2 | Portdst2 | input | — | — | não | sim |
| portdst3 | Portdst3 | input | — | — | não | sim |
| portdst4 | Portdst4 | input | — | — | não | sim |
| portdst5 | Portdst5 | input | — | — | não | sim |
| portdst6 | Portdst6 | input | — | — | não | não |
| tipoportador | Tipoportador | select | — | — | não | não |
| situacao | Situação | select | — | — | não | não |

## Goals / Non-Goals

**Goals:**
- Reproduzir o cadastro do legado sem inventar campo, tela ou regra.
- Cada `RK-…` aplicada em um ponto único e comentado do código.

**Non-Goals:**
- Migrar dados do legado.
- Funcionalidades que o legado não tinha.

## Decisions

- **Onde cada regra vale** — `RK-8190f1c56fc6`, `RK-62e8dd4a794f`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-ae03a4d0b615`, `RK-e34727da79ce`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-8f7ae55a0dae`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-2acbe1e75eb6`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-dd43db9f8ced`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-34e091257066`: a definir — ler a regra antes de escolher a camada
- **Validação dupla** — campos obrigatórios validados no formulário e na API; a API é a última palavra.

## Evidência do legado

Condições que o gerador não conseguiu expressar em linguagem de domínio. São evidência para quem implementa, não comportamento a reproduzir; o cenário usa o gatilho genérico.

- `RK-8190f1c56fc6`, `RK-62e8dd4a794f` — origem (origem: `UMenuPrincipal.pas:597`); condição legada: `FSenha.ConfirmaSenha('MUDANÇA DE PORTADOR', 'ACE')`
- `RK-ae03a4d0b615`, `RK-e34727da79ce` — origem (origem: `UPortInicial.pas:58`); condição legada: `Q.fieldbyname('SITUACAO').Asstring = 'C'`
- `RK-8f7ae55a0dae` — origem (origem: `UDmd.pas:1007`); condição legada: `Change handler on QEdPortadorPORTDST1`
- `RK-2acbe1e75eb6` — origem (origem: `UCadPortador.pas:283`); condição legada: `Exit handler on DBRadioGroup1`

## Risks / Trade-offs

- [Regra ambígua implementada errado] → cada NEEDS REVIEW leva `// TODO(review): RK-…`; QA confere pelo MCP.
- [Coluna inventada para campo a confirmar] → sem origem confirmada, o campo não vira coluna.
