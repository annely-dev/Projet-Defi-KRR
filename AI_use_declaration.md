AI USE DECLARATION

1. Declaration: We used Gemini 4 Neon (Nino) and Claude Sonnet 5.5 (Anne-Ly)

2. Tools used: Nino used Google Antigravity and Anne-Ly used Claude, both worked on the whole project.

3. For the properties in the .ttl files, we used the documentation for Allen, RCC8, capability ontology here: [https\://www\.emse.fr/\~zimmermann/Teaching/KRR/Homework/cap.ttl](https://www.emse.fr/~zimmermann/Teaching/KRR/Homework/cap.ttl), [https\://www\.emse.fr/\~zimmermann/Teaching/KRR/Homework/rcc.ttl](https://www.emse.fr/~zimmermann/Teaching/KRR/Homework/rcc.ttl), [https\://www\.emse.fr/\~zimmermann/Teaching/KRR/allen.html](https://www.emse.fr/~zimmermann/Teaching/KRR/allen.html) to have a first set of properties, then Gemini Neon converted the properties we gave it into .ttl files. It also generated more properties and we selected the relevant ones.
     
   After that based on the properties we wrote rules in natural language and gave them to Gemini Neon to generate the rules.pie file. It augmented with new rules and we selected the most relevant ones.
     
   For the kg file we got inspiration from the description of the ITM Factory here: [https\://ci.mines-stetienne.fr/kg/itmfactory/itm](https://ci.mines-stetienne.fr/kg/itmfactory/itm). We put all 7 different ontologies modules, using the links, and we wrote the scenario in natural language which gemini converted into kg.ttl.
     
   We gave the competency questions to Gemini Neon and it generated the file competency_questions.rq, which we tested with GraphDB in an online demo sandbox.
     
4. For the /doc we gave all the files to Claude Sonnet 5.5 to generate the html pages and we checked that everything was clear and correct, and aligned to the ttl and pie files.

5. Claude summarized everything in the READ_ME.md using the git repo.
