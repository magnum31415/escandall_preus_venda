# Escandall de costos i preus de venda

## Índex de continguts

- [Escandall de costos i preus de venda](#escandall-de-costos-i-preus-de-venda)
  - [Objectiu del projecte](#objectiu-del-projecte)
  - [Instal·lació, configuració i posada en marxa](#installació-configuració-i-posada-en-marxa)
  - [Posada en marxa: prompt inicial](#posada-en-marxa-prompt-inicial)
  - [Desenvolupament i validació](#desenvolupament-i-validació)
  - [Distribució de la documentació](#distribució-de-la-documentació)
  - [Metodologia i responsabilitat dels documents](#metodologia-i-responsabilitat-dels-documents)
  - [Relació entre els documents](#relació-entre-els-documents)
  - [Treballar habitualment amb el projecte](#treballar-habitualment-amb-el-projecte)
  - [Manteniment del projecte](#manteniment-del-projecte)
  - [Documentació de referència](#documentació-de-referència)

## Objectiu del projecte

Desenvolupar una eina de gestió en Google Sheets que permeti calcular els costos de fabricació d'embotits i altres productes alimentaris, elaborar escandalls, determinar preus de venda, analitzar marges comercials i simular variacions de costos i preus.

L'objectiu principal és facilitar la presa de decisions del negoci mitjançant una eina fiable, intuïtiva, accessible i fàcil de mantenir, que no requereixi coneixements avançats de Google Sheets ni la modificació manual de fórmules durant l'ús habitual.

L'objectiu no és començar de zero: es parteix de l'experiència del negoci i de l'Excel original. ChatGPT ajuda a desenvolupar i mantenir l'eina; l'usuari aporta els criteris de negoci i aprova les decisions importants.

## Instal·lació, configuració i posada en marxa

### 1. Requisits previs

Abans de començar, cal disposar de:

- Un compte de ChatGPT.
- Un compte de Google amb accés a Google Drive i Google Sheets.
- Accés al connector de Google Drive des de ChatGPT, amb les capacitats necessàries de lectura i escriptura.
- Els fitxers Markdown de configuració del projecte.
- El document Excel original que es vol utilitzar com a punt de partida.

### 2. Preparar Google Drive

Crear una carpeta a Google Drive on es conservaran les diferents versions del Google Sheets.

Nom recomanat:

`Escandall de costos i preus de venda`

Conservar també el document Excel original com a referència, sense modificar-lo.

Copiar l'enllaç de la carpeta de Google Drive per poder-lo proporcionar posteriorment a ChatGPT.

### 3. Connectar ChatGPT amb Google Drive

1. Obrir ChatGPT.
2. Accedir a Configuració.
3. Accedir a Plugins o Aplicacions.
4. Cercar Google Drive.
5. Connectar el compte de Google.
6. Revisar i acceptar els permisos necessaris.
7. Comprovar la connexió; l’accés als fitxers concrets es verificarà al pas de vinculació.

La disponibilitat de les operacions de lectura i escriptura dependrà del pla, dels permisos concedits i de les capacitats del connector.

### 4. Crear el projecte a ChatGPT

1. Accedir a l'apartat Projectes de ChatGPT.
2. Crear un projecte nou.
3. Assignar-li un nom descriptiu.

Nom recomanat:

`Escandall de costos i preus de venda — Estevet`

4. Obrir el projecte i seguir el pas següent per afegir-hi els documents.

### 5. Incorporar la documentació del projecte

Afegir els documents següents a les fonts del projecte:

- `README.md` i els quatre documents de la [distribució de la documentació](#distribució-de-la-documentació).
- `002-BLANCA-NEGRA-ESTEVET.xlsx`, el document original de referència.

Els fitxers Markdown ja estan personalitzats per al projecte d'Estevet.

Utilitzar les revisions vigents, sense incorporar còpies contradictòries.

### 6. Configurar les instruccions del projecte

A la configuració del projecte, incorporar les instruccions permanents següents:

> Abans de realitzar qualsevol tasca relacionada amb el projecte, consulta els documents AGENTS.md, SPEC.md, DESIGN.md i ROADMAP.md.
>
> Respecta les instruccions, els requisits funcionals, els criteris financers, les normes visuals i els procediments de validació que s'hi defineixen.
>
> Prioritza la simplicitat, la usabilitat, la fiabilitat dels càlculs i l'autonomia de l'usuari.
>
> No modifiquis cap document sense seguir el procediment d'aprovació i control de versions establert a AGENTS.md.
>
> Treballa amb autonomia dins de l'abast aprovat i evita preguntes o aprovacions intermèdies innecessàries.
>
> Comunica't en català, utilitzant un llenguatge clar, pràctic i orientat al negoci.

### 7. Vincular Google Drive amb el projecte

Si l'opció està disponible, afegir com a font del projecte l'enllaç de la carpeta de Google Drive o del Google Sheets existent.

Si no apareix aquesta opció, proporcionar l'enllaç directament en una conversa del projecte i demanar a ChatGPT que l'identifiqui mitjançant el connector de Google Drive.

Cal comprovar que ChatGPT pot:

- Identificar la carpeta de treball.
- Localitzar el document original.
- Identificar la versió activa del Google Sheets, si existeix.
- Consultar els fulls i les dades.
- Disposar de les capacitats necessàries per crear còpies i executar els canvis aprovats.

No donar per fet que el connector permet modificar documents només perquè en permet la lectura.

### 8. Comprovar la configuració

- [ ] Comptes de ChatGPT i Google disponibles i connector connectat.
- [ ] Carpeta de treball creada i enllaç identificat.
- [ ] Projecte creat amb els cinc fitxers Markdown i l'Excel original.
- [ ] Instruccions permanents configurades.
- [ ] Accés de lectura i capacitats d'escriptura necessàries verificats (sense modificar dades de negoci).
- [ ] Si existeix un Google Sheets, versió activa identificada.

Si alguna comprovació falla, resoldre-la abans d'executar canvis. Els noms dels menús poden variar segons la versió de ChatGPT i el compte. No cal instal·lar cap programa local per seguir aquesta guia des del navegador.

## Posada en marxa: prompt inicial

Obrir una conversa dins del projecte, proporcionar-hi l'enllaç de la carpeta de treball si encara no consta a les fonts i copiar el text següent. Aquest prompt només cal executar-lo en inicialitzar o recuperar el context del projecte.

```text
Llegeix íntegrament AGENTS.md, SPEC.md, DESIGN.md i ROADMAP.md.

Analitza l'Excel original, comprova els permisos i les capacitats del connector de Google Drive i identifica la carpeta de treball i la versió activa del Google Sheets, si existeix. No modifiquis res durant l'anàlisi.

Detecta errors, contradiccions i decisions pendents. Resol les qüestions que ja estiguin documentades. Agrupa en una sola consulta les preguntes imprescindibles de negoci; proposa opcions justificades per a les altres decisions i pren les decisions tècniques reversibles dins de l'abast aprovat. No inventis dades ni criteris econòmics.

Si no existeix cap versió vàlida, proposa crear Escandall costos i preus de venda v1.0. Si existeix, proposa continuar a partir de la versió activa segons AGENTS.md.

Presenta una proposta global amb l'estat actual, les funcionalitats, els canvis, la versió, el commit, els riscos, les decisions pendents i les proves previstes. Agrupa els canvis relacionats. No creïs ni modifiquis documents fins que aprovi la proposta.

Un cop aprovada, executa els canvis i les comprovacions internes amb autonomia dins de l'abast autoritzat. Demana una nova aprovació només quan sigui necessària segons AGENTS.md o apareguin decisions de negoci imprescindibles, riscos significatius o canvis d'abast.

Valida el resultat segons els quatre documents, informa de les proves no executades, les incidències i les limitacions, i lliura l'enllaç de la versió corresponent. No donis per acabades tasques que no hagis executat.
```

## Desenvolupament i validació

El flux següent resumeix la manera de treballar, sense substituir les fases del ROADMAP ni el procediment d'AGENTS.md.

```mermaid
flowchart TD
    A[Anàlisi de documents i dades] --> B[Proposta global]
    B --> C{Usuari aprova?}
    C -->|No| B
    C -->|Sí| D[Desenvolupament sobre la còpia autoritzada]
    D --> E[Proves internes]
    E --> F{Proves correctes?}
    F -->|No: corregir dins de l'abast| D
    F -->|Sí| G[Revisió funcional amb l'usuari]
    G --> H{Acceptació?}
    H -->|No| B
    H -->|Sí| I[Activació i lliurament segons AGENTS]
```

L'usuari revisa les funcionalitats, les decisions econòmiques i els riscos importants, no cada detall tècnic. L'agent executa les proves internes sense interrompre'l innecessàriament; qualsevol canvi d'abast segueix el procediment d'aprovació.

| Validació | Què es comprova | Responsable |
| --- | --- | --- |
| Tècnica i regressió | Fórmules, dependències, errors i funcionalitats existents. | Agent |
| Financera | Costos, minves, marges i preus amb càlculs independents. | Agent |
| Integritat | Conservació de dades i coherència de totals. | Agent |
| Visual | Llegibilitat, formats, gràfics i accessibilitat segons DESIGN. | Agent |
| Funcional i usabilitat | Operacions habituals sense tocar fórmules. | Agent i usuari |

Per acceptar l'eina, l'usuari ha de poder actualitzar un ingredient, afegir registres, consultar un escandall i interpretar els resultats de les funcionalitats implementades. Les dades de prova no han de contaminar les dades reals. Les comprovacions no executades han de quedar identificades, i no es pot activar una versió amb errors crítics.

Les fases vigents es consulten a [ROADMAP.md](ROADMAP.md). La simplificació a tres fases principals i una d'opcional és una proposta pendent d'incorporar-hi; aquest README no modifica la planificació aprovada.

## Distribució de la documentació

El README és la guia per a les persones. Els quatre documents següents són la referència de treball de l’agent. La numeració correspon als documents del projecte i es manté per facilitar-ne la consulta.

| Fitxer | Apartats que conté | Responsabilitat |
| --- | --- | --- |
| [AGENTS.md](AGENTS.md) | 0. Principi rector<br>Lectura obligatòria i abast<br>1. Rol i experiència de l'agent<br>3. Normes generals de desenvolupament<br>4. Control de versions<br>11. Integritat i seguretat de les dades<br>12. Validació dels canvis<br>13. Optimització del consum de tokens<br>14. Optimització del rendiment de Google Sheets<br>15. Comunicació amb l'usuari<br>16. Documentació i prioritats | Normes de treball de l’agent. |
| [SPEC.md](SPEC.md) | 2. Objectiu del projecte<br>5. Full VERSIONS<br>6. Documentació de capçaleres i camps<br>7. Centre de control — DASHBOARD<br>8. Principis financers i comptables<br>10. Arquitectura i organització del document<br>18. Objectius funcionals específics del projecte<br>Migració inicial (proposta de criteris d’acceptació) | Requisits funcionals i regles de negoci. |
| [DESIGN.md](DESIGN.md) | 7.3. Visualitzacions<br>7.4. Normes de visualització<br>9. Disseny i usabilitat<br>Presentació del full VERSIONS | Presentació, usabilitat i accessibilitat. |
| [ROADMAP.md](ROADMAP.md) | Fases 0–4 (taula inicial)<br>Requisits transversals<br>Implantació de la usabilitat (proposta)<br>Seguiment inicial | Planificació, seguiment i acceptació. |

## Metodologia i responsabilitat dels documents

### AGENTS.md — Governança i comportament de l'agent

**Pregunta que respon: Com hem de treballar?**

Defineix les instruccions que ha de seguir l'agent d'intel·ligència artificial durant tot el cicle de vida del projecte.


**Quan s'ha d'actualitzar?** Quan vulguem modificar la manera de treballar de l'agent, les normes de desenvolupament o els procediments de control i validació.

**Què no hi hem d'incloure?** Requisits funcionals específics, fórmules de negoci, normes de disseny visual ni planificació de tasques.

### SPEC.md — Especificació funcional i de negoci

**Pregunta que respon: Què volem construir i per a qui?**

Defineix les necessitats del negoci i les funcionalitats que ha de proporcionar el Google Sheets.


**Quan s'ha d'actualitzar?** Quan incorporem funcionalitats, modifiquem requisits o canviem criteris de negoci.

**Què no hi hem d'incloure?** Procediments interns de l'agent, decisions purament estètiques ni l'ordre temporal del desenvolupament.

### DESIGN.md — Disseny i experiència d'usuari

**Pregunta que respon: Com s'ha de veure i utilitzar l'eina?**

Defineix l'experiència d'usuari i els estàndards visuals que ha de complir el Google Sheets.


**Quan s'ha d'actualitzar?** Quan vulguem millorar l'experiència d'usuari, l'accessibilitat, la presentació o la coherència visual.

**Què no hi hem d'incloure?** Fórmules financeres, criteris comptables, polítiques de versionat ni planificació del desenvolupament.

### ROADMAP.md — Planificació i seguiment

**Pregunta que respon: En quin ordre ho construïm i com sabem que està acabat?**

Defineix les fases de desenvolupament, les prioritats, les dependències i els criteris necessaris per considerar cada fase completada.


El desenvolupament ha de minimitzar les interaccions innecessàries amb l'usuari, agrupant els canvis relacionats i permetent que l'agent executi les comprovacions internes amb autonomia dins de l'abast aprovat.

**Quan s'ha d'actualitzar?** Quan es completi una fase, canviïn les prioritats, es detectin bloquejos o s'aprovin noves funcionalitats que afectin la planificació.

**Què no hi hem d'incloure?** Definicions detallades de requisits, fórmules, normes visuals ni procediments generals de l'agent.


## Relació entre els documents

```mermaid
flowchart TD
    R[README: guia del projecte] --> A[AGENTS: normes de treball]
    R --> S[SPEC: requisits de negoci]
    R --> D[DESIGN: usabilitat i disseny]
    R --> P[ROADMAP: planificació]
    A --> G[Google Sheets]
    S --> G
    D --> G
    P --> G
    E[Excel original: font de referència] --> G
    G --> V[Validació i acceptació]
    V --> U[Usuari final]
```

Els documents defineixen el desenvolupament; el Google Sheets és l'eina de treball diària. No cal llegir els quatre documents per introduir dades o consultar resultats.

## Treballar habitualment amb el projecte

Una vegada configurat el projecte, no cal repetir el procés inicial.

Per continuar el desenvolupament o sol·licitar millores, només cal obrir una conversa dins del mateix projecte i explicar què es necessita.

Exemples:

- Continua amb la següent fase del ROADMAP.
- Revisa l'estat actual del projecte.
- Audita el Google Sheets respecte als quatre documents Markdown.
- Comprova que els càlculs dels escandalls són correctes.
- Millora la presentació del DASHBOARD.
- Proposa millores per facilitar la introducció de dades.
- Incorpora una nova funcionalitat per simular preus de venda.
- Comprova que no hi ha errors a les fórmules.
- Explica'm com puc utilitzar aquesta funcionalitat.
- Recupera una versió anterior seguint el procediment establert.

## Manteniment del projecte

Quan es modifiqui algun fitxer Markdown, cal substituir la versió anterior a les fonts del projecte.

Quan es generi una nova versió del Google Sheets, cal comprovar que el projecte identifica correctament la nova versió activa i actualitzar-ne l'enllaç si és necessari.

Les operacions habituals de negoci, com actualitzar el preu d'un ingredient o introduir un producte nou, no requereixen modificar els documents Markdown ni generar una nova versió de desenvolupament.

## Documentació de referència

- [Projectes a ChatGPT](https://help.openai.com/es-es/articles/10169521-projects-in-chatgpt)
- [Centre d'ajuda de ChatGPT](https://help.openai.com/)

Els diagrames utilitzen Mermaid. Si el lector Markdown no els renderitza, els passos escrits de la guia continuen sent suficients.
