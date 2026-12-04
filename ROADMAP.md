# ROADMAP.md — Full de ruta

**Estat: proposta pendent d’aprovació.** El document original identifica explícitament una fase 1 de costos d’ingredients i fases posteriors de costos complets i rendibilitat, però no estableix una seqüència completa ni acredita les fases executades. La divisió següent és una proposta, no un estat verificat del projecte. No implica crear un full nou ROADMAP sense aprovació.

| Fase | Objectiu | Dependències | Criteri de sortida |
| --- | --- | --- | --- |
| 0 | Inventari i migració de l’Excel original | Accés a l’Excel i criteris de negoci | Fonts preservades, correspondències i discrepàncies documentades; full VERSIONS creat i registre inicial real verificat |
| 1 | Ingredients, receptes, lots i formats comercials; dashboard inicial | Dades font i unitats validades | Cost d’ingredients per lot i kg de massa inicial verificat; dades incompletes identificades |
| 2 | Producció, minves, personal, energia i costos indirectes | Fase 1 i dades de producció | Criteris d’imputació aprovats; cost complet només amb dades suficients |
| 3 | Preus, marges, rendibilitat i llindar de rendibilitat | Costos validats i preus/IVA confirmats | Càlculs independents coherents; marges i markup diferenciats |
| 4 | Simulacions, evolució històrica i optimització | Dades i històric suficients | Escenaris sense alterar originals; regressió i rendiment verificats |

## Gestió interactiva des de ChatGPT

L'Agent IA manté el full de ruta a partir de les converses amb l'Usuari Senior. L'Usuari Senior explica necessitats, prioritza, aprova i valida resultats; no ha d'editar aquest document. L'agent consulta l'estat, proposa el següent pas, executa els canvis aprovats, comprova els resultats i actualitza el seguiment. Utilitza els estats Pendent, En curs, Bloquejat i Completat; registra evidències i decisions sense publicar dades confidencials. Si no té permisos per actualitzar GitHub, lliura el text actualitzat i informa del bloqueig.

## Requisits transversals

- Aplicar `AGENTS.md`, `SPEC.md` i `DESIGN.md` a cada fase.
- Mantenir DASHBOARD i VERSIONS des de la creació de la primera versió vàlida.
- A la fase 1, prioritzar els gràfics d’ingredients previstos a DESIGN.md, apartat 7.3.1; no comparar lots de pesos diferents sense normalitzar.
- Mostrar l’estat del full de ruta al DASHBOARD mitjançant un bloc senzill.
- No marcar una fase completada sense proves. No assignar dates ni responsables sense confirmació.
- Actualitzar l’estat de cada fase només quan hi hagi evidència i aprovació.

## Seguiment inicial

Totes les fases: **estat pendent de verificar**. Cal identificar la versió activa i revisar el document existent abans d’establir l’estat real.