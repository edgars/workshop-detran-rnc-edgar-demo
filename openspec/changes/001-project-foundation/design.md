# Design

## Context

Stack decidida no Architecture Canvas da RNC. Modelo de dados completo abaixo; cada change de
entidade repete só a sua tabela.

## Goals / Non-Goals

**Goals:**
- Um esqueleto que roda vazio (`docker compose up --build`) antes da primeira entidade.
- Convenções únicas que as changes de entidade só reutilizam.

**Non-Goals:**
- Nenhuma tela de domínio: elas chegam pelas changes de entidade.
- Nenhuma migração de dados do legado.

## Decisions

- **Stack** — frontend nextjs, backend nextjs + prisma, banco sqlite. Escolhida no canvas da RNC como substituta suportada do legado.
- **Biblioteca de UI — shadcn/ui** (https://ui.shadcn.com). Toda tela usa seus componentes; nunca uma segunda biblioteca. Setup:
  - `npx shadcn@latest init`
  - `npx shadcn@latest add button input textarea select command popover calendar switch table pagination alert-dialog sonner form sidebar breadcrumb dropdown-menu`
  Tema: CSS variables on `:root` and `.dark` (`--background`, `--foreground`, `--primary`, `--destructive`, `--border`, `--ring`…); dark mode toggles the `.dark` class on `<html>`.
- **Locale e formatos** — locale pt-BR, datas `DD/MM/YYYY`, moeda `R$` (Configurações da Aplicação na RNC). Um formatador compartilhado por toda lista e formulário; nunca formatar inline.
- **Um módulo por entidade gerenciada** — rota, API, validação e páginas próprias; espelha a estrutura tela-por-entidade do legado.
- **Tabelas de referência são lookups, não telas** — API read-only; o FK guarda o id do registro relacionado. Reproduz o comportamento do legado sem inventar CRUD.
- **Configuração por ambiente** — tudo em `.env` com `.env.example` versionado; segredos nunca no código.

## Modelo de dados

### Processo (`processo`)

| Coluna | Tipo | Nulo |
|---|---|---|
| id | Int (PK, auto) | não |
| portadoratual | Int? | sim |
| idassunto | Int? | sim |
| tipoprocesso | String? | sim |
| datainicio | DateTime? | sim |
| numguiaentrada | String? | sim |
| dataentrada | DateTime? | sim |
| horaentrada | String? | sim |
| setororigem | Int? | sim |
| requerente | String? | sim |
| telrequerente | String? | sim |
| obs | String? | sim |
| dataanalise | DateTime? | sim |
| analista | Int? | sim |
| dataconclusao | DateTime? | sim |
| obsconclusao | String? | sim |
| numguiasaida | String? | sim |
| setordestino | Int? | sim |
| datasaida | DateTime? | sim |
| apensos | String? | sim |
| tipodocto | String? | sim |
| numdocto | String? | sim |
| analise | String? | sim |
| numeroprocesso | String? | sim |
| statustransf | String? | sim |
| portdst | String? | sim |
| descricaoassunto | String? | sim |
| idportador | String? | sim |
| descricaoportador | String? | sim |
| data | DateTime? | sim |
| hora | String? | sim |
| obsmp | String? | sim |

**Relações:**
- pertence a `Assunto` via `idassunto`
- pertence a `Setor` via `setororigem`
- pertence a `Portador` via `analista`
- pertence a `Portador` via `portadoratual`
- pertence a `Setor` via `setordestino`

### Analise (`analise`)

| Coluna | Tipo | Nulo |
|---|---|---|
| id | Int (PK, auto) | não |
| resumo | String? | sim |
| idusr | Int? | sim |
| descricaoanalise | String? | sim |

### Doctos (`doctos`)

| Coluna | Tipo | Nulo |
|---|---|---|
| id | Int (PK, auto) | não |
| descricaosetor | String? | sim |
| idusr | Int? | sim |
| idsetor | Int? | sim |
| dataem | DateTime? | sim |
| assunto | String? | sim |
| dataentrega | DateTime? | sim |
| dataresposta | DateTime? | sim |
| tipoassunto | String? | sim |
| obsdoc | String? | sim |
| status | String? | sim |

**Relações:**
- pertence a `Setor` via `idsetor`

### Assunto (`assunto`)

| Coluna | Tipo | Nulo |
|---|---|---|
| id | Int (PK, auto) | não |
| descricaoassunto | String? | sim |

**Relações:**
- tem muitos `Processo`

### Ato (`ato`)

| Coluna | Tipo | Nulo |
|---|---|---|
| id | Int (PK, auto) | não |
| descricaoato | String? | sim |

### Acesso (`acesso`)

| Coluna | Tipo | Nulo |
|---|---|---|
| id | Int (PK, auto) | não |
| inclusao | String? | sim |
| alteracao | String? | sim |
| exclusao | String? | sim |
| consulta | String? | sim |
| acesso | String? | sim |

### Usuario (`usuario`)

| Coluna | Tipo | Nulo |
|---|---|---|
| id | Int (PK, auto) | não |
| idportador | Int? | sim |
| nomeusr | String? | sim |
| senha | String? | sim |
| statususuario | String? | sim |
| portaux1 | Int? | sim |
| portaux2 | Int? | sim |
| field4 | String? | sim |

**Relações:**
- pertence a `Portador` via `idportador`
- pertence a `Portador` via `portaux1`
- pertence a `Portador` via `portaux2`

### Portador (`portador`)

| Coluna | Tipo | Nulo |
|---|---|---|
| id | Int (PK, auto) | não |
| descricaoportador | String? | sim |
| tipoportador | String? | sim |
| situacao | String? | sim |
| portdst1 | String? | sim |
| portdst2 | String? | sim |
| portdst3 | String? | sim |
| portdst4 | String? | sim |
| portdst5 | String? | sim |
| portdst6 | String? | sim |
| setor | String? | sim |

**Relações:**
- tem muitos `Processo`
- tem muitos `Processo`
- tem muitos `Usuario`
- tem muitos `Usuario`
- tem muitos `Usuario`

### Setor (`setor`)

| Coluna | Tipo | Nulo |
|---|---|---|
| id | Int (PK, auto) | não |
| descricaosetor | String? | sim |

**Relações:**
- tem muitos `Doctos`
- tem muitos `Processo`
- tem muitos `Processo`

### Faixa (`faixa`)

| Coluna | Tipo | Nulo |
|---|---|---|
| id | Int (PK, auto) | não |
| numeroinicial | Int? | sim |
| idusr | Int? | sim |
| numerofinal | Int? | sim |

### Movato (`movato`)  _— tabela de referência_

| Coluna | Tipo | Nulo |
|---|---|---|
| id | Int (PK, auto) | não |
| descricaoato | String? | sim |

### Canclaudo (`canclaudo`)  _— tabela de referência_

| Coluna | Tipo | Nulo |
|---|---|---|
| id | Int (PK, auto) | não |
| datacanc | DateTime? | sim |
| motivo | String? | sim |
| usr | Int? | sim |

### Movportador (`movportador`)  _— tabela de referência_

| Coluna | Tipo | Nulo |
|---|---|---|
| id | Int (PK, auto) | não |
| idusr | Int? | sim |
| portadorant | String? | sim |
| obsmp | String? | sim |
| statusport | String? | sim |
| descricaoportador | String? | sim |
| datarec | DateTime? | sim |
| idusrrec | Int? | sim |
| statusrec | String? | sim |

### Movveiculo (`movveiculo`)  _— tabela de referência_

| Coluna | Tipo | Nulo |
|---|---|---|
| id | Int (PK, auto) | não |
| chassi | String? | sim |
| renavam | String? | sim |
| placadouble | String? | sim |
| municipiodouble | String? | sim |
| ufdouble | String? | sim |
| db | String? | sim |

### Movusr (`movusr`)  _— tabela de referência_

| Coluna | Tipo | Nulo |
|---|---|---|
| id | Int (PK, auto) | não |
| descricaomudanca | String? | sim |
| descricaomudanca2 | String? | sim |
| publicadoweb | Int? | sim |
| nomeusr | String? | sim |

### UnknownTable (`unknown_table`)  _— tabela de referência_

| Coluna | Tipo | Nulo |
|---|---|---|
| id | Int (PK, auto) | não |
| name | String? | sim |

### Movvt (`movvt`)  _— tabela de referência_

| Coluna | Tipo | Nulo |
|---|---|---|
| id | Int (PK, auto) | não |
| contralaudo | String? | sim |
| numeroprocesso | String? | sim |
| requerente | String? | sim |
| protocolo | String? | sim |
| idusr | Int? | sim |
| matricula | String? | sim |
| municipio | String? | sim |
| uf | String? | sim |
| contralaudo1 | String? | sim |
| contralaudo2 | String? | sim |
| tipo | String? | sim |
| obsvt | String? | sim |

### Seqprocesso (`seqprocesso`)  _— tabela de referência_

| Coluna | Tipo | Nulo |
|---|---|---|
| id | Int (PK, auto) | não |
| sequencia | Int? | sim |
| seqsaida | Int? | sim |
| seqoficio | Int? | sim |
| seqci | Int? | sim |
| seqprocesso | Int? | sim |
| seqfax | Int? | sim |
| seqoutros | Int? | sim |
| seqoflibveic | Int? | sim |
| seqofremmotor | Int? | sim |
| seqdesarquiv | Int? | sim |

## Relações prováveis (derivadas — confirmar antes de impor)

O legado não declara chaves estrangeiras. Estas coincidências de nome sugerem joins; confirme
contra o código legado (ou pelo MCP da RNC) antes de criar constraints. O schema não as inclui.

- **Processo** ↔ **Assunto** compartilham `descricaoassunto` — provavelmente unidas por isso no legado.
- **Processo** ↔ **Usuario** compartilham `idportador` — provavelmente unidas por isso no legado.
- **Processo** ↔ **Portador** compartilham `descricaoportador` — provavelmente unidas por isso no legado.
- **Processo** ↔ **Movportador** compartilham `obsmp`, `descricaoportador` — provavelmente unidas por isso no legado.
- **Processo** ↔ **Movvt** compartilham `numeroprocesso`, `requerente` — provavelmente unidas por isso no legado.
- **Analise** ↔ **Doctos** compartilham `idusr` — provavelmente unidas por isso no legado.
- **Analise** ↔ **Faixa** compartilham `idusr` — provavelmente unidas por isso no legado.
- **Analise** ↔ **Movportador** compartilham `idusr` — provavelmente unidas por isso no legado.
- **Analise** ↔ **Movvt** compartilham `idusr` — provavelmente unidas por isso no legado.
- **Doctos** ↔ **Setor** compartilham `descricaosetor` — provavelmente unidas por isso no legado.
- **Doctos** ↔ **Faixa** compartilham `idusr` — provavelmente unidas por isso no legado.
- **Doctos** ↔ **Movportador** compartilham `idusr` — provavelmente unidas por isso no legado.
- **Doctos** ↔ **Movvt** compartilham `idusr` — provavelmente unidas por isso no legado.
- **Ato** ↔ **Movato** compartilham `descricaoato` — provavelmente unidas por isso no legado.
- **Usuario** ↔ **Movusr** compartilham `nomeusr` — provavelmente unidas por isso no legado.
- **Portador** ↔ **Movportador** compartilham `descricaoportador` — provavelmente unidas por isso no legado.
- **Faixa** ↔ **Movportador** compartilham `idusr` — provavelmente unidas por isso no legado.
- **Faixa** ↔ **Movvt** compartilham `idusr` — provavelmente unidas por isso no legado.
- **Movportador** ↔ **Movvt** compartilham `idusr` — provavelmente unidas por isso no legado.

## Máscaras de campo e serviços

Do perfil de geração da RNC (locale pt-BR), resolvidas pelo nome do campo. Só os tipos que ocorrem neste build estão listados; cada change de entidade repete os próprios campos nas colunas Máscara e Comportamento. `#` = dígito, `A` = letra.

| Tipo | Máscara |
|---|---|
| telefone | `(##) ####-####` |


## Risks / Trade-offs

- [Stack diferente da escolhida] → `design.md` e `config.yaml` são a referência; o agente não troca stack.
- [Schema inventado para campo a confirmar] → cada change lista seus campos a confirmar; sem coluna confirmada, sem coluna.

## Open Questions

- **Autenticação** — o legado valida usuário/senha e o canvas está com SSO desligado. Decidir antes de construir: ligar SSO no canvas da RNC ou especificar login local. Evidência:
  - `RK-e0704422ce30` Procedure: TFUsr.BtConfirmaClick
  - `RK-2dc17220f0fb` Verifica preenchimento de EditSenha
  - `RK-70e36bee54f0` Condition: (Criptografa(EditSenha) = SenhaDoUsuario)
  - `RK-ec656c3e3558`, `RK-cc69cc764b84` Condition: (Tenta In [1 .. 3]) And (Not SenhaOK)
  - `RK-2a891bcbb9fb` Condition: ((Tenta >= 2) And (Not SenhaOk))
  - `RK-1d55f2f25803` Condition: Dmd.StatusUsr = 'B'
  - `RK-836fd7505c84` Keydown: Form
  - `RK-b8b21bdc7ad1` Condition: Key = 13
  - `RK-632d2da97529` Exit: EditSenha
  - `RK-b41ebe57d033` Function: TFSenha.ConfirmaSenha
  - `RK-d178d29352c1` Condition: dmd.CodigoUsuario > 1
  - `RK-e26bdb98cda1` Function: TFSenha.PedeSenha
  - `RK-4e1bd99e0abc` Procedure: TFSenha.BtConfirmaClick
  - `RK-a1ef8eb8867a` Condition: (Criptografa(EditSenha) = Senha_Parametro)
  - `RK-461c2735a4f2` Procedure: Tdmd.CapturaINI
  - `RK-12446832e2af` Procedure: Tdmd.QEdUsrBeforePost
  - `RK-c7bc2941fe6e` Condition: fcadusr.mexinasenha
  - `RK-73591d86f451` Procedure: TFCadUsr.FormShow
  - `RK-ee2a6702f218` Condition: not MudaSenha
  - `RK-15edb3335856` Procedure: TFCadUsr.BtAlterarClick
  - `RK-e9966ade4d17` Autorização exigida: operação 'ALT' no módulo 'CADASTRO DE USUÁRIOS'
  - `RK-d605d606d5a5` Exit: EditSenhaant2
  - `RK-aa3d97842119` Exit: EditPlaca
  - `RK-d6473420e1cc` Verifica preenchimento de editplaca
  - `RK-c46146f13807` Verifica se Q2 retornou registro
  - `RK-15fb1f88d1fe` Verifica se Q retornou registro
  - `RK-717f07739977` Condition: Not IsEmpty
  - `RK-b6fc5c187a69` Procedure: TFVistoriaEmTransito.BtGravarClick
  - `RK-ef94135a5ca6` Condition: State In [Dsedit, DsInsert]
- **Telas sem vínculo de dados confirmado** — módulos do legado com tela que tocam dados, mas nenhum campo rastreado a tabela. Pergunte ao product owner se cada um é relatório, tela a portar ou a aposentar:
  - URelProdutividadeGeral.pas: FRel Produtividade Geral
  - UGAtos.pas: FGAtos
  - URelLaudoFora.pas: FRel Laudo Fora
