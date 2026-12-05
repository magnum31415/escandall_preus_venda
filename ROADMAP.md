# ROADMAP.md — Full de ruta

**Estat: proposta pendent d’aprovació.** El document original identifica explícitament una fase 1 de costos d’ingredients i fases posteriors de costos complets i rendibilitat, però no estableix una seqüència completa ni acredita les fases executades. La divisió següent és una proposta, no un estat verificat del projecte. No implica crear un full nou ROADMAP sense aprovació.

| Fase | Objectiu | Dependències | Criteri de sortida |
| --- | --- | --- | --- |
| 0 | Inventari i migració de l’Excel original | Accés a l’Excel i criteris de negoci | Fonts preservades, correspondències i discrepàncies documentades; full VERSIONS creat i registre inicial real verificat |
| 1 | Ingredients, receptes, lots i formats comercials; dashboard inicial | Dades font i unitats validades | Cost d’ingredients per lot i kg de massa inicial verificat; dades incompletes identificades |
| 2 | Producció, minves, personal, energia i costos indirectes | Fase 1 i dades de producció | Criteris d’imputació aprovats; cost complet només amb dades suficients |
| 3 | Preus, marges, rendibilitat i llindar de rendibilitat | Costos validats i preus/IVA confirmats | Càlculs independents coherents; marges i markup diferenciats |
| 4 | Full dedicat SIMULADOR amb selectors, KPI, gràfics dinàmics, comparació d’escenaris i sensibilitat; evolució històrica i optimització | Costos i preus validats; històric suficient per a l’evolució temporal | SIMULADOR conforme a SPEC §18.6.1 i DESIGN §9.7; recàlcul, gràfics, restabliment, notes, compatibilitat .xlsx i regressió verificats; dades originals intactes |

## Gestió interactiva des de ChatGPT

L'Agent IA manté el full de ruta a partir de les converses amb l'Usuari Senior. L'Usuari Senior explica necessitats, prioritza, aprova i valida resultats; no ha d'editar aquest document. L'agent consulta l'estat, proposa el següent pas, executa els canvis aprovats, comprova els resultats i actualitza el seguiment. Utilitza els estats Pendent, En curs, Bloquejat i Completat; registra evidències i decisions sense publicar dades confidencials. Si no té permisos per actualitzar GitHub, lliura el text actualitzat i informa del bloqueig.

## Requisits transversals

- Aplicar `AGENTS.md`, `SPEC.md` i `DESIGN.md` a cada fase.
- Mantenir DASHBOARD i VERSIONS des de la creació de la primera versió vàlida; incorporar el full obligatori SIMULADOR a la fase 4.
- A la fase 1, prioritzar els gràfics d’ingredients previstos a DESIGN.md, apartat 7.3.1; no comparar lots de pesos diferents sense normalitzar.
- Mostrar l’estat del full de ruta al DASHBOARD mitjançant un bloc senzill.
- No marcar una fase completada sense proves. No assignar dates ni responsables sense confirmació.
- Actualitzar l’estat de cada fase només quan hi hagi evidència i aprovació.

## Seguiment inicial

Estat de referència de les fases, segons l'històric VERSIONS consultat el 05/12/2026 en una implementació anterior:

| Fase | Estat | Evidència i comprovacions pendents |
| --- | --- | --- |
| 0 | En curs | Migració i registre de versions documentats; pendent comprovar preservació de les fonts i el fitxer .xlsx oficial. |
| 1 | En curs | Arquitectura multiproducte, ingredients, receptes i quatre gràfics de dashboard registrats; pendent contrast independent i validació visual. |
| 2 | En curs | Motor de costos registrat amb criteris provisionals; pendent validar dades i imputacions. |
| 3 | En curs | Preus, marges i llindar de rendibilitat registrats; pendent validar criteris i càlculs. |
| 4 | En curs | Simulador amb selector, KPI i notes descriptives registrat; pendent verificar el full dedicat amb gràfics dinàmics, compatibilitat, validació financera i visual. |

Aquest seguiment descriu antecedents d'una implementació anterior i no acredita que existeixi una versió .xlsx vàlida segons els requisits actuals. Cal identificar el fitxer oficial i auditar-lo abans de marcar cap fase com a Completat. No publicar dades de negoci ni enllaços privats al repositori.