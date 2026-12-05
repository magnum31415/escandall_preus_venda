# SPEC.md — Especificació funcional i financera

Defineix què ha de construir el projecte. Els apartats mantenen la numeració original. El procediment d’aprovació de l’apartat 4 es troba a `AGENTS.md`. La presentació visual es regeix per `DESIGN.md`; les fases es proposen a `ROADMAP.md`.

## 2. Objectiu del projecte

Aplica el principi rector del README: conservar les funcionalitats útils de l'Excel creat per l'Usuari Senior i facilitar-ne l'evolució sense exigir coneixements tècnics.
Desenvolupar i mantenir una eina professional de gestió de costos, escandalls, rendibilitat i preus de venda mitjançant documents Microsoft Excel (.xlsx) emmagatzemats a Google Drive.

Els objectius principals són:

- Conèixer el cost real dels productes.
- Identificar els diferents components dels costos.
- Determinar preus de venda.
- Calcular marges comercials.
- Analitzar la rendibilitat dels productes.
- Identificar productes poc rendibles.
- Simular variacions de costos i preus.
- Facilitar la presa de decisions empresarials.
- Automatitzar els càlculs.
- Garantir la traçabilitat de les modificacions.
- Facilitar l'ús i el manteniment del document.

### 2.1. Identificació i ubicació del document

- **Plataforma d'emmagatzematge:** Google Drive.
- **Plataforma d'edició i consulta:** Microsoft Excel o Google Sheets en mode d'edició de fitxers Office.
- **Format oficial obligatori:** Microsoft Excel (.xlsx).
- **Document de referència inicial:** `Excel original aportat per l'Usuari Senior`.
- **Nom base:** `Escandall costos i preus de venda`.
- **Versió inicial:** `v1.0`.
- **Nom complet inicial:** `Escandall costos i preus de venda v1.0.xlsx`.
- **Carpeta de destinació a Google Drive:** Pendent de definir.
- **Google Drive Folder ID:** Pendent de definir.

Crear el document inicial en format Excel (.xlsx), prèvia aprovació i comprovació que no existeix una versió vàlida del projecte o que se n'ha aprovat explícitament el reinici.

Totes les versions han de conservar l'extensió .xlsx. No convertir-les al format natiu de Google Sheets ni al format antic .xls. Prioritzar fórmules, gràfics, formats, notes i validacions compatibles amb Microsoft Excel i Google Sheets. Comprovar la compatibilitat i la preservació de les funcionalitats després de cada modificació; documentar les limitacions i demanar aprovació abans d'introduir funcionalitats incompatibles.

Totes les versions del document s'hauran de crear i conservar dins de la mateixa carpeta de Google Drive. Cal confirmar la carpeta de destinació abans de crear el document inicial.

El document Excel original es conservarà intacte com a font de referència.

El procediment de creació, modificació, versionat i retenció es regirà per `AGENTS.md`, apartat 4.

## 5. Full VERSIONS
El document haurà de contenir obligatòriament un full anomenat:

VERSIONS

Aquest full actuarà com a registre històric de les modificacions del document.

Les versions s'ordenaran sempre de més nova a més antiga.

### 5.1. Estructura

| Camp | Descripció |
| --- | --- |
| VERSIÓ | Número de versió |
| DATA | Data i hora de la modificació |
| TIPUS | MAJOR o MINOR |
| COMMIT | Descripció breu del canvi |
| DESCRIPCIÓ | Explicació detallada |
| FULLS AFECTATS | Fulls modificats |
| VALIDACIÓ | Resultat de les comprovacions |
| ESTAT | Activa, disponible o retirada |
| ENLLAÇ | Enllaç al fitxer Excel (.xlsx) corresponent a Google Drive |



### 5.2. Normes

- Afegir un registre per cada nova versió vàlida.
- Situar la versió més recent a la primera fila de dades.
- Conservar l'històric complet.
- Identificar clarament la versió activa.
- Identificar les versions retirades.
- No eliminar registres històrics.
- No modificar retroactivament la descripció dels canvis sense autorització.
- Incorporar enllaços directes a les versions disponibles.
- Registrar dates i hores amb la zona horària Europe/Madrid.
- Actualitzar l'històric exclusivament sobre la nova còpia.
- No inventar registres històrics.
- Incorporar desplegables de TIPUS (MAJOR, MINOR), VALIDACIÓ (VALIDAT, VALIDAT AMB ADVERTIMENTS, NO VALIDAT) i ESTAT (Activa, Disponible, Retirada), d’acord amb les regles de validació d’AGENTS.md.
- Aplicar les normes visuals de DESIGN.md.

El full VERSIONS substituirà la necessitat de mantenir un fitxer CHANGELOG.md independent.


## 6. Documentació de capçaleres i camps
Totes les capçaleres de les taules, els indicadors principals i els camps rellevants hauran de contenir una nota descriptiva.

Utilitzar notes de cel·la compatibles amb Excel (.xlsx) i verificar-ne la disponibilitat a Google Sheets.

### 6.1. Contingut de les notes
Cada nota haurà d'incloure, quan sigui aplicable:

- Descripció del camp.
- Finalitat.
- Unitat de mesura.
- Format esperat.
- Origen de les dades.
- Criteri de càlcul.
- Fórmula conceptual.
- Si és un camp manual o calculat.
- Restriccions o valors permesos.
- Si els imports inclouen o exclouen l'IVA.

### 6.2. Exemples
  COST UNITARI

Cost total imputable a una unitat de producte, expressat en euros.

MARGE COMERCIAL (%)

Percentatge que representa el benefici brut unitari sobre el preu de venda sense IVA.

Fórmula: (Preu de venda − Cost) / Preu de venda × 100.

MARKUP (%)

Percentatge d'increment del preu de venda respecte al cost.

Fórmula: (Preu de venda − Cost) / Cost × 100.

PREU DE VENDA

Import de venda del producte. Cal especificar si inclou o exclou l'IVA.

COST INDIRECTE

Cost que no es pot atribuir directament a un producte i que requereix un criteri d'imputació.

### 6.3. Manteniment
Quan es creï o modifiqui una columna:

- Crear o actualitzar la nota descriptiva.
- Verificar que la descripció correspon al càlcul real.
- Evitar documentació obsoleta.
- Mantenir una terminologia coherent en tot el document.


## 7. Centre de control — DASHBOARD
El document haurà de contenir obligatòriament un full anomenat:

DASHBOARD

Aquest full actuarà com a centre de control financer i operatiu.

Haurà de ser el primer full del document.

### 7.1. Objectius

- Proporcionar una visió global del negoci.
- Facilitar l'anàlisi dels costos.
- Facilitar la determinació dels preus de venda.
- Analitzar la rendibilitat dels productes.
- Identificar desviacions econòmiques.
- Detectar problemes de rendibilitat.
- Facilitar la presa de decisions.
- Mostrar indicadors actualitzats automàticament.

### 7.2. Indicadors clau de rendiment (KPI)
  Proposar, sempre que les dades disponibles ho permetin:
- Nombre de productes.
- Nombre de matèries primeres.
- Cost de matèries primeres.
- Cost de personal.
- Costos directes.
- Costos indirectes.
- Costos fixos.
- Costos variables.
- Cost total de producció.
- Cost unitari per producte.
- Preu de venda.
- Benefici brut unitari.
- Marge comercial.
- Markup.
- Rendibilitat per producte.
- Productes més rendibles.
- Productes menys rendibles.
- Productes amb marge negatiu.
- Productes amb marges inferiors als objectius.
- Productes amb informació incompleta.
- Llindar de rendibilitat.
- Evolució dels costos, si existeixen dades històriques.
- Versió actual del document.
  La incorporació de nous indicadors haurà de ser aprovada per l'usuari.

No mostrar indicadors que no es puguin calcular de manera fiable amb les dades disponibles.

### 7.5. Automatització
  El DASHBOARD haurà d'actualitzar-se automàticament a partir de les dades dels altres fulls.

No haurà de requerir l'entrada manual de dades de negoci.

Els filtres i selectors interactius sí que podran ser manipulats per l'usuari.

## 8. Principis financers i comptables

### 8.1. Classificació dels costos
Diferenciar clarament:

- Costos directes.
- Costos indirectes.
- Costos fixos.
- Costos variables.
- Costos de producció.
- Costos comercials.
- Costos administratius.
- Costos de matèries primeres.
- Costos de personal.
- Amortitzacions.
  No modificar la classificació dels costos sense una justificació econòmica.

### 8.2. Criteris d'imputació
- Documentar els criteris utilitzats per repartir costos indirectes.
- Evitar imputacions arbitràries.
- Evitar la doble comptabilització de costos.
- Verificar la coherència entre costos unitaris i totals.
- Distingir els costos reals dels estimats.
- Identificar les hipòtesis utilitzades.
- Sol·licitar aprovació abans de modificar els criteris d'imputació.

### 8.3. Marges i preus de venda
  Diferenciar els conceptes següents:

Benefici brut unitari

Preu de venda sense IVA − Cost unitari imputat.

Marge comercial (%)

(Preu de venda sense IVA − Cost unitari imputat) / Preu de venda sense IVA × 100.

Markup (%)

(Preu de venda sense IVA − Cost unitari imputat) / Cost unitari imputat × 100.

Preu de venda a partir d'un marge objectiu

Cost unitari / (1 − Marge objectiu).

Preu de venda a partir d'un markup objectiu

Cost unitari × (1 + Markup objectiu).

En les dues últimes fórmules, el percentatge s'expressarà en format decimal.

No confondre marge comercial amb markup.

Cal documentar quins components formen part del cost utilitzat en cada indicador.

### 8.4. Tractament de l'IVA

- Diferenciar imports amb IVA i sense IVA.
- Calcular els marges sobre imports sense IVA.
- No considerar l'IVA deduïble com un cost del producte.
- Contemplar l'IVA no deduïble quan sigui aplicable.
- Centralitzar els tipus impositius quan sigui convenient.
- No assumir un tipus d'IVA sense confirmació.
- No barrejar imports amb IVA i sense IVA dins del mateix càlcul.

### 8.5. Qualitat de les dades financeres
- No inventar imports.
- No introduir estimacions sense identificar-les.
- Diferenciar un valor zero d'una dada desconeguda.
- Identificar dades incompletes.
- Identificar costos obsolets.
- Detectar imports incoherents.
- No ocultar errors mitjançant fórmules que retornin zero indiscriminadament.
- Informar de qualsevol hipòtesi que pugui afectar la rendibilitat calculada.

## 10. Arquitectura i organització del document
Organitzar el document segons la responsabilitat de cada full.

Diferenciar, quan sigui necessari:

- Fulls d'entrada de dades.
- Fulls de configuració.
- Fulls de matèries primeres.
- Fulls de productes.
- Fulls d'escandalls.
- Fulls de càlcul.
- Fulls d'anàlisi.
- Fulls de presentació.
- Fulls de documentació.
  Els fulls obligatoris seran:
- DASHBOARD.
- SIMULADOR (full dedicat, independent del DASHBOARD).
- VERSIONS.
  La resta de fulls dependran de les necessitats funcionals del projecte.

### Diagrama de l'arquitectura funcional

```mermaid
flowchart TD
    E["Escandall de costos i preus de venda<br/>Microsoft Excel (.xlsx)"]
    E --> D["DASHBOARD<br/>Control financer"]
    E --> S["SIMULADOR<br/>Simulació interactiva"]
    E --> V["VERSIONS<br/>Traçabilitat"]
    M["Dades mestres i motors de càlcul<br/>Ingredients, receptes, productes, costos i producció"]
    M --> D
    M --> S
    E -.-> M
    classDef principal fill:#173650,color:#ffffff,stroke:#173650
    classDef full fill:#EDF3F7,color:#172B3B,stroke:#244B69
    class E principal
    class D,S,V,M full
```

El DASHBOARD i el SIMULADOR consumeixen les dades mestres i els motors de càlcul. El SIMULADOR manté els paràmetres dels escenaris separats de les dades originals. VERSIONS registra els canvis del document i no intervé en els càlculs financers.

### 10.1. Principis d'arquitectura
- Centralitzar les dades mestres.
- Evitar duplicar informació.
- Mantenir una única font de veritat per a cada dada.
- Separar les dades d'entrada dels càlculs i resultats.
- Centralitzar els paràmetres de negoci.
- Minimitzar les dependències entre fulls.
- Evitar referències circulars.
- Evitar valors de negoci arbitraris dins de les fórmules.
- Facilitar la incorporació de nous productes.
- Facilitar la incorporació de noves matèries primeres.
- Dissenyar una estructura escalable i mantenible.
- Evitar crear fulls que no aportin valor funcional.

## 18. Objectius funcionals específics del projecte
El sistema haurà d'evolucionar cap a una eina centralitzada de control de costos, escandalls i rendibilitat multiproducte per a la fabricació d'embotits i altres productes alimentaris.

### 18.1. Gestió de productes
- Permetre la incorporació de nous productes sense duplicar fulls de càlcul.
- Diferenciar les receptes dels formats comercials.
- Permetre que diversos productes comparteixin una mateixa recepta.
- Gestionar les particularitats de cada format comercial.
- Assignar un identificador únic a cada producte.

### 18.2. Gestió de matèries primeres
- Centralitzar els ingredients i els preus de compra.
- Mantenir una única font de veritat per a cada matèria primera.
- Recalcular automàticament els escandalls quan es modifiqui un preu de compra.
- Registrar l'històric de preus.
- Identificar els costos absents o desactualitzats.

### 18.3. Gestió de la producció
- Gestionar receptes i lots de fabricació.
- Calcular les quantitats necessàries de cada ingredient.
- Gestionar els temps i les operacions de fabricació.
- Calcular els costos de personal i energia.
- Contemplar les capacitats de la maquinària.
- Diferenciar el pes inicial del pes final comercialitzable.
- Gestionar les minves per producte, format i procés de fabricació.

### 18.4. Model de costos
Diferenciar els nivells següents:
- Cost de fabricació.
- Cost comercial.
- Cost d'estructura imputat.
- Cost complet del producte.
Diferenciar també els costos fixos, variables, directes i indirectes.

Els criteris d'imputació hauran d'estar documentats i validats.

No considerar un cost desconegut com un cost zero.

### 18.5. Preus de venda i rendibilitat

- Calcular el cost per quilogram i per unitat comercial, quan sigui aplicable.
- Registrar els preus de venda reals.
- Definir marges comercials objectiu.
- Calcular els preus de venda recomanats.
- Calcular el marge comercial i el markup.
- Calcular el marge de contribució.
- Identificar productes amb rendibilitat insuficient.
- Calcular el llindar de rendibilitat quan es disposi de les dades necessàries.

### 18.6. Simulació d'escenaris
  Permetre simular l'impacte econòmic de variacions en:
- Preus de les matèries primeres.
- Costos de personal.
- Costos energètics.
- Minves de producció.
- Volums de fabricació.
- Preus de venda.
- Marges comercials objectiu.
  Les simulacions no hauran de modificar les dades originals.

### 18.6.1. Full obligatori SIMULADOR

El document haurà de contenir un full dedicat anomenat `SIMULADOR`, independent del DASHBOARD, que concentri els controls, els KPI i els gràfics interactius de simulació.

- Seleccionar producte, recepta i format comercial mitjançant selectors coherents amb les dades mestres.
- Modificar els paràmetres de l'apartat 18.6 sense editar fórmules ni dades originals.
- Recalcular automàticament els costos, preus, benefici unitari, marge comercial i markup quan hi hagi dades suficients.
- Comparar l'escenari de referència amb el simulat, amb desviacions absolutes i percentuals quan siguin calculables.
- Mostrar KPI i gràfics dinàmics dins del mateix full; els gràfics comparatius han de reaccionar als selectors i als paràmetres.
- Permetre restablir els paràmetres de referència sense modificar les dades de negoci.
- Identificar resultats negatius, provisionals o incomplets; no presentar costos parcials com a complets ni dades desconegudes com a zero.
- Incorporar notes descriptives a tots els controls, paràmetres, camps de resultat i KPI, segons l'apartat 6.
- Prioritzar fórmules, selectors i gràfics compatibles amb Excel (.xlsx) i Google Sheets en mode Office, sense scripts ni dependències externes no aprovades.
- Aplicar DESIGN.md, apartat 9.7, i validar el recàlcul, els gràfics, el restabliment i la preservació de les dades originals.

### 18.7. Escalabilitat
  L'arquitectura haurà de permetre incrementar el nombre de productes, receptes, ingredients i formats comercials sense necessitat de redissenyar el document.

Evitar la creació d'un full independent per a cada producte.

### 18.8. Qualitat i traçabilitat

- Identificar escandalls incomplets.
- Diferenciar costos reals i estimats.
- Identificar dades pendents de validació.
- Evitar la doble imputació de costos.
- Garantir la traçabilitat dels càlculs.
- Impedir que un escandall incomplet es presenti com a definitivament validat.

### 18.9. Font de referència inicial
  El document Excel original aportat per l'Usuari Senior actuarà com a font inicial de dades i referència funcional.

Caldrà preservar les dades originals i validar els resultats del nou sistema respecte als càlculs existents.

Els criteris econòmics del document original no es consideraran necessàriament correctes i podran ser revisats amb l'aprovació de l'usuari.

## Migració inicial (criteris d’acceptació)

- Documentar les funcionalitats existents i la proposta de conservació, millora, substitució o retirada; validar-la amb l'Usuari Senior abans de migrar.

- Inventariar fulls, camps, fórmules i unitats de l’Excel; documentar la correspondència amb el nou model.
- Preservar les dades font i contrastar els resultats amb càlculs independents; justificar les discrepàncies.
- No presentar un escandall parcial com a cost complet.
- Crear el full VERSIONS dins del document Excel (.xlsx) segons l’apartat 5; registrar únicament versions reals.