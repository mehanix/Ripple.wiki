## O aplicatie care doreste sa prezinte lectii ar fi inutila fara lectiile respective, nu?


In timpul fazei de design a aplicatiei Ripple, a aparut problema evidenta a stocarii datelor. Existau mai multe metode prin care putea fi rezolvata aceasta necesitate, de la simple fisiere text stocate local la baze de date remote. 

Cand a trebuit sa aleg ce model de baza de date sa folosesc, am luat urmatorii factori in calcul:

### Continutul care va fi stocat in baza de date
Lectiile vor avea forma si continut variabil, combinandu-se un numar diferit de text, imagini, si pagini ale lectiei per capitol. Asta inseamna ca o structura tabelara ar fi fost greoi de folosit (nu imposibil, ce-i drept, daca foloseam normalizarea datelor pe tipul de informatii, dar... cum natura continutului nu este repetitiva (deci nu as fi folosit acelasi index de mai multe ori) aceasta solutie ar fi fost ineficienta). Asadar, am decis ca folosesc o baza de date NOSQL.

### Spatiul de stocare

Evident, e de preferat ca userul sa nu descarce un intreg pachet de lectii in contextul in care el vrea sa aprofundeze doar anumite subiecte - astfel ar ocupa inutil spatiu de stocare. Desi continutul lectiilor nu este in natura lui un mare consumator de spatiu (doar text + imagini, la momentul curent), gandindu-ma atat la scalabilitate cat si la eficienta am concluzionat ca un model de database local (precum SQLite) nu este o optiune buna, preferand sa merg pe varianta database salvat remote.

### Disponibilitatea continutului

Dar ce se intampla daca o persoana care isi doreste sa invete se afla in situatia in care nu are semnal? (de exemplu in metrou sau in tabara la munte). Pe langa costurile de date care apar in situatia in care preiau datele remotely la fiecare conectare a utilizatorului, apare problema query-urilor limitate pe care le pot da unei baze de date remote. Asadar, ideal ar fi sa dau cache modulelor dorite de utilizator in memoria telefonului.

### Concluzie a analizei

* Baza de date NOSQL - structura flexibila, pe documente
* Stocare remote
* Caching, disponibilitate online (pana la un punct)

Tragand linie, optiunea ideala pentru acest proiect este:
#### Firebase!

Acum, intrebarea e, Cloud Firestore sau Realtime Database?

(TBD)