# Escandall de costos i preus de venda

## Índex
- [Objectiu](#objectiu)
- [Principi rector](#principi-rector)
- [Punt de partida: l'Excel existent](#punt-de-partida-lexcel-existent)
- [Flux inicial del projecte](#flux-inicial-del-projecte)
- [Instal·lació i configuració](#installació-i-configuració)
- [Com treballarem amb ChatGPT](#com-treballarem-amb-chatgpt)
- [Còpies i recuperació](#còpies-i-recuperació)
- [Documentació tècnica](#documentació-tècnica)

## Objectiu

Evolucionar l'eina existent cap a un fitxer Excel (.xlsx) fiable i fàcil d'utilitzar per calcular costos de fabricació d'embotits i altres productes alimentaris, escandalls, preus de venda i marges, i simular canvis de costos. No es tracta de començar de zero.

## Principi rector

**Màxima simplicitat per a l'Usuari Senior, màxim rigor tècnic per a l'Agent IA.**

L'Usuari Senior aporta l'experiència del negoci, explica les necessitats, aprova decisions importants i utilitza l'eina. L'Agent IA assumeix la complexitat tècnica, el desenvolupament, les proves, la documentació i el versionat. Entre solucions equivalents, es tria la més senzilla sense perdre prestacions, fiabilitat ni seguretat. L'eina s'adapta a l'usuari, no a l'inrevés.

## Punt de partida: l'Excel existent

L'Usuari Senior ja ha creat un Excel amb els seus coneixements del negoci. Cal incorporar aquest fitxer original a la documentació del projecte privat de ChatGPT i conservar-ne una còpia intacta a Google Drive.

L'Agent IA analitzarà els fulls, les dades, les fórmules, les unitats, les funcionalitats, els criteris econòmics i les dependències accessibles. Identificarà errors, limitacions i oportunitats de millora; no donarà per correctes tots els càlculs originals. Proposarà què conservar, millorar o substituir seguint AGENTS.md, SPEC.md, DESIGN.md i ROADMAP.md. Explicarà les limitacions i demanarà aprovació abans de modificar o migrar res. No eliminarà funcionalitats ni modificarà criteris de negoci sense aprovació.

## Flux inicial del projecte

```mermaid
flowchart TD
    A["Excel original de l'Usuari Senior"] --> B["Incorporació al projecte privat de ChatGPT"]
    B --> C["Agent IA: anàlisi de dades, fórmules i funcionalitats"]
    C --> D["Proposta de millores segons els documents tècnics"]
    D --> E{"Usuari Senior aprova?"}
    E -->|No| D
    E -->|Sí| F["Desenvolupament en una còpia .xlsx a la carpeta de Drive"]
    F --> G["Proves tècniques, financeres i d'ús"]
    G --> H{"Resultat acceptat?"}
    H -->|No| D
    H -->|Sí| I["Versió activa i seguiment del projecte"]
```

## Instal·lació i configuració

1. Disposa d'un compte de ChatGPT i un de Google amb accés a Drive i Sheets.
2. Crea una carpeta privada a Google Drive: **Escandall de costos i preus de venda**. Aquesta carpeta serà la ubicació permanent del projecte, on es conservarà l'Excel original intacte i on l'Agent IA crearà i gestionarà totes les noves versions en format Excel (.xlsx) i tots els altres fitxers que generi el projecte (informes, exportacions, còpies i documents auxiliars). No caldrà crear una carpeta nova per a cada versió. Si cal organitzar els fitxers en subcarpetes, sempre estaran dins d'aquesta carpeta del projecte.
3. A ChatGPT, obre Configuració > Plugins o Aplicacions i connecta Google Drive amb els permisos necessaris. Connecta GitHub si està disponible i autoritzat per gestionar la documentació.
4. Crea un projecte de ChatGPT amb el mateix nom.
5. Descarrega els cinc fitxers Markdown del [repositori GitHub](https://github.com/magnum31415/escandall_preus_venda) i incorpora'ls a les fonts del projecte, juntament amb el teu Excel original. No pugis l'Excel a GitHub.
6. A les instruccions del projecte, copia el text següent:

> Consulta AGENTS.md, SPEC.md, DESIGN.md i ROADMAP.md abans de treballar. Aplica el principi rector del README. Comunica't en català, explica les propostes amb claredat i respecta les aprovacions, les proves i el control de versions. No inventis dades ni donis per executades operacions no verificades.

7. Proporciona l'enllaç de la carpeta privada de Drive al xat del projecte (o com a font, si l'opció està disponible).
8. Demana a ChatGPT que comprovi l'accés de lectura i escriptura a Drive, Sheets i, si escau, GitHub. Els permisos i les operacions disponibles depenen del compte i del connector. Si GitHub no permet escriure, l'agent lliurarà la documentació actualitzada perquè es pugui substituir manualment.

### Primera conversa

Copia aquest missatge al xat del projecte:

> Analitza el meu Excel original i els quatre documents tècnics. Identifica les funcionalitats existents, els errors i les millores possibles. Comprova els permisos i si ja existeix una versió vàlida en format .xlsx dins de la carpeta de Drive. Proposa un pla senzill i prioritzat amb les decisions que necessites de mi. No modifiquis res fins que aprovi la proposta.

No cal repetir aquest missatge cada vegada. Els noms dels menús poden variar segons el compte i la versió de ChatGPT.

## Com treballarem amb ChatGPT

1. Explica què necessites amb les teves paraules.
2. ChatGPT consulta la documentació i proposa una solució.
3. Valora la proposta i aprova-la o demana canvis.
4. L'Agent IA desenvolupa, comprova i documenta els canvis autoritzats.
5. Revisa el resultat i confirma si respon a les necessitats.

L'Agent IA manté el ROADMAP, el document de seguiment del projecte, amb les tasques completades, en curs, pendents i bloquejades. No has d'editar aquest document. Pregunta directament a ChatGPT:

- En quin punt tenim el projecte? Què recomanes fer ara?
- Vull incorporar un producte nou.
- Quant em costa fabricar un quilo de botifarra?
- Què passa amb el marge si puja un 10 % el preu de la carn?
- Podem recuperar la versió anterior?

| Eina | Finalitat |
| --- | --- |
| ChatGPT | Conversar i gestionar el projecte. |
| Microsoft Excel o Google Sheets en mode Office | Introduir dades i consultar costos, preus i marges sense convertir el fitxer .xlsx. |
| Google Drive | Guardar l'Excel original i les versions de treball. |
| GitHub | Conservar la documentació tècnica anonimitzada. |

**Tu coneixes el negoci. ChatGPT t'ajuda amb la tecnologia.**

## Còpies i recuperació

L'Excel original es conserva intacte. Els canvis de desenvolupament es fan sobre còpies .xlsx versionades dins de la mateixa carpeta, amb aprovació i validació. Es mantenen les cinc últimes versions vàlides i l'històric complet al full VERSIONS. L'agent facilita l'enllaç a la versió activa i explica com recuperar-ne una d'anterior. Introduir dades habituals no exigeix crear una nova versió de desenvolupament.

## Documentació tècnica

No cal llegir aquests documents per utilitzar l'eina. L'Agent IA els consulta i manté actualitzats amb les autoritzacions corresponents.

| Document | Finalitat |
| --- | --- |
| [AGENTS.md](AGENTS.md) | Normes de treball, aprovació, seguretat i validació. |
| [SPEC.md](SPEC.md) | Funcionalitats i criteris financers. |
| [DESIGN.md](DESIGN.md) | Disseny, llegibilitat i usabilitat. |
| [ROADMAP.md](ROADMAP.md) | Planificació i seguiment interactiu. |

GitHub és la referència documental tècnica anonimitzada; tots els fitxers de treball i lliurables del projecte es desen a la carpeta privada de Google Drive. Si els fitxers del projecte de ChatGPT són còpies, cal substituir-los quan s'actualitzin. No publicar dades empresarials, receptes confidencials, fitxers Excel, credencials ni enllaços privats al repositori públic.

Consulta també l'[ajuda de projectes de ChatGPT](https://help.openai.com/es-es/articles/10169521-projects-in-chatgpt).
