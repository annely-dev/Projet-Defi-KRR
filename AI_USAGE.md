# Declaration of Generative AI Usage

In accordance with the course instructions (`Homework/index.html`), this file transparently declares how Generative AI tools were used in the creation of this homework submission.

## Tools Used

- **Antigravity** (agentic coding and reasoning assistant powered by Google Gemini) was used interactively within the local workspace.

## Scope of AI Assistance

1. **Ontology & Vocabulary Design (`src/voc/*.ttl`)**:
   - Assisted in structuring the seven modular ontologies (`allen.ttl`, `rcc.ttl`, `places.ttl`, `capabilities.ttl`, `machines.ttl`, `events.ttl`, `itineraries.ttl`) starting from the course-provided starter ontologies (`mont.ttl`, `cap.ttl`, `rcc.ttl`) and course exercises (`Exercises/3`, `4`, `5`).
   - Helped design the n-ary fluent pattern (`ev:LocationState`, `ev:HoldingState`, `ev:AvailabilityState`) and the coarse Allen+ / RCC8+ super-property hierarchies (`allen:temporallyIntersects`, `allen:subIntervalOf`, `rcc:o`, `rcc:p`, `rcc:pp`, `rcc:dr`, `rcc:c`) to maximize deductive power within positive Horn PIE rules.

2. **Programmatic Generation & Mathematical Verification of Rules (`src/rules/rules.pie`)**:
   - Used Python scripts to compute the exact 13&times;13 Allen Interval Algebra composition table from interval endpoint semantics and to verify the 8&times;8 RCC8 composition table against inverse symmetry, identity, and full associativity ($8^3 = 512$ triples), then generate the corresponding GraphDB `.pie` rules without manual transcription errors.
   - Authored the domain rules for SAREF4SYST connections, capability inheritance, pick/hold/move/release reasoning, co-location, and itinerary crossing/collision detection.

3. **Example Knowledge Graph, Validation &amp; Documentation (`src/kg.ttl`, `src/queries/competency_questions.rq`, `doc/`, `README.md`)**:
   - Assisted in authoring the IT'm Factory and Espace Fauriel example RDF dataset (`src/kg.ttl`) ensuring 100% class/property coverage.
   - Built an automated validation script (using `rdflib` and a custom GraphDB-compatible PIE forward-chaining engine in a scratch virtual environment) to verify Turtle syntax, PIE syntax, 0 Allen/RCC8 JEPD conflicts across the 7,404-triple closure, 24 fresh deductive inferences, and all 6 required SPARQL competency questions.
   - Generated the offline HTML documentation under `doc/` directly from the `.ttl` ontology files so that all term tables, labels, comments, domains, and ranges stay synchronized with the source vocabularies.

## Review & Responsibility

All generated ontologies, rules, knowledge graph triples, SPARQL queries, and documentation files were verified programmatically and inspected for alignment with the course specifications before delivery.
