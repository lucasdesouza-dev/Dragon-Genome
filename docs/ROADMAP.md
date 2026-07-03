# Dragon Genome Institute — Roadmap

> O Linear não tem uma entidade criável chamada "Roadmap" (é uma view sobre Projects/Initiatives). Este documento é o Roadmap oficial; o Project único **"Dragon Genome Institute"** e suas Milestones no Linear são a execução dele. Ver [LINEAR_STRUCTURE.md](LINEAR_STRUCTURE.md) para o mapeamento exato de conceito → entidade do Linear.

## Princípio

Nenhum código é escrito antes da arquitetura estar aprovada e existir uma Issue correspondente no Linear (única fonte de requisitos). Este roadmap cobre apenas a **plataforma de software** — o conteúdo científico dos dragões é responsabilidade exclusiva do product owner (fora deste roadmap).

## Fase 1 — Fundação + Core (desdobramento completo em Issues no Linear)

Ordem de dependência: Platform Setup → Database Schema → (Design System em paralelo) → Auth → Species Database → Genome Database → Genome Explorer.

1. **Platform Setup & Architecture** — bootstrap Next.js 15/React 19/TS strict, Tailwind v4 + shadcn/ui, esqueleto Clean Architecture + Feature-First com lint de fronteiras, CI/CD, configuração de ambiente/segredos, shell da aplicação.
2. **Design System** — tokens, tipografia, inventário de componentes, motion, acessibilidade.
3. **Database Schema & Domain Model** — schema Drizzle/Postgres completo do domínio de Fase 1, entidades de domínio, ports de repositório, migrations, seed.
4. **Authentication & Permissions** — integração Better Auth, mecanismo de papéis (Visitor/Researcher/Curator/Administrator), guards de rota/action.
5. **Species Database** — registros em nível de espécie: taxonomia + todos os templates do DCP (anatomia, voo, respiração, combustão, catálogo genético, reprodução, estágios de vida, ecologia, conservação, habitat).
6. **Genome Database** — registro científico por indivíduo (DCP §19): Genome ID, medidas, genótipo, parentesco, workflow de status.
7. **Genome Explorer** — busca/listagem/filtro básico sobre Species + Individual.

## Fase 2 — Expansão da Plataforma (esqueleto: só escopo, sem Issues ainda)

25 módulos do brief original que não migraram para a Fase 1: Genealogy, Phylogenetic Tree, Evolution, Ecology, Behavior, Anatomy, Genetics, Reproduction, Conservation, Habitats, Maps, Timeline, Research Papers, Media Gallery, Laboratory, Genome Simulator, Mutation Simulator, Administration, Permissions, Audit Logs, Settings, Notifications, API, Search Engine, Dashboard.

Cada um desses é uma Milestone dentro do Project único "Dragon Genome Institute" no Linear, com uma descrição de escopo de um parágrafo (o que é, do que depende da Fase 1) — o desdobramento em Issues acontece quando a Fase 1 estiver validada e o trabalho daquele módulo específico for priorizado.

## Decisões em aberto (cada uma vira uma Issue de decisão explícita, prioridade Alta, dentro da Milestone correspondente — não ficam assumidas em silêncio)

- **Provedor de Postgres** — decidir na Milestone "Platform Setup & Architecture" (afeta disponibilidade de PostGIS, estratégia de connection pooling em ambiente serverless).
- **Formato do Genome ID** — o DCP exige o campo mas não define formato; decidir na Milestone "Genome Database" antes da lógica de geração/unicidade.
- **MapLibre: mundo real vs. mundo fictício** — decidir antes da Milestone "Maps" (Fase 2) começar; afeta o tipo de geometria de `DistributionArea` e a fonte de tiles.
- **Escopo de "Laboratory" e "Timeline"** — não definidos no DCP nem no brief original; precisam de uma definição de um parágrafo do product owner antes de sair do estágio de esqueleto.

## Notas técnicas para a Fase 2 (registradas agora para não perder o contexto)

- **Genome Simulator / Mutation Simulator**: são essencialmente calculadoras de probabilidade estilo Punnett square (tabela/gráfico), não um canvas de nós — React Flow deve ficar reservado para Genealogy/Phylogenetic Tree, que são genuinamente grafos.
- Esses dois simuladores dependem diretamente da qualidade do schema de genética da Fase 1 (`Allele.dominanceType` estruturado desde o início) — ver [DOMAIN_MODEL.md](DOMAIN_MODEL.md).
