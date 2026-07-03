# Dragon Genome Institute — Modelo de Domínio

> Cobre as entidades da **Fase 1** (fundação: Species Database, Genome Database, Genome Explorer, e o schema que os sustenta) e aponta o que fica para a Fase 2. Cada entidade rastreia diretamente uma ou mais seções do [DRAGON_CREATION_PROTOCOL.md](DRAGON_CREATION_PROTOCOL.md) (DCP).

## Decisões de modelagem

- **`Individual` é uma entidade única.** O brief original sugeria "Individual/Specimen" e "GenomeRecord" como conceitos separados, mas os campos do DCP §19 (Genome ID, sexo, data de nascimento, medidas, status) são atributos do próprio indivíduo — uma segunda tabela paralela só duplicaria dados e arriscaria divergência. O módulo **Genome Database** é o catálogo/CRUD sobre `Individual`, não uma tabela adicional.
- **`Allele.dominanceType` é enum estruturado desde a Fase 1** (Dominant/Recessive/Codominant/Incomplete) — não texto livre — porque os simuladores de Fase 2 (Genome Simulator, Mutation Simulator) precisam fazer contas de tipo Punnett square sem quebrar o schema depois.
- **`AuditLog` nasce na Fase 1** (tabela + hook de escrita nas mutações), mesmo a UI de navegação sendo Fase 2 — não é possível auditar o passado se a captura não começar desde o início.
- **`Habitat` é geometricamente agnóstico na Fase 1** (sem coluna de geometria) até a decisão real-vs-mundo-fictício do MapLibre ser tomada (ver ROADMAP.md, módulo Maps).
- **Parentesco modelado como `motherId`/`fatherId`** (dois FKs nullable em `Individual`) — suficiente para a Fase 1. Casos de reprodução exótica (DCP §10 permite qualquer mecanismo cientificamente justificado, ex. partenogênese já funciona com FK nulo; paternidade múltipla numa mesma ninhada não caberia nesse modelo) ficam registrados aqui como extensão futura, não resolvidos agora.

## Taxonomic Registry

### `Taxon` (P1)
Um nível da hierarquia Kingdom→Genus (Species é tabela própria, não uma linha de Taxon).
- `id`, `rank` (enum: Kingdom/Phylum/Class/Order/Family/Genus), `name`, `parentTaxonId` (self-FK, nulo só em Kingdom), `description`, `evolutionaryContext` (racional do DCP §3 neste nível).
- Relações: árvore self-referencial (1–N filhos); `Species.genusId → Taxon.id` (rank=Genus).

### `Species` (P1) — aggregate root
O "molde" em nível de espécie do qual todo indivíduo herda.
- `id`, `genusId` FK, `scientificName` (binomial, único), `commonName`, `slug` (único), `authorshipCitation`, `descriptionSummary`, `discoveryNarrative`, `conservationStatusCurrent` (denormalizado, fonte real é `ConservationAssessment`), `curationStatus` (enum editorial: Draft/InReview/Published/Archived — **não confundir** com o status de conservação biológico), `heroImageMediaId` FK nullable, `createdBy`/`updatedBy`, timestamps.
- Relações: N–1 Taxon(Genus); 1–N Subspecies, AnatomySystem, Gene, LifeStageDefinition, ConservationAssessment, Individual, MediaAsset; 1–1 FlightProfile, RespiratorySystem, CombustionSystem, ReproductionProfile, EcologyProfile; N–M Habitat.

### `Subspecies` (P1)
Opcional (DCP: "quando existir"), leve — documenta só as diferenças em relação à Species.
- `id`, `speciesId` FK, `scientificName` (trinomial), `commonName`, `distinguishingTraits`, `description`.

### `Individual` (P1) — registro científico (DCP §19)
- `id`, `genomeId` (código de registro único, formato a decidir — ver ROADMAP.md), `speciesId` FK, `subspeciesId` FK nullable, `sex` (enum), `birthDate` nullable + `birthDatePrecision` (exact/estimated/unknown), `currentLifeStage` (enum, casado com `LifeStageDefinition` da espécie), `weightKg`, `lengthM`, `wingspanM` (valores reais do indivíduo, podem fugir da faixa da espécie), `habitatId` FK nullable, `genomeStatus` (enum: Provisional/Verified/UnderReview/Archived/DeceasedDocumented/Disputed), `conservationStatusOverride` nullable, `motherId`/`fatherId` (self-FK nullable), `registeredBy` FK, `registryDate`, `notes`.
- Relações: N–1 Species/Subspecies; self-FK de parentesco; 1–N IndividualAllele; N–1 Habitat.

## Genetics & Heredity

### `Gene` (P1)
Catálogo genético em nível de espécie (DCP §9: Wing Size Gene, Fire Gland Gene etc.).
- `id`, `speciesId` FK, `name`, `symbol`, `category` (enum: WingSize/Horn/ScalePigmentation/FireGland/MuscleDensity/EyeColor/Other), `description`, `evolutionaryRationale`.
- Relações: 1–N Allele.

### `Allele` (P1)
- `id`, `geneId` FK, `name`, `dominanceType` (enum: Dominant/Recessive/Codominant/Incomplete), `phenotypeEffect`, `isWildType`, `populationFrequency` nullable.

### `Mutation` (P1, DCP §16)
- `id`, `alleleId` FK, `mutationType` (enum: Natural/Environmental/Genetic/Spontaneous/Hereditary), `description`, `firstObservedInIndividualId` FK nullable, `isHeritable`, `status` enum.

### `IndividualAllele` (P1) — genótipo
Join `(individualId, geneId, maternalAlleleId, paternalAlleleId)`. Alimenta a exibição de genótipo no Genome Database e, depois, os módulos de Genetics/Simuladores.

## Physiology & Reproduction (tabelas na Fase 1, ferramentas de UI na Fase 2)

### `AnatomySystem` (P1)
Uma linha por sistema anatômico por espécie.
- `id`, `speciesId` FK, `systemType` (enum: Skeletal/Muscular/Respiratory/Digestive/Nervous/Circulatory/Reproductive/Integumentary/Sensory), `description`, `keyAdaptations`, `evolutionaryRationale`.

### `FlightProfile` (P1, 1–1 com Species) — DCP §6
`wingspanRange`, `bodyMassRange`, `pectoralMuscleDescription`, `wingShape`, `cruiseSpeed`, `maxSpeed`, `cruiseAltitude`, `maxAltitude`, `energyExpenditure`, `canFly`, `launchMethod`, `landingMethod`.

### `RespiratorySystem` (P1, 1–1) — DCP §7
`gasExchangeMechanism`, `lungCapacity`, `ventilationRate`, `altitudeAdaptation`, `flightAdaptation`.

### `CombustionSystem` (P1, 0–1) — DCP §8, o diferencial da fisiologia do fogo
`hasCombustion`, `fuelGasComposition`, `glandDescription`, `storageMechanism`, `ignitionMechanism`, `flameTemperatureRange`, `energyCostPerUse`, `biologicalRisks`, `refractoryPeriod`.

### `LifeStageDefinition` (P1) — DCP §11
8 linhas por espécie: `speciesId`, `stage` (enum: Embryo/Hatchling/Juvenile/Subadult/Adult/PrimeAdult/Elder/Ancient), `ageRangeDescription`, `anatomicalDifferences`, `weightRange`, `lengthRange`, `capableOfFlight`.

### `ReproductionProfile` (P1, 1–1) — DCP §10
`sexualMaturityAge`, `fertilePeriodDescription`, `matingBehavior`, `fertilizationType`, `gestationType` (Viviparous/Oviparous/Ovoviviparous), `gestationOrIncubationPeriod`, `clutchSizeRange`, `eggDescription`, `embryonicDevelopmentDescription`, `parentalCareDescription`.

## Ecology & Geography (tabelas na Fase 1, ferramentas ricas na Fase 2)

### `EcologyProfile` (P1, 1–1) — DCP §12+13 (Diet entra aqui, já que não é módulo próprio na lista de 28)
`habitatDescription`, `climate`, `dietType` (enum: Herbivore/Carnivore/Omnivore/Piscivore/Scavenger/ApexPredator), `huntingMethod`, `migrationPattern`, `territorySizeDescription`, `parasites`, `diseases`.

### `SpeciesInteraction` (P1)
M:M self-referencial em Species: `(speciesId, relatedSpeciesId, interactionType: Predator/Prey/Competitor/Symbiont/ParasiteHost)`. Alimenta grafos de rede ecológica na Fase 2.

### `Habitat` (P1)
Reutilizável entre espécies: `id`, `name`, `biomeType`, `altitudeRange`, `temperatureRange`, `availableResourcesDescription`. M:M via `SpeciesHabitat(speciesId, habitatId, isPrimary)`.

### `ConservationAssessment` (P1 mínimo / histórico completo em P2) — DCP §18
`id`, `speciesId` FK, `status` (enum: Common/Stable/Vulnerable/Endangered/CriticallyEndangered/ExtinctInWild/Extinct), `assessedDate`, `assessedBy`, `populationEstimate`, `populationTrend`, `threats`, `notes`. `Species.conservationStatusCurrent` denormaliza a linha mais recente.

### `DistributionArea` (P2)
Tabela com geometria (GeoJSON em `jsonb`, ou PostGIS se o host suportar — decisão em aberto) para o MapLibre. A Fase 1 mantém `Habitat`/`Species` sem geometria de propósito.

## Scholarship & Media / Platform & Identity

### `MediaAsset` (stub P1, módulo completo P2)
`id`, `ownerType` (Species/Individual/ResearchPaper), `ownerId`, `s3Url`, `mimeType`, `caption`, `altText`, `category` (Photo/Illustration/Diagram/Skeletal/DistributionMap), `uploadedBy`.

### `ResearchPaper` (P2)
`id`, `title`, `abstract`, `contentRichText` (Tiptap JSON), `authorIds` M:M Users, `relatedSpeciesIds`/`relatedIndividualIds` M:M, `status` (Draft/UnderReview/Published).

### `UserProfile` (P1, mínimo)
`userId` → usuário do Better Auth, `displayName`, `role` (enum: Visitor/Researcher/Curator/Administrator), `institutionAffiliation`. Matriz de permissão fina por recurso é Fase 2 (módulo Permissions) — a Fase 1 entrega só o mecanismo.

### `AuditLog` (write-path P1, UI de navegação P2)
`entityType`, `entityId`, `action`, `diff`, `actorId`, `timestamp`.

## O que fica para a Fase 2 (sem tabela ainda)

`DistributionArea` (geometria real), `ResearchPaper`, histórico completo de `ConservationAssessment`, matriz de `Permission` granular, `NotificationPreference`, extensões de `BehaviorProfile` dedicado (Behavior hoje é texto implícito no `EcologyProfile`/species summary), entidades de simulação (`SimulationRun`/`SimulationResult` para Genome/Mutation Simulator).
