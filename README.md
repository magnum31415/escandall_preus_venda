# Escandall de costos i preus de venda

## Objectiu del projecte

Desenvolupar una eina de gestió en Google Sheets que permeti calcular els costos de fabricació d'embotits i altres productes alimentaris, elaborar escandalls, determinar preus de venda, analitzar marges comercials i simular variacions de costos i preus.

L'objectiu principal és facilitar la presa de decisions del negoci mitjançant una eina fiable, intuïtiva, accessible i fàcil de mantenir, que no requereixi coneixements avançats de Google Sheets ni la modificació manual de fórmules durant l'ús habitual.

## Distribució de la documentació

El projecte s'organitza en quatre fitxers Markdown: `AGENTS.md` defineix com ha de treballar l'agent; `SPEC.md`, què ha de fer l'eina; `DESIGN.md`, com s'ha de presentar i utilitzar; i `ROADMAP.md`, en quin ordre s'ha de desenvolupar.

| Fitxer | Apartats que conté | Responsabilitat |
| --- | --- | --- |
| [AGENTS.md](AGENTS.md) | 0. Principi rector<br>Lectura obligatòria i abast<br>1. Rol i experiència de l'agent<br>3. Normes generals de desenvolupament<br>4. Control de versions<br>11. Integritat i seguretat de les dades<br>12. Validació dels canvis<br>13. Optimització del consum de tokens<br>14. Optimització del rendiment de Google Sheets<br>15. Comunicació amb l'usuari<br>16. Documentació i prioritats | Com ha de treballar l’agent. Principi rector, rol professional, aprovacions, versionat, seguretat, validacions i comunicació amb l'usuari.|
| [SPEC.md](SPEC.md) | 2. Objectiu del projecte<br>5. Full VERSIONS<br>6. Documentació de capçaleres i camps<br>7. Centre de control — DASHBOARD<br>8. Principis financers i comptables<br>10. Arquitectura i organització del document<br>18. Objectius funcionals específics del projecte<br>Migració inicial (proposta de criteris d’acceptació) | Què ha de fer l’eina i quines regles de negoci ha de respectar. Objectius, USER PROFILE, DATA ENTRY, HOME / DASHBOARD, HELP, requisits funcionals i criteris financers. |
| [DESIGN.md](DESIGN.md) | 7.3. Visualitzacions<br>7.4. Normes de visualització<br>9. Disseny i usabilitat<br>Presentació del full VERSIONS | Com s’ha de presentar i utilitzar l’eina. USABILITY, accessibilitat visual, navegació, tipografia, colors, gràfics, formats i ajuda integrada.|
| [ROADMAP.md](ROADMAP.md) | Fases 0–4 (taula inicial)<br>Requisits transversals<br>Implantació de la usabilitat (proposta)<br>Seguiment inicial | En quin ordre s’ha de desenvolupar i validar el projecte. Fases de desenvolupament, dependències, prioritats, implantació progressiva i proves d'usabilitat.|

## Metodologia i responsabilitat dels documents

### AGENTS.md — Governança i comportament de l'agent

**Pregunta que respon: Com hem de treballar?**

Defineix les instruccions que ha de seguir l'agent d'intel·ligència artificial durant tot el cicle de vida del projecte.

En aquest document establim:

- El rol professional i les competències de l'agent.
- Els principis i prioritats del desenvolupament.
- El procediment d'anàlisi, aprovació i execució dels canvis.
- La política de control de versions.
- Les normes de seguretat i integritat de les dades.
- Els procediments de validació.
- Els criteris de rendiment i eficiència.
- La manera de comunicar-se amb l'usuari.

**Quan s'ha d'actualitzar?** Quan vulguem modificar la manera de treballar de l'agent, les normes de desenvolupament o els procediments de control i validació.

**Què no hi hem d'incloure?** Requisits funcionals específics, fórmules de negoci, normes de disseny visual ni planificació de tasques.

### SPEC.md — Especificació funcional i de negoci

**Pregunta que respon: Què volem construir i per a qui?**

Defineix les necessitats del negoci i les funcionalitats que ha de proporcionar el Google Sheets.

En aquest document establim:

- Els objectius del projecte.
- El perfil i les necessitats de l'usuari final.
- Les funcionalitats del document.
- Les regles de negoci.
- Els criteris financers i comptables.
- Els models de càlcul.
- L'organització funcional dels fulls.
- Els mecanismes d'introducció i validació de dades.
- Els indicadors del centre de control.
- L'ajuda integrada.
- Els casos de prova i els resultats esperats.

**Quan s'ha d'actualitzar?** Quan incorporem funcionalitats, modifiquem requisits o canviem criteris de negoci.

**Què no hi hem d'incloure?** Procediments interns de l'agent, decisions purament estètiques ni l'ordre temporal del desenvolupament.

### DESIGN.md — Disseny i experiència d'usuari

**Pregunta que respon: Com s'ha de veure i utilitzar l'eina?**

Defineix l'experiència d'usuari i els estàndards visuals que ha de complir el Google Sheets.

En aquest document establim:

- Els principis d'usabilitat.
- La identitat visual.
- La paleta de colors.
- La tipografia i les mides de lletra.
- Els criteris d'accessibilitat.
- La presentació de les taules.
- La diferenciació visual entre dades manuals i calculades.
- La navegació entre fulls.
- El disseny del DASHBOARD.
- La presentació de gràfics i indicadors.
- Els formats monetaris, numèrics i regionals.
- Els criteris de validació visual.

**Quan s'ha d'actualitzar?** Quan vulguem millorar l'experiència d'usuari, l'accessibilitat, la presentació o la coherència visual.

**Què no hi hem d'incloure?** Fórmules financeres, criteris comptables, polítiques de versionat ni planificació del desenvolupament.

### ROADMAP.md — Planificació i seguiment

**Pregunta que respon: En quin ordre ho construïm i com sabem que està acabat?**

Defineix les fases de desenvolupament, les prioritats, les dependències i els criteris necessaris per considerar cada fase completada.

En aquest document establim:

- Les fases del projecte.
- Els objectius de cada fase.
- Les funcionalitats que s'han d'implementar.
- Les dependències entre funcionalitats.
- Els punts d'aprovació de l'usuari.
- Els criteris d'acceptació.
- Les validacions necessàries.
- L'estat real del desenvolupament.
- Les millores futures.

El desenvolupament ha de minimitzar les interaccions innecessàries amb l'usuari, agrupant els canvis relacionats i permetent que l'agent executi les comprovacions internes amb autonomia dins de l'abast aprovat.

**Quan s'ha d'actualitzar?** Quan es completi una fase, canviïn les prioritats, es detectin bloquejos o s'aprovin noves funcionalitats que afectin la planificació.

**Què no hi hem d'incloure?** Definicions detallades de requisits, fórmules, normes visuals ni procediments generals de l'agent.

## Instal·lació, configuració i posada en marxa

### 1. Objectiu

L'objectiu no és començar de zero, sinó aprofitar l'experiència professional i els coneixements del negoci per construir una eina de gestió més professional, completa, automatitzada i preparada per créixer, utilitzant la intel·ligència artificial.

ChatGPT actuarà com a assistent especialitzat en el desenvolupament, manteniment i millora de l'eina, mentre que l'usuari aportarà el coneixement del negoci i validarà les decisions importants.

No cal tenir coneixements de programació ni coneixements avançats de Google Sheets.

### 2. Requisits previs

Abans de començar, cal disposar de:

- Un compte de ChatGPT.
- Un compte de Google amb accés a Google Drive i Google Sheets.
- Accés al connector de Google Drive des de ChatGPT, amb les capacitats necessàries de lectura i escriptura.
- Els fitxers Markdown de configuració del projecte.
- El document Excel original que es vol utilitzar com a punt de partida.

### 3. Preparar Google Drive

Crear una carpeta a Google Drive on es conservaran les diferents versions del Google Sheets.

Nom recomanat:

`Escandall de costos i preus de venda`

Conservar també el document Excel original com a referència, sense modificar-lo.

Copiar l'enllaç de la carpeta de Google Drive per poder-lo proporcionar posteriorment a ChatGPT.

### 4. Connectar ChatGPT amb Google Drive

1. Obrir ChatGPT.
2. Accedir a Configuració.
3. Accedir a Plugins o Aplicacions.
4. Cercar Google Drive.
5. Connectar el compte de Google.
6. Revisar i acceptar els permisos necessaris.
7. Comprovar que ChatGPT pot accedir als documents de Google Drive.

La disponibilitat de les operacions de lectura i escriptura dependrà del pla, dels permisos concedits i de les capacitats del connector.

### 5. Crear el projecte a ChatGPT

1. Accedir a l'apartat Projectes de ChatGPT.
2. Crear un projecte nou.
3. Assignar-li un nom descriptiu.

Nom recomanat:

`Escandall de costos i preus de venda — Estevet`

4. Accedir a la configuració del projecte.
5. Incorporar els fitxers de documentació i les fonts de dades.

### 6. Incorporar la documentació del projecte

Afegir els documents següents a les fonts del projecte:

| Document | Finalitat |
|---|---|
| README.md | Guia general, metodologia i configuració. |
| AGENTS.md | Instruccions de treball de l'agent. |
| SPEC.md | Requisits funcionals i financers. |
| DESIGN.md | Disseny visual i usabilitat. |
| ROADMAP.md | Planificació i fases de desenvolupament. |
| 002-BLANCA-NEGRA-ESTEVET.xlsx | Document original de referència. |

Els fitxers Markdown ja estan personalitzats per al projecte d'Estevet.

Cal utilitzar sempre les últimes versions d'aquests documents i evitar tenir diverses revisions contradictòries a les fonts del projecte.

### 7. Configurar les instruccions del projecte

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

### 8. Vincular Google Drive amb el projecte

Si l'opció està disponible, afegir com a font del projecte l'enllaç de la carpeta de Google Drive o del Google Sheets existent.

Si no apareix aquesta opció, proporcionar l'enllaç directament en una conversa del projecte i demanar a ChatGPT que l'identifiqui mitjançant el connector de Google Drive.

Cal comprovar que ChatGPT pot:

- Identificar la carpeta de treball.
- Localitzar el document original.
- Identificar la versió activa del Google Sheets, si existeix.
- Consultar els fulls i les dades.
- Disposar de les capacitats necessàries per crear còpies i executar els canvis aprovats.

No donar per fet que el connector permet modificar documents només perquè en permet la lectura.

### 9. Iniciar el desenvolupament

Obrir una conversa nova dins del projecte i introduir el prompt inicial que es proporciona a continuació.

L'agent haurà d'analitzar la documentació, identificar l'estat real del projecte i proposar un pla de treball abans d'executar modificacions.

### 10. Aprovar el desenvolupament

Revisar la proposta presentada per ChatGPT.

L'usuari haurà de validar principalment:

- Les funcionalitats que es desenvoluparan.
- Les decisions de negoci pendents.
- Els criteris econòmics rellevants.
- Els resultats que espera obtenir.
- Els riscos o limitacions importants.

No és necessari que l'usuari revisi totes les decisions tècniques d'implementació.

L'agent podrà executar les tasques i comprovacions internes incloses en la proposta aprovada, respectant les normes d'AGENTS.md.

### 11. Validar l'eina

Una vegada desenvolupada l'eina, l'agent haurà de comprovar la correcció dels càlculs, la integritat de les dades, el funcionament de les fórmules, el disseny i la usabilitat.

L'usuari haurà de comprovar que pot realitzar les operacions habituals del negoci sense necessitat de modificar fórmules ni tenir coneixements tècnics avançats.

No considerar el projecte finalitzat mentre existeixin errors crítics o funcionalitats imprescindibles pendents de validar.

### 12. Treballar habitualment amb el projecte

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

### 13. Manteniment del projecte

Quan es modifiqui algun fitxer Markdown, cal substituir la versió anterior a les fonts del projecte.

Quan es generi una nova versió del Google Sheets, cal comprovar que el projecte identifica correctament la nova versió activa i actualitzar-ne l'enllaç si és necessari.

Les operacions habituals de negoci, com actualitzar el preu d'un ingredient o introduir un producte nou, no requereixen modificar els documents Markdown ni generar una nova versió de desenvolupament.
