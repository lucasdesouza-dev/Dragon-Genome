# Dragon Genome Institute — Estrutura no Linear

> O Linear é a única fonte oficial de requisitos deste projeto (regra do brief). Nada é desenvolvido sem uma Issue correspondente. Este documento é a legenda de como a hierarquia conceitual do projeto (Roadmap → Initiative → Epic → User Story → Task → Subtask) mapeia para as entidades reais do Linear, já que o Linear não tem entidades nativas com esses nomes — e como isso foi ajustado depois de uma primeira tentativa que ficou espalhada demais.

## Mapeamento (versão final)

Tudo vive dentro de **um único Project**: **"Dragon Genome Institute"**, no time SouzaTech (`STH`).

| Conceito do brief | Entidade no Linear |
|---|---|
| Roadmap | Não é uma entidade criável no Linear (é uma view). Vive em [ROADMAP.md](ROADMAP.md). |
| Initiative / "o produto" | O **Project** "Dragon Genome Institute" em si — não existe uma Linear Initiative separada (as ferramentas do Linear disponíveis nesta sessão não expõem criação de Initiative via API; ver nota abaixo). |
| Epic (módulo, ex. "Species Database") | **Milestone** dentro do Project único. |
| User Story | **Issue**, atribuída diretamente à Milestone do seu Epic. |
| Task | **Sub-issue** (issue filha da User Story). |
| Subtask | **Checklist** dentro da descrição da Task, ou uma sub-issue de 2º nível quando genuinamente grande. |

**Nota sobre Initiative**: a primeira versão desta estrutura criou 1 Project por Epic (32 Projects) na expectativa de agrupá-los sob uma Linear Initiative. As ferramentas de Linear disponíveis nesta sessão não permitem criar Initiatives via API (só listar/comentar/anexar status update a uma já existente) — e mesmo com uma Initiative, 32 Projects soltos misturados com os outros projetos do time (Lukit CLI, Refrão, Infra/Platform, Bridgey, PR Notifier, OrceControl) ficaram confusos de navegar. Por pedido do usuário, a estrutura foi consolidada em **um único Project**, com os Epics rebaixados a Milestones dentro dele. Os 32 Projects antigos foram cancelados (`state: Canceled`) e suas descrições apontam para cá — não foram apagados para preservar o histórico, mas não devem ser usados.

## Labels (nas Issues, não nos Projects)

O Linear distingue "Issue Labels" de "Project Labels" — só o primeiro tipo pôde ser criado pelas ferramentas disponíveis. Por isso os labels de fase/contexto estão nas **Issues**, não nos Projects/Milestones:

- `phase:1` / `phase:2` — em toda Issue, conforme o Epic (Milestone) a que pertence.
- `context:taxonomic-registry`, `context:genetics-heredity`, `context:physiology-reproduction`, `context:ecology-geography`, `context:scholarship-media`, `context:platform-identity`, `context:composition` — bounded context de cada Issue (ver [ARCHITECTURE.md](ARCHITECTURE.md)).

## Campos obrigatórios em toda Issue/Sub-issue

O brief exige que toda Issue contenha: Título, Objetivo, Descrição, Contexto, Critérios de Aceite, Dependências, Prioridade, Estimativa, Checklist, Observações Técnicas, Arquivos envolvidos, Responsável, Status.

Mapeamento para os recursos nativos do Linear (evita reinventar o que o Linear já oferece):

| Campo do brief | Onde vive |
|---|---|
| Título | Título nativo da Issue |
| Prioridade | Campo nativo `priority` (0–4) |
| Estimativa | Campo nativo `estimate` |
| Responsável | Campo nativo `assignee` (deixado em aberto na criação inicial) |
| Status | Campo nativo `state` |
| Dependências entre Epics | Texto na descrição (relação nativa de bloqueio entre Projects não é suportada pelas ferramentas disponíveis) |
| Objetivo, Descrição, Contexto, Critérios de Aceite, Dependências (intra-issue), Checklist, Observações Técnicas, Arquivos envolvidos | Seções em Markdown na **descrição** da Issue, nesta ordem, sempre com esses títulos |

Template de descrição usado em toda Issue/Sub-issue criada:

```markdown
**Objetivo**: <uma frase>

**Descrição**: <o que precisa ser feito>

**Contexto**: <por que isso existe, a que Epic/Milestone pertence, que seção do DCP ou da arquitetura referencia>

**Critérios de Aceite**:
- <critério 1>
- <critério 2>

**Dependências**: <outras issues/tasks das quais esta depende, texto ou referência>

**Checklist**:
- [ ] <subtarefa 1>
- [ ] <subtarefa 2>

**Observações Técnicas**: <decisões, armadilhas, padrões a seguir>

**Arquivos envolvidos**: <caminhos previstos, quando aplicável>
```

## Nível de detalhamento por fase

- **Fase 1** (7 Milestones: Platform Setup & Architecture, Design System, Database Schema & Domain Model, Authentication & Permissions, Species Database, Genome Database, Genome Explorer): 86 Issues completas com todos os campos acima, distribuídas diretamente nessas Milestones. O desdobramento formal em Sub-issues (Tasks) com checklist próprio foi feito integralmente apenas para a Issue "Modelar entidade Species como aggregate root com vínculo taxonômico" (Milestone "Database Schema & Domain Model") como padrão vivo replicável — as demais Issues ganham suas Sub-issues quando o trabalho daquela Issue específica começar, para não criar centenas de sub-issues especulativas antes da arquitetura estar validada em uso real.
- **Fase 2** (25 Milestones, uma por módulo restante do brief original): Milestone criada com a descrição de escopo de um parágrafo (o que é, do que depende da Fase 1). Sem Issues até serem priorizadas.

## Convenção de nomenclatura

- Milestones (Epics): nome do módulo, sem prefixo (ex. "Species Database").
- Issues (User Stories): frase de ação em português, começando com verbo no infinitivo (ex. "Modelar entidade Species como aggregate root com vínculo taxonômico").
- Sub-issues (Tasks): mesma convenção, mais granular (ex. "Definir schema Drizzle da tabela `species`").
