1. Definirea unei resurse in contextul aplicatiei
In contextul acestei aplicatii, o resursa reprezinta un punct de interes sau un serviciu disponibil in cadrul campusului universitar (ex: Biblioteca, Cantina, Salile de sport).
Din punct de vedere tehnic, o resursa este un obiect de date stocat in format JSON care contine atribute specifice: nume, tipul locatiei, coordonate/adresa, program de functionare si etichete (tags) pentru identificare rapida.

2. Exemplu de URI si explicarea componentelor
Am utilizat urmatorul URI in aplicatie:
./pages/library.html#schedule

Explicatia componentelor conform standardului:

./pages/ : Calea (Path) – indica directorul unde se afla fisierul in structura de foldere a proiectului.

library.html : Resursa (File) – documentul HTML specific care trebuie incarcat.

#schedule : Fragmentul (Fragment) – un identificator care trimite browserul direct la o anumita sectiune (id) din interiorul paginii (in cazul nostru, tabelul cu programul bibliotecii).

3. Identificarea partilor statice vs. partilor dinamice

Parti statice: Structura HTML a paginilor (Header, Navigatie, Footer), fisierele CSS pentru design si paginile individuale de prezentare (cum este textul fix din library.html). Acestea nu se schimba indiferent de datele utilizatorului.

Parti dinamice: Sectiunea de resurse din index.html. Aceasta este generata prin JavaScript (functia fetch) care citeste datele din resources.json. Daca adaugam o resursa noua in fisierul JSON, interfata se va actualiza automat fara a modifica codul HTML. De asemenea, filtrarea resurselor este o functionalitate dinamica.

4. Clasificarea aplicatiei
Aplicatia poate fi clasificata ca fiind la granita dintre Document-centric si Interactive Web Application:

Este Document-centric deoarece scopul principal este de a furniza informatii textuale si de a ghida utilizatorul prin pagini de continut (Library, Cafeteria).

Are elemente de Interactive Web Application prin utilizarea motorului de filtrare dinamica si a incarcarii asincrone a datelor (AJAX/Fetch), permitand utilizatorului sa interactioneze cu datele fara a reincarca intreaga pagina.