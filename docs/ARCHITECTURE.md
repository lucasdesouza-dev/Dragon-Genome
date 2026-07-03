# Dragon Genome Institute — Arquitetura de Software

> Este documento descreve a arquitetura da **plataforma** (o software). Para as regras de conteúdo científico dos dragões, ver [DRAGON_CREATION_PROTOCOL.md](DRAGON_CREATION_PROTOCOL.md). Para o modelo de dados, ver [DOMAIN_MODEL.md](DOMAIN_MODEL.md). Para a organização do trabalho, ver [ROADMAP.md](ROADMAP.md) e [LINEAR_STRUCTURE.md](LINEAR_STRUCTURE.md).

## Stack

**Frontend**: Next.js 15+, React 19, TypeScript (strict mode), Tailwind CSS v4, shadcn/ui, Radix UI, Framer Motion, React Flow, TanStack Query, React Hook Form, Zod, Zustand.
**Backend**: Next.js Route Handlers + Server Actions (sem serviço de backend separado).
**Banco de dados**: PostgreSQL. **ORM**: Drizzle ORM.
**Autenticação**: Better Auth.
**Storage**: S3-compatible. **Upload**: UploadThing (ou equivalente integrado ao S3).
**Editor**: Tiptap. **Mapas**: MapLibre.
**Testes**: Vitest (unitário), Playwright (e2e).

## Metodologia

Domain-Driven Design, Clean Architecture, SOLID, Clean Code, Feature-First, Atomic Design (componentes de UI), Repository Pattern, Server-First rendering, TypeScript strict mode, componentização máxima.

## Estrutura de pastas

```
/src
  /app                          # Next.js App Router — apenas composição/roteamento
    /(public)/species/[slug]/page.tsx
    /(researcher)/genome/[genomeId]/page.tsx
    /api/v1/...                 # Route Handlers (API pública, webhooks, callback de auth)
  /modules/<bounded-context>/<module>/
    domain/                     # entidades, value objects, serviços de domínio, PORTS de repositório. Zero dependência de framework.
    application/                # use-cases, DTOs, schemas Zod compartilhados por Server Actions + Route Handlers
    infrastructure/             # ADAPTERS Drizzle implementando os ports, mappers (row <-> entity), clients externos
    presentation/                # Server Actions ('use server'), componentes React (camadas do Atomic Design locais ao módulo), hooks, stores Zustand
    index.ts                    # API PÚBLICA do módulo — único ponto de import por outros módulos
  /shared
    design-system/              # átomos/moléculas/organismos/templates sobre shadcn/ui, tokens, presets de motion
    lib/                        # client de db, client de auth, client s3/uploadthing, env, logger
    kernel/                     # primitivas de domínio cross-cutting (Repository<T> genérico, Result/Either, DomainEvent base)
  /db
    schema/                     # um arquivo de schema Drizzle por bounded context + relations.ts
    migrations/
  /tests
    unit/     (Vitest, espelha /modules)
    e2e/      (Playwright)
```

**Regra de dependência**: `domain` nunca importa de `infrastructure` ou `presentation`. `application` importa apenas de `domain`. `infrastructure` implementa os ports do `domain`. `presentation`/rotas do `app` são a única camada que pode importar `infrastructure` diretamente (para injetar o repositório concreto em um use-case) ou importar outro módulo — e somente através do `index.ts` dele. Essa regra deve ser reforçada via `eslint-plugin-boundaries` (ou equivalente) desde a Epic "Platform Setup & Architecture" — é uma tarefa de CI, não uma convenção de time.

## Bounded contexts (DDD)

Os 28 módulos previstos se agrupam em **6 bounded contexts reais + 1 camada de composição** (sem dados próprios):

| Bounded Context | Módulos | Papel |
|---|---|---|
| **Taxonomic Registry** (core domain) | Species Database, Genome Database, Genome Explorer | Dono de `Species`, `Taxon`, `Individual`. Contexto âncora — todos os outros leem daqui. |
| **Genetics & Heredity** | Genetics, Genealogy, Phylogenetic Tree, Evolution, Genome Simulator, Mutation Simulator | Dono de `Gene`, `Allele`, `Mutation`, genótipos, execuções de simulação. Lê Species/Individual via API pública do Taxonomic Registry. |
| **Physiology & Reproduction** | Anatomy, Reproduction | Contexto de UI/ferramentas. As tabelas base (`AnatomySystem`, `FlightProfile`, `CombustionSystem`, `ReproductionProfile`, `LifeStageDefinition`) já nascem na Fase 1 dentro do Species Database — este contexto constrói ferramentas visuais em cima de dados que já existem. |
| **Ecology & Geography** | Ecology, Behavior, Conservation, Habitats, Maps | Dono de `Habitat`, `SpeciesInteraction`, `ConservationAssessment`, `DistributionArea`. Mesma relação: campos base na Fase 1, mapas/redes/tendências na Fase 2. |
| **Scholarship & Media** | Research Papers, Media Gallery, Laboratory, Timeline | Dono de `ResearchPaper` (conteúdo Tiptap) e `MediaAsset`. Escopo de `Laboratory`/`Timeline` ainda em aberto — ver ROADMAP.md. |
| **Platform & Identity** | Administration, Permissions, Audit Logs, Settings, Notifications | Dono de `Role`, `Permission`, `AuditLog`, `NotificationPreference`. Mecanismo (Better Auth, roles) nasce na Fase 1; UI de gestão é Fase 2. |
| **Composição (sem contexto próprio)** | Dashboard, API, Search Engine | Camada de leitura agregada entre contextos (CQRS-lite no lado de leitura). Dashboard agrega estatísticas; API é uma fachada versionada de Route Handlers; Search Engine começa com `tsvector`/`pg_trgm` do Postgres — sem infra de busca separada por enquanto. |

## Server Actions vs. Route Handlers

- **Server Actions** (`presentation/actions/*.actions.ts`) são o padrão para toda mutação originada da própria UI. Validam com o mesmo schema Zod usado no resolver do React Hook Form, chamam um use-case da camada `application`, e fazem `revalidatePath`/`revalidateTag`. Toda action passa por um wrapper compartilhado `requireRole()`/`requirePermission()` (contexto Platform & Identity).
- **Route Handlers** ficam reservados para: (a) os endpoints versionados do módulo **API**; (b) webhooks (callbacks do UploadThing, rotas do Better Auth); (c) endpoints que o TanStack Query precisa consultar/mutar de componentes client genuinamente interativos (tabela de filtro do Genome Explorer, canvases do React Flow, os simuladores); (d) streaming de arquivo/blob.
- **Leitura por padrão em Server Components**, chamando use-cases de query da camada `application` diretamente (Server-First) — só vira fetch client quando a UI é realmente interativa, e nesse caso o Route Handler chama o **mesmo** use-case, para não duplicar lógica de consulta.
- **Zustand** fica restrito a estado de UI puramente client (sidebar colapsada, seleção não salva no simulador, pan/zoom de grafo) — nunca um cache espelhado de dados de servidor, para não conflitar com o cache do TanStack Query.

## Repository Pattern com Drizzle

- Cada contexto define, no `domain`, um **port** (interface TS) operando sobre entidades de domínio — nunca sobre tipos de linha do Drizzle. Ex.: `SpeciesRepository { findBySlug, search, save, delete }`.
- `infrastructure` implementa: `DrizzleSpeciesRepository implements SpeciesRepository`, usando o client `db` compartilhado + um `SpeciesMapper.toDomain()/toPersistence()` para manter o formato do Drizzle fora do domínio.
- `application` depende só do port, resolvido por uma factory leve por requisição (`createSpeciesRepository()`) — sem container de DI de longa duração (Next.js não tem esse conceito entre requisições).
- Isso permite testar use-cases no Vitest com um repositório fake em memória (sem banco), reservando uma suíte de integração menor para testes que realmente batem no Postgres.

## Qualidade e CI

- ESLint + Prettier + TypeScript strict, `eslint-plugin-boundaries` para a regra de dependência entre camadas.
- CI: lint, typecheck, Vitest, Playwright (smoke), build — configurado na Epic "Platform Setup & Architecture".
- Todo módulo importante deve ter documentação própria (README local ou seção neste documento) — nada deve depender só da memória da conversa entre sessões.
