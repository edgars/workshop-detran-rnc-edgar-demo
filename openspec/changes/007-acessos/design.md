# Design

## Context

Campos da tela legada, na ordem em que devem ser renderizados. A coluna *Componente* usa os nomes
genéricos mapeados para shadcn/ui no design da fundação.

| Campo | Rótulo | Componente | Máscara | Comportamento | Obrigatório | Coluna da lista |
|---|---|---|---|---|---|---|
| idusr | Idusr | input | — | — | sim | sim |
| idmodulo | Idmodulo | select | — | — | sim | não |
| acesso | Acesso | toggle | — | — | não | não |
| inclusao | Inclusão | toggle | — | — | não | não |
| alteracao | Alteração | toggle | — | — | não | não |
| exclusao | Exclusão | toggle | — | — | não | não |
| consulta | Consulta | toggle | — | — | não | não |

## Goals / Non-Goals

**Goals:**
- Reproduzir o cadastro do legado sem inventar campo, tela ou regra.
- Cada `RK-…` aplicada em um ponto único e comentado do código.

**Non-Goals:**
- Migrar dados do legado.
- Funcionalidades que o legado não tinha.

## Decisions

- **Onde cada regra vale** — `RK-7887c1e2c453`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-aa19a2e6f0cd`, `RK-40b3d89147ea`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-8be4ddb1cdff`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-480276173e12`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-9f5bf2c13071`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-10d36f1bf94b`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-3d5e1a78a867`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-c225c8650a93`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-74f61a980f25`: a definir — ler a regra antes de escolher a camada
- **Onde cada regra vale** — `RK-0ee7a98bb88e`: a definir — ler a regra antes de escolher a camada
- **Validação dupla** — campos obrigatórios validados no formulário e na API; a API é a última palavra.

## Evidência do legado

Condições que o gerador não conseguiu expressar em linguagem de domínio. São evidência para quem implementa, não comportamento a reproduzir; o cenário usa o gatilho genérico.

- `RK-7887c1e2c453` — origem (origem: `UMenuPrincipal.pas:337`); condição legada: `FSenha.ConfirmaSenha('CADASTRO DE ACESSOS', 'ACE')`
- `RK-8be4ddb1cdff` — origem (origem: `USenha.pas:66`); condição legada: `(operacao = 'ACE') and (Q.fieldbyname('ACESSO').asboolean)`
- `RK-480276173e12` — origem (origem: `USenha.pas:68`); condição legada: `(operacao = 'INC') and (Q.fieldbyname('INCLUSAO').asboolean)`
- `RK-9f5bf2c13071` — origem (origem: `USenha.pas:70`); condição legada: `(operacao = 'ALT') and (Q.fieldbyname('ALTERACAO').asboolean)`
- `RK-10d36f1bf94b` — origem (origem: `USenha.pas:72`); condição legada: `(operacao = 'EXC') and (Q.fieldbyname('EXCLUSAO').asboolean)`
- `RK-3d5e1a78a867` — origem (origem: `USenha.pas:74`); condição legada: `(operacao = 'CON') and (Q.fieldbyname('CONSULTA').asboolean)`
- `RK-c225c8650a93` — origem (origem: `UCadAcesso.pas:140`); condição legada: `FSenha.ConfirmaSenha('CADASTRO DE ACESSOS', 'INC')`
- `RK-74f61a980f25` — origem (origem: `UCadAcesso.pas:194`); condição legada: `FSenha.ConfirmaSenha('CADASTRO DE ACESSOS', 'ALT')`
- `RK-0ee7a98bb88e` — origem (origem: `UCadAcesso.pas:211`); condição legada: `FSenha.ConfirmaSenha('CADASTRO DE ACESSOS', 'EXC')`

## Risks / Trade-offs

- [Regra ambígua implementada errado] → cada NEEDS REVIEW leva `// TODO(review): RK-…`; QA confere pelo MCP.
- [Coluna inventada para campo a confirmar] → sem origem confirmada, o campo não vira coluna.
