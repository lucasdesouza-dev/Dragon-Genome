# Dragon Genome Institute — Design System (escopo)

> Este documento define a **direção** e o **escopo** do Design System. A implementação em tokens/componentes concretos é trabalho da Epic "Design System" (Fase 1) no Linear — ver [LINEAR_STRUCTURE.md](LINEAR_STRUCTURE.md).

## O que este produto NÃO é

Não é uma wiki, não é um RPG, não é uma Pokédex, não é um jogo. É um **software científico**. A referência visual **não** é House of the Dragon.

## Direção visual

Inspiração: National Geographic, Nature/Science journals, NASA, museus de história natural, laboratórios modernos, centros de pesquisa, paleontologia, genética.

A interface deve transmitir: ciência, pesquisa, tecnologia, natureza, biologia, sofisticação, minimalismo — uma interface premium usada por pesquisadores de verdade.

## O que a Epic "Design System" precisa definir

1. **Tokens** — paleta de cor (light/dark) sobre Tailwind v4, escala tipográfica editorial (uma família serifada/display para nomes científicos e títulos de dossiê, uma sans para UI), espaçamento, raio, elevação.
2. **Inventário de componentes core (átomos/moléculas)** — botões, inputs, badges de `ConservationStatus` e `GenomeStatus`, campos de formulário integrados a React Hook Form + Zod, sobre a base do shadcn/ui + Radix.
3. **Componentes compostos (organismos/templates)** — data table (para o Genome Explorer), template de "dossiê científico" (páginas de detalhe de Species/Individual), shell de navegação (sidebar/topbar), estados padrão de vazio/carregando/erro.
4. **Motion** — presets de Framer Motion (transições de página, reveal de seções), com fallback de `prefers-reduced-motion`. Movimento deve ser sutil e funcional, nunca decorativo/game-like.
5. **Acessibilidade** — auditoria WCAG AA, navegação por teclado, contraste.
6. **Documentação viva** — uma página de style guide catalogando todos os componentes e seus estados, para não depender de memória de conversa.

## Princípios

- Atomic Design (átomos → moléculas → organismos → templates → páginas), com os componentes reutilizáveis vivendo em `/shared/design-system` e composições específicas de módulo em `presentation/` de cada módulo.
- Todo componente novo reutilizável precisa nascer em `/shared/design-system`, nunca duplicado dentro de um módulo.
- Zustand só para estado de UI local (nunca espelha dados de servidor — ver [ARCHITECTURE.md](ARCHITECTURE.md)).
