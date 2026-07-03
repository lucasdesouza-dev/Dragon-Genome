# Dragon Genome Institute — Estrutura no Linear

> O Linear é a única fonte oficial de requisitos deste projeto (regra do brief). Nada é desenvolvido sem uma Issue correspondente. Este documento é a legenda de como a hierarquia conceitual do projeto (Roadmap → Initiative → Epic → Feature → User Story → Task → Subtask) mapeia para as entidades reais do Linear, já que o Linear não tem entidades nativas com esses nomes.

## Mapeamento

| Conceito do brief | Entidade no Linear |
|---|---|
| Roadmap | Não é uma entidade criável no Linear (é uma view). Vive em [ROADMAP.md](ROADMAP.md); a ordenação/datas dos Projects no Linear refletem essa ordem. |
| Initiative | **Initiative** — uma única: "Dragon Genome Institute", agrupando todos os 28 Projects. |
| Epic | **Project** — um módulo = um Epic = um Project. |
| Feature | **Milestone** (dentro do Project). |
| User Story | **Issue**. |
| Task | **Sub-issue** (issue filha da User Story). |
| Subtask | **Checklist** dentro da descrição da Task, ou uma sub-issue de 2º nível quando genuinamente grande. |

**Time**: SouzaTech (`STH`) — único time do workspace.

## Labels

- `phase:1` / `phase:2` — em todos os 28 Projects.
- `context:taxonomic-registry`, `context:genetics-heredity`, `context:physiology-reproduction`, `context:ecology-geography`, `context:scholarship-media`, `context:platform-identity`, `context:composition` — bounded context de cada Project (ver [ARCHITECTURE.md](ARCHITECTURE.md)).

## Campos obrigatórios em toda Issue/Sub-issue

O brief exige que toda Issue contenha: Título, Objetivo, Descrição, Contexto, Critérios de Aceite, Dependências, Prioridade, Estimativa, Checklist, Observações Técnicas, Arquivos envolvidos, Responsável, Status.

Mapeamento para os recursos nativos do Linear (evita reinventar o que o Linear já oferece):

| Campo do brief | Onde vive |
|---|---|
| Título | Título nativo da Issue |
| Prioridade | Campo nativo `priority` (0–4) |
| Estimativa | Campo nativo `estimate` |
| Responsável | Campo nativo `assignee` |
| Status | Campo nativo `state` |
| Dependências (entre Epics) | Relação nativa `blockedBy`/`blocks` |
| Objetivo, Descrição, Contexto, Critérios de Aceite, Dependências (intra-issue), Checklist, Observações Técnicas, Arquivos envolvidos | Seções em Markdown na **descrição** da Issue, nesta ordem, sempre com esses títulos |

Template de descrição usado em toda Issue/Sub-issue criada:

```markdown
**Objetivo**: <uma frase>

**Descrição**: <o que precisa ser feito>

**Contexto**: <por que isso existe, que Epic/Milestone pertence, que seção do DCP ou da arquitetura referencia>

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

- **Fase 1 (7 Epics)**: Milestones + Issues completos com todos os campos acima. As Issues já carregam um Checklist equivalente ao nível de Task/Subtask. O desdobramento formal em Sub-issues (Tasks) com checklist próprio foi feito integralmente apenas na Milestone "Species & Taxonomy Schema" (Epic "Database Schema & Domain Model") como padrão vivo replicável — as demais Issues da Fase 1 ganham suas Sub-issues quando o trabalho daquela Issue específica começar, para não criar centenas de sub-issues especulativas antes da arquitetura estar validada em uso real.
- **Fase 2 (21 Epics)**: apenas o Project com descrição de escopo (um parágrafo: o que é, do que depende da Fase 1). Sem Milestones/Issues até serem priorizados.

## Convenção de nomenclatura

- Projects (Epics): nome do módulo, sem prefixo (ex. "Species Database").
- Milestones (Features): nome curto da fatia funcional (ex. "Taxonomy Management").
- Issues (User Stories): frase de ação em português, começando com verbo no infinitivo (ex. "Modelar entidade Species como aggregate root com vínculo taxonômico").
- Sub-issues (Tasks): mesma convenção, mais granular (ex. "Definir schema Drizzle da tabela `species`").
