# Industrial robot environment model

- `src/voc/` : one Turtle file per module
- `src/rules/rules.pie` : generic rules, main Allen and RCC8 compositions, then factory rules (the other compositions are tables in `allen.ttl` and `rcc.ttl`)
- `src/kg.ttl` : example data (two AGVs crossing in the factory aisle, one robot going from room 224 to the stairs)
- `src/queries/competency_questions.rq` : the 6 competency questions and 5 checks
- `doc/index.html` : documentation

In GraphDB: create a repository with `rules.pie` as custom ruleset, import the files of `src/voc/`, then `src/kg.ttl`, and run the queries one at a time.

Limits: times are given as Allen relations (no comparison of clock values); absence of information is checked with SPARQL queries because the rules have no negation; "a direct downstream machine implies a connection" is modelled in the other direction (a connection implies `mont:feeds`).
