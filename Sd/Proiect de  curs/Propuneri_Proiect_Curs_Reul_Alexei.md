# Propuneri de proiect -- Course Project

**Student:** Reul Alexei\
**Grupa:** INFA-241\
**Proiect de referință:** [Study Planner --
GitHub](https://github.com/ReulAlex/studyplanner)\
**Etapă:** Propunerea a două candidate de proiect\
**Document:** Versiunea 1.0

------------------------------------------------------------------------

## 1. Scopul documentului

Acest document prezintă două idei de sisteme software care pot fi
dezvoltate și analizate pe parcursul proiectului de curs. Propunerile
sunt formulate astfel încât fiecare să aibă:

-   un beneficiar principal și un rezultat clar;
-   un număr limitat de actori sau sisteme externe;
-   cinci cerințe funcționale principale;
-   cel puțin o operație importantă de citire;
-   cel puțin un flux care modifică datele;
-   date persistente;
-   un scenariu realist de timeout, defectare a unei dependențe sau
    întrerupere a procesului.

În această etapă sunt descrise problema, utilizatorii și
funcționalitățile. **Nu este selectată și nu este impusă o arhitectură
tehnică nouă.** Deciziile de arhitectură și tehnologie vor fi luate la
checkpoint-urile indicate în cadrul cursului.

## 2. Candidat principal -- Study Planner

### 2.1. Prezentare generală

**Study Planner** este o aplicație web destinată studenților, care îi
ajută să-și organizeze activitățile academice într-un singur loc.
Utilizatorul își poate crea un cont, se poate autentifica și poate
gestiona sarcini de studiu, stabilind pentru fiecare un termen-limită, o
prioritate și un status.

Propunerea se bazează pe proiectul existent publicat în repository-ul
GitHub
[ReulAlex/studyplanner](https://github.com/ReulAlex/studyplanner).
Conform descrierii repository-ului, aplicația include în prezent
înregistrare și autentificare, administrarea sarcinilor, actualizarea
statusului, ștergerea sarcinilor, afișarea progresului și un calendar cu
termene-limită.

### 2.2. Problema și rezultatul urmărit

Studenții trebuie să gestioneze simultan teme, proiecte, teste și alte
activități academice. Atunci când aceste informații sunt păstrate în
locuri diferite, poate deveni dificilă urmărirea termenelor și a
progresului.

**Promisiunea produsului:** Study Planner oferă studentului o imagine
centralizată asupra sarcinilor sale și îl ajută să identifice ce trebuie
realizat și până când.

**Beneficiar principal:** studentul care utilizează aplicația pentru
organizarea activităților academice.

### 2.3. Obiective

1.  Centralizarea sarcinilor academice ale unui utilizator.
2.  Urmărirea termenelor-limită și a priorităților.
3.  Actualizarea rapidă a stării unei sarcini.
4.  Oferirea unei imagini de ansamblu asupra progresului.
5.  Păstrarea datelor astfel încât sarcinile să fie disponibile și după
    închiderea sesiunii.

### 2.4. Actori și sisteme externe

  -----------------------------------------------------------------------
  Actor / sistem                      Rol
  ----------------------------------- -----------------------------------
  Student                             Creează contul, se autentifică și
                                      își gestionează sarcinile.

  Sistemul Study Planner              Validează cererile, aplică regulile
                                      aplicației și prezintă informațiile
                                      utilizatorului.

  Baza de date                        Păstrează conturile și sarcinile în
                                      mod persistent.
  -----------------------------------------------------------------------

Studentul este singurul actor uman principal. Sistemul și baza de date
sunt componente implicate în realizarea funcționalităților, nu
utilizatori independenți.

### 2.5. Limitele proiectului

**Inclus în scop:**

-   înregistrarea și autentificarea utilizatorilor;
-   vizualizarea sarcinilor utilizatorului autentificat;
-   adăugarea, modificarea statusului și ștergerea sarcinilor;
-   păstrarea termenelor-limită și a priorităților;
-   afișarea progresului și a calendarului cu deadline-uri.

**În afara scopului inițial:**

-   rețea socială sau comunicare între studenți;
-   administrarea instituțiilor de învățământ;
-   integrare cu toate platformele universitare;
-   plăți sau abonamente;
-   sincronizare automată cu servicii externe de calendar;
-   funcționalități complexe de inteligență artificială.

Aceste limite mențin proiectul suficient de restrâns pentru analiza
inginerească din cadrul cursului.

### 2.6. Cerințe funcționale

  -----------------------------------------------------------------------
  ID                      Cerință funcțională     Rezultat observabil
  ----------------------- ----------------------- -----------------------
  FR-01                   Sistemul trebuie să     Contul este creat sau
                          permită crearea unui    utilizatorul primește o
                          cont de student.        eroare de validare.

  FR-02                   Sistemul trebuie să     Utilizatorul este
                          permită autentificarea  autentificat sau
                          utilizatorului.         primește un mesaj de
                                                  eroare.

  FR-03                   Sistemul trebuie să     Este afișată lista
                          afișeze sarcinile       sarcinilor proprii,
                          asociate utilizatorului inclusiv termenele și
                          autentificat.           prioritățile
                                                  disponibile.

  FR-04                   Sistemul trebuie să     Sarcina este salvată,
                          permită adăugarea unei  iar statusul actualizat
                          sarcini și actualizarea este reflectat în
                          statusului acesteia.    listă.

  FR-05                   Sistemul trebuie să     Sarcina este eliminată,
                          permită ștergerea unei  iar informațiile de
                          sarcini și afișarea     progres sunt
                          progresului general.    recalculate.
  -----------------------------------------------------------------------

**Notă:** Repository-ul menționează și calendarul cu deadline-uri.
Acesta este păstrat ca funcționalitate inclusă în scopul produsului și
poate fi detaliat în cerințele următoarei etape.

### 2.7. Citire importantă

**Citirea listei de sarcini a studentului autentificat.**

Această operație este importantă deoarece dashboard-ul trebuie să
prezinte informații corecte și actuale. Rezultatul trebuie să conțină
numai sarcinile care aparțin utilizatorului autentificat.

-   **Succes:** lista este afișată, inclusiv cazul în care nu există
    încă sarcini.
-   **Eșec:** utilizatorul primește un mesaj clar dacă informațiile nu
    pot fi încărcate.
-   **Condiție de acces:** un utilizator nu trebuie să poată consulta
    sarcinile altui utilizator.

### 2.8. Flux care modifică datele

**Adăugarea unei sarcini noi.**

1.  Studentul deschide formularul de adăugare.
2.  Introduce titlul sarcinii și informațiile disponibile, precum
    descrierea, termenul-limită și prioritatea.
3.  Sistemul validează câmpurile obligatorii și datele introduse.
4.  Sistemul încearcă să salveze sarcina în baza de date.
5.  Dacă salvarea reușește, sarcina apare în lista studentului.
6.  Dacă salvarea eșuează, sistemul afișează o eroare și nu confirmă
    operația ca fiind reușită.

**Rezultat așteptat:** studentul poate distinge clar între o sarcină
salvată și o încercare de salvare nereușită.

### 2.9. Date persistente și sursa de adevăr

Pentru fiecare tip de informație importantă trebuie să existe o sursă de
adevăr clară.

  -----------------------------------------------------------------------
  Informație                          Sursa de adevăr propusă
  ----------------------------------- -----------------------------------
  Datele contului                     Înregistrarea utilizatorului
                                      păstrată în baza de date.

  Identitatea utilizatorului          Sesiunea de autentificare validată
  autentificat                        de aplicație, asociată contului
                                      persistent.

  Titlul și descrierea sarcinii       Înregistrarea sarcinii din baza de
                                      date.

  Termenul-limită și prioritatea      Înregistrarea sarcinii din baza de
                                      date.

  Statusul sarcinii                   Înregistrarea sarcinii din baza de
                                      date.

  Progresul general                   Valoare calculată din sarcinile
                                      persistente, nu o copie
                                      independentă care poate deveni
                                      inconsistentă.
  -----------------------------------------------------------------------

**Principiu:** baza de date este sursa principală de adevăr pentru
conturi și sarcini. Dashboard-ul și calendarul prezintă datele
existente, fără a deveni surse independente ale acestora.

### 2.10. Scenariu de eșec realist

**Situație:** studentul încearcă să adauge o sarcină, dar conexiunea cu
baza de date nu răspunde la timp.

Comportamentul așteptat:

1.  Aplicația așteaptă răspunsul doar pentru o perioadă limitată.
2.  Dacă operația depășește limita, aceasta este tratată ca nereușită
    sau cu rezultat necunoscut, în funcție de momentul întreruperii.
3.  Utilizatorului i se afișează un mesaj clar: sarcina nu a putut fi
    confirmată ca salvată.
4.  Aplicația nu afișează un mesaj fals de succes.
5.  Înainte de o nouă încercare, sistemul trebuie să evite crearea
    accidentală a două sarcini identice dacă prima operație a fost, de
    fapt, înregistrată.
6.  După restabilirea conexiunii, utilizatorul poate reîncerca și poate
    verifica lista actualizată.

Acest scenariu va permite analizarea timeout-urilor, a reîncercărilor și
a rezultatului incert al unei operații de scriere.

### 2.11. Indicatori de succes

-   Studentul poate crea un cont și se poate autentifica.
-   Studentul poate consulta numai propriile sarcini.
-   O sarcină adăugată cu succes rămâne disponibilă după reîncărcarea
    paginii.
-   Actualizarea statusului este reflectată în dashboard.
-   Erorile de salvare sunt comunicate fără a pretinde că datele au fost
    salvate.
-   Progresul afișat corespunde sarcinilor persistente.

### 2.12. Starea actuală și aspecte de confirmat

Conform README-ului repository-ului, proiectul existent este o aplicație
PHP și MySQL, cu interfață HTML, CSS și JavaScript. Repository-ul
menționează fișiere pentru pagina principală, înregistrare,
autentificare, dashboard și schema bazei de date.

Aceste informații descriu implementarea existentă, nu reprezintă o
decizie obligatorie pentru arhitectura finală a proiectului de curs.

**Aspecte care trebuie verificate în etapele următoare:**

-   structura exactă a tabelelor și relațiile dintre ele;
-   câmpurile obligatorii ale unei sarcini;
-   regulile de validare pentru termene și priorități;
-   comportamentul exact la expirarea sesiunii;
-   modul de tratare a unei salvări întrerupte;
-   regulile de autorizare pentru accesul la sarcini.

------------------------------------------------------------------------

## 3. Candidat alternativ -- Academic Resource Organizer

### 3.1. Prezentare generală

Academic Resource Organizer este un sistem web simplu prin care un
student își poate organiza materialele de învățare pe discipline.
Utilizatorul poate înregistra resurse precum linkuri, documente și
notițe, le poate grupa pe discipline și le poate căuta ulterior.

### 3.2. Problema și rezultatul urmărit

Materialele necesare pentru studiu sunt deseori distribuite în mai multe
locuri: browser, foldere locale, platforme educaționale și aplicații de
notițe.

**Promisiunea produsului:** studentul își poate păstra într-un singur
loc evidența resurselor academice și le poate găsi rapid după disciplină
sau denumire.

**Beneficiar principal:** studentul.

### 3.3. Actori și sisteme externe

  -----------------------------------------------------------------------
  Actor / sistem                      Rol
  ----------------------------------- -----------------------------------
  Student                             Adaugă, organizează, caută și
                                      șterge resurse.

  Sistemul Academic Resource          Validează și gestionează operațiile
  Organizer                           asupra resurselor.

  Baza de date                        Păstrează disciplinele și
                                      metadatele resurselor.

  Serviciu extern de stocare          Păstrează fișierele încărcate, dacă
  (opțional)                          această funcționalitate este
                                      inclusă.
  -----------------------------------------------------------------------

### 3.4. Cerințe funcționale

  -----------------------------------------------------------------------
  ID                      Cerință funcțională     Rezultat observabil
  ----------------------- ----------------------- -----------------------
  FR-01                   Sistemul trebuie să     Studentul poate adăuga
                          permită crearea și      sau redenumi o
                          gestionarea             disciplină.
                          disciplinelor.          

  FR-02                   Sistemul trebuie să     Resursa este
                          permită adăugarea unei  înregistrată și
                          resurse.                asociată unei
                                                  discipline.

  FR-03                   Sistemul trebuie să     Studentul vede lista
                          afișeze resursele unei  resurselor asociate
                          discipline.             disciplinei selectate.

  FR-04                   Sistemul trebuie să     Sunt afișate
                          permită căutarea        rezultatele care
                          resurselor după         corespund criteriilor.
                          denumire sau tip.       

  FR-05                   Sistemul trebuie să     Modificările sunt
                          permită modificarea și  salvate sau resursa
                          ștergerea unei resurse. este eliminată.
  -----------------------------------------------------------------------

### 3.5. Citire importantă

**Afișarea resurselor unei discipline.**

-   **Succes:** sistemul afișează resursele asociate disciplinei
    selectate.
-   **Listă goală:** sistemul comunică faptul că nu există resurse.
-   **Eșec:** sistemul afișează un mesaj dacă datele nu pot fi
    încărcate.

### 3.6. Flux care modifică datele

**Adăugarea unei resurse.**

1.  Studentul selectează disciplina.
2.  Introduce denumirea resursei, tipul și locația acesteia (de exemplu,
    un link).
3.  Sistemul validează informațiile.
4.  Sistemul salvează înregistrarea.
5.  Resursa apare în lista disciplinei.
6.  Dacă salvarea eșuează, utilizatorul primește un mesaj și poate
    reîncerca.

### 3.7. Date persistente și sursa de adevăr

  -----------------------------------------------------------------------
  Informație                          Sursa de adevăr propusă
  ----------------------------------- -----------------------------------
  Discipline                          Înregistrările disciplinelor din
                                      baza de date.

  Denumirea și tipul resursei         Înregistrarea resursei din baza de
                                      date.

  Asocierea resursei cu disciplina    Relația persistentă dintre resursă
                                      și disciplină.

  Fișierul încărcat (dacă există)     Serviciul de stocare; baza de date
                                      păstrează metadatele și referința.
  -----------------------------------------------------------------------

### 3.8. Scenariu de eșec realist

Dacă sistemul folosește un serviciu extern de stocare, încărcarea unui
fișier poate depăși timpul de așteptare sau serviciul poate deveni
indisponibil.

Comportamentul așteptat:

-   utilizatorul primește un mesaj că încărcarea nu a fost confirmată;
-   sistemul nu creează o resursă care indică spre un fișier inexistent;
-   o încercare ulterioară nu trebuie să producă înregistrări duplicate;
-   după restabilirea serviciului, studentul poate reîncerca încărcarea.

Dacă proiectul nu include încărcarea fișierelor, scenariul poate fi
analizat pentru indisponibilitatea bazei de date la salvarea unei
resurse.

### 3.9. Limitele proiectului

**Inclus în scop:** organizarea disciplinelor, înregistrarea resurselor,
afișarea și căutarea acestora, modificarea și ștergerea înregistrărilor.

**În afara scopului inițial:** colaborare în timp real, partajare
publică, platformă completă de cursuri online și stocare cloud de mari
dimensiuni.

------------------------------------------------------------------------

## 4. Compararea candidaților

  -----------------------------------------------------------------------
  Criteriu                Study Planner           Academic Resource
                                                  Organizer
  ----------------------- ----------------------- -----------------------
  Beneficiar principal    Student                 Student

  Rezultat principal      Organizarea sarcinilor  Organizarea
                          și termenelor           materialelor de studiu

  Citire importantă       Lista sarcinilor        Resursele unei
                          personale               discipline

  Operație de scriere     Adăugarea unei sarcini  Adăugarea unei resurse

  Date persistente        Conturi și sarcini      Discipline și resurse

  Eșec realist            Timeout la salvarea     Indisponibilitatea
                          unei sarcini            bazei de date sau a
                                                  stocării

  Legătură cu proiect     Da, repository-ul Study Nu, propunere
  existent                Planner                 alternativă

  Complexitate estimată   Moderată și bine        Redusă spre moderată
                          delimitată              
  -----------------------------------------------------------------------

## 5. Recomandare

**Candidatul recomandat pentru continuarea proiectului este Study
Planner.**

Motive:

1.  Există deja un repository concret, care oferă un punct de plecare
    verificabil.
2.  Problema rezolvată este ușor de înțeles și are un beneficiar clar.
3.  Funcționalitățile pot fi delimitate în cinci cerințe principale.
4.  Sistemul include atât operații de citire, cât și operații care
    modifică date persistente.
5.  Scenariul de timeout la salvarea unei sarcini oferă un caz relevant
    pentru analiza fiabilității și a comportamentului la eșec.
6.  Domeniul este suficient de restrâns pentru a fi documentat și
    evaluat pe parcursul cursului.

Recomandarea nu reprezintă încă o alegere de arhitectură sau de
tehnologie. Aceste decizii vor fi documentate numai la etapele
corespunzătoare ale cursului.

## 6. Presupuneri și întrebări deschise

### Presupuneri

-   Fiecare student are un cont propriu.
-   Sarcinile sunt private și aparțin unui singur utilizator.
-   Datele sarcinilor trebuie păstrate între sesiuni.
-   Progresul poate fi calculat pe baza statusurilor sarcinilor.
-   O operație de scriere trebuie confirmată utilizatorului numai după
    ce rezultatul ei este cunoscut.

### Întrebări deschise

-   Ce statusuri exacte poate avea o sarcină?
-   Prioritatea va avea valori prestabilite sau va fi liber definită?
-   Este permisă modificarea tuturor câmpurilor unei sarcini după
    creare?
-   Cum va fi tratată o sarcină al cărei termen-limită a trecut?
-   Este necesară o funcție de recuperare a parolei?
-   Ce comportament va avea aplicația dacă o operație de salvare se
    întrerupe după ce baza de date a primit cererea?

Aceste întrebări vor fi clarificate în documentația cumulativă, pe
măsură ce proiectul avansează.

## 7. Referințe

1.  Repository GitHub -- **Study Planner**, ReulAlex:\
    https://github.com/ReulAlex/studyplanner
2.  Fișierul README.md din repository -- descrierea funcționalităților,
    tehnologiilor și instalării locale.

------------------------------------------------------------------------

**Autor:** Reul Alexei\
**Grupa:** INFA-241\
**Proiect recomandat:** Study Planner\
**Stadiu:** Propunere inițială -- doi candidați
