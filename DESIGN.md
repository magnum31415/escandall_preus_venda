# DESIGN.md — Estàndards visuals i regionals

Normes de presentació, usabilitat i accessibilitat. Els apartats conserven la numeració original. Consultar `SPEC.md` per al significat dels KPI i `AGENTS.md`, apartat 4, per aprovar els canvis.

### 7.3. Visualitzacions
El DASHBOARD podrà incorporar:

- Targetes amb indicadors principals.
- Gràfics comparatius de costos i preus.
- Gràfics de distribució de costos.
- Gràfics de marges comercials.
- Rànquings de rendibilitat.
- Gràfics d'evolució temporal.
- Taules resum.
- Filtres i selectors.
- Semàfors de rendibilitat.
- Alertes visuals.
- Indicadors de desviació respecte als objectius.

### 7.3.1. Gràfics obligatoris i adequació a les dades disponibles
- El DASHBOARD haurà d'incorporar gràfics útils per a la presa de decisions, no únicament targetes KPI i taules.
- Seleccionar els gràfics segons la fase del ROADMAP i la disponibilitat de dades fiables. No inventar dades ni presentar costos parcials com a costos complets.
- Durant la fase 1, proposar com a conjunt inicial: comparació del cost d'ingredients per lot de recepta (barres), distribució del cost per ingredient de cada recepta (barres o anell), comparació de les proporcions normalitzades per ingredient (barres) i resum de l'estat de validació de dades quan es pugui calcular amb criteris documentats.
- Comparar costos per lot només quan els lots siguin comparables; si tenen pesos diferents, prioritzar el cost d'ingredients per kg de massa inicial i indicar-ne la unitat.
- Mostrar l'estat del ROADMAP en un bloc de seguiment senzill; no duplicar-lo amb un gràfic si no aporta valor.
- Prioritzar entre quatre i cinc gràfics inicials, sense imposar una quota quan no hi hagi prou dades fiables.
- A les fases posteriors, proposar gràfics de composició del cost complet, preus de venda, marges, rendibilitat i evolució temporal quan existeixin dades validades.
- Utilitzar gràfics natius de Google Sheets vinculats a dades o taules resum dinàmiques; evitar valors estàtics i duplicacions de dades de negoci.
- Els gràfics hauran d'actualitzar-se quan canviïn les dades font i incorporar nous registres dins dels rangs previstos.
- Cada gràfic haurà de tenir títol descriptiu, unitats, llegenda quan sigui necessària i etiquetes llegibles. En gràfics de distribució, mostrar categories i percentatges quan l'eina ho permeti.
- Mantenir colors consistents per a cada ingredient, recepta i concepte entre gràfics comparables. No utilitzar exclusivament el color per transmetre informació.
- Situar els gràfics en blocs ordenats, sense superposar-los als KPI, taules o altres gràfics; respectar la llegibilitat al 100 % de zoom.
- Validar els rangs d'origen, els totals, els formats regionals, la coherència de les llegendes i l'actualització automàtica. Informar de les limitacions visuals o tècniques no verificades.
- La incorporació de nous indicadors o gràfics i els criteris de càlcul associats seguiran el procediment d'aprovació d'AGENTS.md, apartat 4.


### 7.4. Normes de visualització

- Mantenir una paleta de colors homogènia.
- Mostrar noms i llegendes descriptives.
- Mostrar imports, percentatges i unitats.
- Utilitzar gràfics adequats al tipus d'informació.
- Evitar gràfics redundants.
- Evitar una sobrecàrrega visual.
- Prioritzar la informació rellevant.
- Facilitar la interpretació ràpida dels indicadors.
- No utilitzar escales o representacions que distorsionin la informació.
- Diferenciar clarament resultats favorables i desfavorables.

## 9. Disseny i usabilitat
- Aplicar el principi rector del README: l'Usuari Senior ha de poder fer les operacions habituals sense editar fórmules ni gestionar detalls tècnics.
- Prioritzar una pantalla inicial clara, instruccions breus i recorreguts simples; verificar-los amb l'Usuari Senior.
- Mantenir una identitat visual homogènia.
- Utilitzar una paleta de colors coherent.
- Diferenciar visualment les cel·les manuals de les calculades.
- Diferenciar les capçaleres de les dades.
- Utilitzar formats monetaris, decimals i percentatges coherents.
- Mostrar els imports en euros; qualsevol excepció requerirà l’aprovació explícita de l’usuari (vegeu l’apartat 9.6).
- Mantenir una precisió adequada en els càlculs interns.
- Aplicar arrodoniments en la presentació segons la naturalesa de cada camp.
- Congelar les capçaleres quan sigui necessari.
- Utilitzar filtres a les taules de dades.
- Incorporar validacions de dades.
- Utilitzar llistes desplegables quan sigui convenient.
- Evitar cel·les combinades a les taules de dades.
- Protegir les fórmules i els rangs crítics quan sigui possible.
- Utilitzar format condicional per identificar errors i desviacions.
- Evitar informació tècnica innecessària.
- Mantenir els noms dels fulls i les capçaleres coherents.
- Mantenir l'idioma existent del document, llevat que l'usuari indiqui el contrari.

### 9.1. Llegibilitat i accessibilitat visual
La llegibilitat és un requisit obligatori. El document ha de resultar còmode de llegir per a persones amb dificultats de visió, sense necessitat d'ampliar constantment el zoom.

| Element | Mida de lletra |
| --- | --- |
| Títols principals | 24 pt com a mínim |
| Títols de secció | 18–20 pt |
| Capçaleres de taules | 14–16 pt |
| Dades de les taules | 14 pt com a mínim |
| Indicadors principals (KPI) | 28–36 pt |
| Llegendes i etiquetes dels gràfics | 14 pt com a mínim, quan l'eina ho permeti |
| Textos secundaris | 12 pt com a mínim |

- Utilitzar una tipografia sans-serif clara i homogènia, preferentment Arial.
- Prioritzar la llegibilitat sobre la densitat d'informació.
- Aplicar un contrast mínim de 4,5:1 entre text i fons, també als textos secundaris.
- Evitar textos grisos massa clars, tipografies estretes i textos excessivament petits.
- Establir una alçada orientativa mínima de 32 píxels per a les files de dades i 44 píxels per a les capçaleres, ampliant-les quan calgui.
- Ajustar l'amplada de les columnes al contingut i activar l'ajustament de text quan sigui necessari.
- Evitar textos tallats, superposats o que envaeixin altres cel·les.
- No reduir la mida de lletra per encabir més informació: reorganitzar la presentació o ampliar l'espai disponible.
- No transmetre informació exclusivament mitjançant colors; complementar els estats amb text, signes o símbols descriptius.

### 9.2. Identitat visual corporativa
El document ha de tenir l'aparença d'una aplicació professional de gestió financera, amb un estil modern, elegant, coherent i fàcil d'utilitzar.

Paleta de referència:

| Ús | Color | HEX |
| --- | --- | --- |
| Títols principals | Blau marí | #173650 |
| Capçaleres de taula | Blau corporatiu | #244B69 |
| Text principal | Blau grisós molt fosc | #172B3B |
| Fons principal | Blanc | #FFFFFF |
| Files alternes | Gris blavós clar | #EDF3F7 |
| Totals i subtotals | Blau clar | #D7E5EF |
| Entrada manual | Groc molt clar | #FFF4D6 |
| Camps calculats | Verd grisós clar | #E8F0E9 |
| Resultat favorable | Verd fosc | #166534 |
| Advertiment | Ambre fosc | #92400E |
| Error o resultat desfavorable | Vermell fosc | #B91C1C |


- Utilitzar text blanc sobre les capçaleres de blau fosc i text fosc sobre els fons clars.
- Mantenir el mateix significat dels colors a tots els fulls i gràfics.
- No utilitzar colors decoratius que dificultin la lectura o la interpretació financera.
- Incorporar una llegenda de les cel·les manuals, calculades i dels estats quan sigui útil.
- Aplicar la paleta sense alterar les dades ni els criteris econòmics.

### 9.3. Presentació professional de les taules
- Presentar les taules amb capçaleres destacades, en negreta i amb contrast elevat.
- Aplicar colors alterns a les files de dades mitjançant les funcionalitats natives de Google Sheets, sempre que sigui possible.
- Diferenciar les cel·les manuals i calculades sense perdre la llegibilitat ni la coherència de les files alternes.
- Destacar els totals i subtotals amb negreta, fons diferenciat i una separació visual clara.
- Alinear els textos a l'esquerra i els imports, quantitats i percentatges a la dreta.
- Mantenir una precisió decimal coherent per a cada tipus de dada, sense alterar la precisió interna de les fórmules.
- Utilitzar vores fines i discretes només quan facilitin la lectura; evitar quadrícules visualment carregades.
- Congelar les capçaleres i, en taules amples, les columnes identificatives quan sigui convenient.
- Incorporar filtres a les taules de dades i mantenir visibles les etiquetes i unitats.
- Separar visualment les seccions amb espais adequats i evitar files buides dins de les taules de dades.
- Ocultar les línies de quadrícula dels fulls de presentació i de dades quan les taules disposin d'una estructura visual pròpia.
- Garantir que els desplegables, filtres i notes descriptives continuen sent accessibles.

### 9.3.1. Alternança cromàtica de les files (zebra striping)
  L'alternança de colors és obligatòria a totes les taules de dades, inclosos els fulls nous i les taules existents. Ha de facilitar el seguiment horitzontal de tota la fila, no únicament de les columnes informatives.

Paleta obligatòria per a les files de dades (la numeració comença a la primera fila de dades, excloent la capçalera):

| Tipus de cel·la             | Fila senar | Fila parella |
| --------------------------- | ---------- | ------------ |
| Informativa o de referència | #FFFFFF    | #EDF3F7      |
| Entrada manual              | #FFF4D6    | #F5E5B5      |
| Calculada                   | #E8F0E9    | #D5E4D7      |

- Aplicar les dues tonalitats de cada categoria amb la mateixa paritat a totes les columnes d'una taula, incloses les cel·les amb desplegables, dates, imports i fórmules.
- No donar per complert el requisit si l'alternança només és visible a la columna FONT o en altres columnes sense color semàntic.
- Mantenir la diferenciació entre entrada manual, camp calculat i camp informatiu, sense sacrificar l'alternança de files.
- Les capçaleres, totals, subtotals i alertes significatives conservaran els seus formats específics; les alertes hauran d'incloure també un indicador textual.
- Prioritzar regles de format condicional natives basades en la paritat de la fila relativa a la primera fila de dades i aplicades per blocs de columnes segons la seva funció. Evitar formats de fons fixos que anul·lin l'alternança i evitar conflictes amb regles d'alerta existents.
- Quan les cel·les d'una mateixa columna tinguin funcions diferents, adaptar la regla al tipus real de camp o separar els rangs de format sense modificar les dades.
- Garantir que l'alternança es manté quan s'insereixen, ordenen, filtren o afegeixen registres; no imposar formats que alterin les fórmules, validacions o desplegables.
- Aplicar el criteri a CONFIGURACIO, INGREDIENTS, RECEPTES, RECEPTES_DETALL, PRODUCTES, VERSIONS i a les seccions tabulars de FONT_BLANCA i FONT_NEGRA, així com a les taules del DASHBOARD quan sigui pertinent.
- Verificar el contrast mínim de 4,5:1 entre text i fons i mantenir una llegenda de les categories de cel·les quan sigui útil.
- En la validació visual, comprovar com a mínim dues files consecutives de cada categoria, la continuïtat de l'alternança en tota l'amplada de cada taula i el comportament amb nous registres. Si no es pot verificar la visualització real, indicar-ho explícitament.


### 9.4. Presentació del DASHBOARD i dels escandalls

- Organitzar el DASHBOARD en blocs temàtics amb una jerarquia visual clara.
- Presentar els KPI principals amb targetes grans, etiquetes descriptives, unitats i valors fàcilment llegibles.
- Donar protagonisme al cost per kg, al cost total, al preu de venda i al marge comercial quan les dades permetin calcular-los.
- Mostrar gràfics amb títols, llegendes, etiquetes i unitats llegibles, sense sobrecàrrega visual.
- Utilitzar la mateixa paleta per representar un mateix concepte en tots els gràfics.
- Evitar gràfics 3D, efectes decoratius i escales enganyoses.
- Presentar els escandalls amb subtotals per categoria de cost i un total final clarament destacat.
- Distingir visualment els resultats validats, provisionals i incomplets, amb una etiqueta textual.

### 9.5. Validació visual obligatòria i manteniment
- Aplicar aquests requisits a tots els fulls funcionals, nous i existents, en la següent versió aprovada que inclogui la millora visual.
- Preservar les fonts originals i les versions anteriors; no alterar les seves dades ni fórmules.
- En cada nova modificació, verificar que els fulls afectats compleixen els estàndards visuals i mantenen una identitat homogènia.
- Comprovar les mides de lletra, el contrast, les amplades de columna, les alçades de fila, l'alineació i els formats numèrics.
- Revisar, quan sigui tècnicament possible, la presentació real a Google Sheets amb un zoom del 100 %.
- Comprovar que no hi ha textos tallats ni gràfics o elements superposats.
- Verificar que els colors alterns, les capçaleres i els formats es mantenen en incorporar nous registres.
- Prioritzar formats natius i operacions per lots sobre formats manuals repetitius que penalitzin el rendiment.
- Comprovar mitjançant proves de regressió que la millora visual no modifica dades, fórmules, resultats, validacions ni dependències.
- Si una limitació tècnica impedeix complir o verificar algun requisit visual, documentar-la explícitament en l'informe de finalització.
- No considerar la validació visual completada si no s'han executat les comprovacions corresponents.
- Incloure les millores visuals en la proposta de canvi, el commit i el registre VERSIONS, seguint el procediment d'aprovació establert a AGENTS.md, apartat 4.

### 9.6. Configuració regional i formats de dades
  La configuració regional i els formats següents són obligatoris per a tots els fulls, inclosos DASHBOARD, VERSIONS i els fulls de nova creació.
- Establir la configuració regional de Google Sheets a Espanya (es_ES).
- Establir la zona horària a Europe/Madrid, respectant automàticament els canvis d'hora d'estiu i d'hivern.
- Mostrar les dates en format dd/MM/yyyy (exemple: 02/12/2026).
- Mostrar les hores en format de 24 hores HH:mm:ss (exemple: 19:30:00).
- Mostrar les dates amb hora en format dd/MM/yyyy HH:mm:ss (exemple: 02/12/2026 19:30:00), també al full VERSIONS.
- Utilitzar l'euro (EUR, €) com a moneda del document. Qualsevol excepció requerirà l'aprovació explícita de l'usuari.
- Utilitzar la coma com a separador decimal i el punt com a separador de milers.
- Mostrar els imports monetaris amb el símbol € després de l'import i dos decimals per defecte (exemple: 1.250,50 €).
- Mostrar els percentatges amb coma decimal (exemple: 25,50 %).
- Permetre més decimals als costos unitaris i per quilogram quan sigui necessari per garantir la precisió dels escandalls (exemple: 4,3520 €/kg).
- Mantenir les dates, els imports i els percentatges com a valors natius, no com a text, perquè es puguin ordenar, filtrar i utilitzar en càlculs.
- Aplicar els formats regionals a les taules, KPI, totals, subtotals, gràfics i notes descriptives quan sigui aplicable.
- No alterar la precisió interna dels càlculs ni convertir imports d'altres monedes sense un criteri de conversió aprovat.
- Verificar la configuració regional, la zona horària i els formats després de cada modificació. Si un canvi regional pot afectar fórmules, dates o interpretació de dades, analitzar-ne l'impacte i executar proves de regressió.


### 9.7. Disseny del full SIMULADOR

- Concentrar tots els controls, KPI i gràfics de simulació al full dedicat SIMULADOR, separat del DASHBOARD.
- Organitzar la pantalla en blocs de selecció, paràmetres manuals, resultats i gràfics; utilitzar instruccions breus i desplegables accessibles per a l'Usuari Senior.
- Diferenciar clarament entrades manuals, valors de referència i resultats calculats; aplicar les normes de llegibilitat, colors i formats dels apartats 9.1–9.6.
- Mostrar targetes KPI grans amb cost unitari, preu sense IVA, benefici unitari i marge comercial quan les dades siguin suficients.
- Incorporar gràfics dinàmics de comparació entre l'escenari de referència i el simulat i de composició dels costos; incorporar gràfics de sensibilitat del marge respecte al preu i de llindar de rendibilitat quan les dades validades ho permetin.
- Vincular els gràfics a fórmules o rangs calculats que s'actualitzin automàticament en modificar selectors i paràmetres. Utilitzar gràfics compatibles amb Excel (.xlsx) i Google Sheets en mode Office.
- Mostrar títols, unitats, llegendes i etiquetes llegibles, sense superposicions; diferenciar escenaris i alertes també mitjançant text.
- Incorporar una manera senzilla de restablir els paràmetres de referència, sense exigir scripts ni editar fórmules.
- Verificar les notes descriptives, els selectors, l'actualització dels KPI i gràfics, el restabliment i la llegibilitat al 100 %; documentar qualsevol limitació de compatibilitat o validació visual.

## Presentació del full VERSIONS

- Congelar les capçaleres i aplicar la paleta i l’alternança de files definides en aquest document.
- Destacar la versió activa i diferenciar els estats amb text, no només amb colors.
- Aplicar els formats regionals de l’apartat 9.6 i garantir la llegibilitat dels enllaços i desplegables.
- L’estructura funcional és a SPEC.md, apartat 5.