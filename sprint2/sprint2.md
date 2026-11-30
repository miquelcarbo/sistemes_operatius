Captura 1

<img width="942" height="239" alt="image" src="https://github.com/user-attachments/assets/a1b7450a-ab14-472c-9144-3eb0bc5e9374" />

Captura 2

<img width="563" height="80" alt="image" src="https://github.com/user-attachments/assets/0da88727-cfd8-4879-b25d-fb5eb4c859d8" />

Captura 3

<img width="958" height="343" alt="image" src="https://github.com/user-attachments/assets/c01627d3-f7fa-4b3d-859f-f63fe09fc01a" />

Captura 4

<img width="737" height="84" alt="image" src="https://github.com/user-attachments/assets/e26676de-b362-4a4b-8a9a-dc8bbb71d17a" />

Captura 5

<img width="968" height="198" alt="image" src="https://github.com/user-attachments/assets/ec83326f-794c-44b2-97fe-da6b0f7ea074" />


Preguntes

1. Després del nivell 3, el disc semblava buit. On eren realment els vostres fitxers?
Continuaven gravats dins dels blocs de dades del disc (disc.img). El formateig d'alt nivell només havia esborrat i creat de nou l'índex del sistema de fitxers, però no havia sobreescrit el contingut real.

2. Per què els fitxers recuperats tenen noms diferents dels originals?
Perquè els noms originals es desaven a l'índex del sistema de fitxers que es va esborrar en formatar. Com que photorec llegeix el disc bloc a bloc sense índex, els assigna un nom automàtic basat en el número de sector on els troba.

3. Com podeu demostrar que la foto recuperada és exactament la mateixa que l'original?
Calculant-ne l'empremta digital (el hash SHA-256) amb l'ordre sha256sum i comprovant que el codi resultant és idèntic al del fitxer original (originals.sha), cosa que garanteix que són iguals byte a byte.

4. Per què photorec ha trobat la foto i el PDF, però no notes.txt? Com l'heu trobat igualment?
Perquè photorec identifica els fitxers buscant les seves capçaleres (com %PDF o els primers bytes d'un JPG), i un fitxer de text pla no té cap capçalera especial. L'hem trobat llegint directament tot el text llegible de dins del disc amb strings i filtrant la paraula clau amb grep.

5. Quin nivell de formateig heu fet al nivell 3 i quin al nivell 5?

Nivell 3: Formateig d'alt nivell (crea un sistema de fitxers ext4 nou reescrivint només l'índex, sense buidar les dades).

Nivell 5: Formateig de baix nivell (sobreescriu tota la superfície del disc amb zeros mitjançant dd, destruint definitivament les dades).

6. Voleu vendre un USB on teníeu fotos personals. Quin formateig faríeu abans de vendre'l i per què?
Faria un formateig de baix nivell (omplint tot l'USB de zeros amb dd o amb un esborrat segur). Si només fes un formateig ràpid d'alt nivell, el comprador podria recuperar totes les fotos personals fent servir un programa com photorec.
