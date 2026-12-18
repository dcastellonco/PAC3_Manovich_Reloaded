# PAC3 · Manovich Reloaded

> Dos casos recents d'hibridació de mitjans analitzats amb «les ulleres de Manovich»: la **producció virtual amb Unreal Engine** (*The Mandalorian*) i **Rive**, l'animació interactiva.

| Dades | Detall |
|---|---|
| **Autor** | David Castellón Colomina |
| **Estudis** | Grau en Multimèdia · Universitat Oberta de Catalunya (UOC) |
| **Assignatura** | Cultura Digital · Repte 3 (PAC3) |
| **Data** | Desembre de 2026 |
| **Repositori** | <https://github.com/dcastellonco/PAC3_Manovich_Reloaded> |
| **Llicència** | [Creative Commons BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.ca) |

## Índex

1. [Per on començo](#1-per-on-començo)
2. [Cas 1 · Unreal Engine i *The Mandalorian*](#2-cas-1--unreal-engine-i-the-mandalorian)
3. [Cas 2 · Rive](#3-cas-2--rive)
4. [Què en trec i què hi he afegit jo](#4-què-en-trec-i-què-hi-he-afegit-jo)
5. [Bibliografia i recursos](#5-bibliografia-i-recursos)

---

## 1. Per on començo

Segons ho entenc, Manovich (2013) diu que la hibridació no és posar mitjans un al costat de l'altre, que és el que feia la multimèdia dels noranta, sinó que comparteixin les mateixes tècniques de programari fins que el resultat sigui una cosa nova (Adell, 2014). Aleshores no només es barreja el contingut: també es barregen les maneres de treballar. Això és la remescla profunda.

Per triar els casos m'he fet tres preguntes:

1. Quins mitjans es fusionen i dins de quin programari?
2. Les tècniques són específiques d'un mitjà o independents? (Manovich, 2013, p. 142-143)
3. Hi ha remescla de debò o només s'han enganxat peces que no es parlen entre elles?

També he mirat l'epub del llibre per assegurar-me que Manovich no parla de cap dels dos casos. No en parla: ni Unreal Engine, ni *The Mandalorian*, ni Rive. Tots dos són posteriors al llibre.

---

## 2. Cas 1 · Unreal Engine i *The Mandalorian*

```mermaid
flowchart LR
    A[Cinema: càmera, òptica, il·luminació] --> E((Volume<br/>entorn únic en temps real))
    B[Videojoc: motor Unreal Engine] --> E
    C[Animació 3D: entorns digitals] --> E
    D[Pantalles LED] --> E
    E --> F[Imatge final captada dins de la càmera]
```

### Què és

A la primera temporada de *The Mandalorian* (Disney+, 2019) el croma verd deixa de ser el decorat. Industrial Light & Magic (ILM), Epic Games i alguns socis més van muntar el **Volume**: un plató envoltat d'una paret de pantalles LED d'uns sis metres d'alçada amb 1.326 pantalles i un sostre també de LED (Baver, 2020; Beier, 2020). Sobre aquestes pantalles, **Unreal Engine**, un motor de videojocs, generava en temps real més de seixanta entorns 3D creats per ILM (ILM, 2020). Quatre ordinadors sincronitzats ho alimentaven i tres operadors podien canviar l'escena, la llum i efectes mentre es rodava. Més de la meitat de la temporada es va filmar així (Epic Games, 2020). El que em sembla més interessant és que el fons reacciona a la càmera quan es mou, la perspectiva del món virtual es recalcula perquè sempre sigui correcta des del seu punt de vista (fxguide, s. d.). Els actors veuen l'entorn, i l'armadura del protagonista reflecteix la llum real del decorat digital. També canvia la manera de treballar, en una producció amb molts efectes, rodatge i postproducció solen quedar separats setmanes o mesos i aquí l'equip pot retocar l'escena des d'una tauleta al costat del director i del director de fotografia.

### Amb les ulleres de Manovich

Per mi això **no és multimèdia, és hibridació**. El cinema i el videojoc no conviuen sense tocar-se, comparteixen un sol entorn, el motor, on hi ha la càmera física, els models 3D, la llum i la pantalla. L'experiència del plató és una, no una suma de parts (Adell, 2014).

Crec que sí que és **remescla profunda de tècniques**. Del cinema ve l'òptica, el moviment de càmera i el llenguatge de pla. De l'animació 3D, els models i els entorns; del videojoc, el renderitzat en temps real i la il·luminació dinàmica. Un motor fet perquè el món reaccioni al jugador ara reacciona a la càmera. És l'efecte *crossover* que Manovich explica amb els filtres de Photoshop quan són tècniques nascudes en un mitjà s'apliquen a un altre quan passen a compartir programari (Manovich, 2013). Una cosa que m'ha cridat molt l'atenció és com es mou la composició. Manovich parla molt d'After Effects com el lloc on es compon per capes, ja al final del procés (Manovich, 2013). Aquí la composició passa al mateix plató i es fa dins la càmera. Els decorats són fitxers digitals modulars i variables on canviar de planeta és carregar una altra escena.

### De solució per a una sèrie a eina per a tothom

Les eines que es van fer per a la sèrie (*nDisplay*, edició multiusuari, composició en directe) ja eren a l'Unreal Engine 4.24 o s'havien d'afegir a la 4.25 i quedaven a disposició de tots els usuaris. No és programari lliure però recorda una mica la cultura de compartir de Gea (2022): una innovació que neix d'un projecte concret acaba sent infraestructura comuna.

---

## 3. Cas 2 · Rive

```mermaid
flowchart LR
    A[Animació: línia de temps, esquelets, interpolació] --> R((Fitxer .riv))
    B[Gràfics vectorials: formes, traços, màscares] --> R
    C[Lògica: màquina d'estats, entrades, dades] --> R
    R --> W[Web]
    R --> M[Mòbil: iOS i Android]
    R --> J[Jocs: Unity i Unreal]
```

### Què és

Rive és una eina per dissenyar i animar de forma interactiva i en temps real. Va néixer com a Flare, de l'empresa 2Dimensions, amb la idea que els dissenyadors treballin directament amb actius que després s'executen tal qual a l'aplicació o al joc accelerats per GPU (2Dimensions, 2018). Avui un sol fitxer `.riv` porta el disseny, l'esquelet, les animacions i la **màquina d'estats**, que és la part que defineix com reacciona l'animació (Rive, s. d.). Aquest fitxer s'executa en web, iOS, Android, Flutter, Unity o Unreal amb biblioteques de codi obert.

### Com funciona

El dissenyador no programa cada reacció. Defineix uns **estats** (per exemple, repòs, cursor a sobre i clic) i les transicions entre ells. Després, el programari només ha d'avisar que ha passat alguna cosa, com que el cursor ha passat per sobre i la màquina d'estats fa la resta, també barrejar animacions perquè el canvi sigui fluid (Veteto, 2024). L'animació ja no té una durada fixa, ara és un sistema que decideix què ensenyar en cada moment.

### Amb les ulleres de Manovich

Aquí també veig **hibridació i no multimèdia**. Un clip incrustat en una pàgina és multimèdia perquè es reprodueix igual cada vegada. Amb Rive l'animació forma part del programa i reacciona al cursor, a un esdeveniment o a una dada. Animació, gràfics vectorials i lògica de programació queden en un sol objecte i una sola interfície. Pel que fa a les tècniques, la interpolació entre fotogrames clau i els esquelets són específiques de l'animació i venen de la seva tradició. La màquina d'estats és computació genèrica: condicions, esdeveniments i dades. Al juntar-les al mateix fitxer l'animació pot rebre dades com qualsevol altre programa. Manovich també parla d'aquesta capacitat de convertir una peça en moltes versions, que és el principi de variabilitat.

Hi veig també una **remediació de Flash**. Flash unia eina de disseny i entorn d'execució, Rive agafa la idea i corregeix el que Flash tenia de tancat, amb un format i un entorn d'execució oberts i sense connectors (Veteto, 2024). Fins i tot es poden importar fitxers `.fla`, els símbols passen a ser taules de treball i les etiquetes de fotograma, una màquina d'estats. Un mitjà antic s'incorpora al nou, que és el que explica la remediació al mòdul d'Adell. Manovich menciona Flash al llibre només com una eina de creació més, Rive recull la idea per a l'època de les aplicacions.

### Codi obert i comunitat

Les biblioteques d'execució de Rive són en repositoris públics de GitHub (per exemple, [rive-wasm](https://github.com/rive-app/rive-wasm)), així que és la mateixa cultura de repositoris i de reutilització de què parla Gea (2022).

---

## 4. Què en trec i què he afegit jo

Als dos casos no es barreja contingut, es barregen tècniques, i només passa perquè tots dos viuen en un **motor en temps real**: Unreal Engine al plató i el motor de Rive a la pantalla. Manovich diu que la capacitat tècnica d'accedir a fragments d'altres obres és la base de «la remescla» (Manovich, 2013, p. 155-156). A mi em sembla que aquí s'estén a les tècniques, el que es remescla són maneres de fer. Els dos casos es toquen. Rive té un *runtime* per a Unreal Engine, (Rive, s. d.) de manera que una animació de Rive podria ser la interfície d'un joc fet amb el mateix motor que filma una sèrie. No he trobat cap font que ho plantegi així i és la connexió que més m'ha agradat de fer.

- He comprovat a l'epub que cap dels dos casos surt al llibre i he lligat cada cas als conceptes del mòdul (hibridació enfront de multimèdia, tècniques específiques i independents, remescla profunda).
- He connectat els dos casos a partir del *runtime* de Rive per a Unreal.
- Ho he lligat amb la meva PAC2, on vaig passar d'animar a mà a animar amb programari. Rive és un pas més enllà, una animació que ja no és una seqüència sinó un sistema.
- He fet una **petita animació interactiva amb Rive** (`pac3_boto_interactiu.riv`) per provar-ho jo. És un botó circular amb tres animacions (*Idle*, *Hover*, *Press*) unides per una màquina d'estats, amb dues entrades (`hover`, `pressed`) i quatre escoltadors de ratolí (entrar, sortir, prémer i deixar anar). En repòs respira, quan hi passes per sobre creix i quan hi cliques s'encongeix. És petit però és el mateix que explico al cas 2: fotogrames clau (tècnica d'animació) més lògica d'estats (tècnica independent del mitjà) en un sol fitxer.

  ![Animació interactiva feta amb Rive](assets/boto_interactiu.gif)

  Fitxer: [`assets/pac3_boto_interactiu.riv`](assets/pac3_boto_interactiu.riv) (es pot obrir a l'editor de Rive).

### Límits

La hibridació no és neutra. A la producció virtual, la innovació depèn d'estudis amb molts recursos i d'una infraestructura propietària i la cultura compartida de Gea (2022) només arriba fins on l'empresa decideix obrir. Rive és més obert però un fitxer `.riv` continua depenent d'un editor d'una empresa.

### Ús d'eines

He consultat les fonts de la bibliografia i he fet servir l'assistent Claude (Anthropic) per cercar-les i revisar el text.

---

## 5. Bibliografia i recursos

### Bibliografia

- 2Dimensions (2018, 4 de desembre). «Flare launch». *Rive (Medium)*. <https://medium.com/2dimensions/flare-launch-d524067d34d8> 
- Adell, Ferran (2014, 16 d'abril). «Remediación, multimedia e hibridación de los medios». Material docent de l'assignatura Cultura Digital. UOC.
- Adell, Ferran (2014, 28 d'abril). «Técnicas de software, o cómo entender el software». Material docent de l'assignatura Cultura Digital. UOC.
- Baver, Kristin (2020, 15 de maig). «This is the Way: How Innovative Technology Immersed Us in the World of *The Mandalorian*». *StarWars.com*. <https://starwars.com/news/the-mandalorian-stagecraft-feature> 
- Beier, Bela (2020, 21 de febrer). «ILM Details The Mandalorian StageCraft». *Digital Production*. <https://digitalproduction.com/2020/02/21/the-mandalorian-s1-industrial-light-magic/> 
- Epic Games (2020, 20 de febrer). «Forging new paths for filmmakers on *The Mandalorian*». *Unreal Engine Blog*. <https://www.unrealengine.com/blog/forging-new-paths-for-filmmakers-on-the-mandalorian> 
- fxguide (s. d.). «Art of (LED wall) virtual production sets, part two: How you make one». *fxguide*. <https://www.fxguide.com/fxfeatured/art-of-led-wall-virtual-production-sets-part-two-how-you-make-one/> 
- Gea Megías, Miguel (2022). «Herramientas y metodología crowdsourcing para la participación y creación colectiva de conocimiento abierto». A: J. Alberich i D. Sánchez-Mesa (ed.). *Transmedialización y crowdsourcing en la cultura mediática contemporánea* (p. 35-57). Granada: Editorial Universidad de Granada. ISBN 978-84-338-6929-6. <https://mgea.github.io/CCpapers/#/MetodologiaCrowdsourcing/> 
- Industrial Light & Magic (2020, 20 de febrer). «Groundbreaking LED stage production technology created for hit Lucasfilm series *The Mandalorian*». *ILM*. <https://www.ilm.com/groundbreaking-led-stage-production-technology-created-for-hit-lucasfilm-series-the-mandalorian/> 
- Manovich, Lev (2005). *El lenguaje de los nuevos medios de comunicación*. Barcelona: Paidós.
- Manovich, Lev (2013). *El software toma el mando*. Barcelona: Editorial UOC. ISBN 978-84-9064-022-7.
- Rive (s. d.). *Rive*. <https://rive.app/> i <https://rive.app/features> 
- Veteto, Valerie (2024, 5 de desembre). «A new graphics format for the interactive era». *Rive Blog*. <https://rive.app/blog/a-new-graphics-format-for-the-interactive-era>

### Recursos multimèdia

- [Blog d'Epic Games sobre *The Mandalorian*](https://www.unrealengine.com/blog/forging-new-paths-for-filmmakers-on-the-mandalorian)
- [Reportatge de StarWars.com sobre el Volume](https://starwars.com/news/the-mandalorian-stagecraft-feature)
- [Característiques de Rive](https://rive.app/features) · [Documentació](https://rive.app/docs/runtimes)
- [Biblioteca de Rive per a web (GitHub)](https://github.com/rive-app/rive-wasm)

---