# Curs: Istoria psihologiei — quiz-uri pe teme

Fișa cursului pentru skill-ul `curs-mindmap-quiz`. Blocul JSON e citit de scripturi; restul e pentru oameni.

```json
{
  "schema": "quiz-curs-v1",
  "curs": "Istoria psihologiei",
  "manual": "02. ISTORIA PSIHOLOGIEI.pdf",
  "sursa": "Manual UTM, Facultatea de Psihologie (ID), completat cu D.P. Schultz & S.E. Schultz, „O istorie a psihologiei moderne” · recapitulare pe teme și quiz-uri finale",
  "eticheta_capitol": "Tema",
  "capitole": [
    {"nr": 1, "titlu": "Istoria psihologiei și începuturile cunoașterii psihologice", "pagini": "8–16", "pagini_schultz": "23–47", "subtitlu": "Curs: U1 · Schultz: cap. 1", "atentionare": "La curs, profesorul a spus că istoria psihologiei începe odată cu întemeierea ei ca știință, iar ce e înainte, cum sunt credințele vechi și grecii antici, formează „preistoria” ei (aceeași idee ca la Danziger, citat de Schultz, p. 26). Accentul la examen cade probabil pe istoria propriu-zisă, așa că nu zăbovi mult pe această temă. Filosofii moderni (Descartes, Locke, din Tema 3) rămân importanți: Schultz îi tratează ca fundalul direct al psihologiei științifice."},
    {"nr": 2, "titlu": "Elemente de psihologie în filosofia greacă", "pagini": "17–24", "subtitlu": "Curs: U2", "pondere_marcaje": {"schultz": 0}, "atentionare": "La curs, profesorul a spus că istoria psihologiei începe odată cu întemeierea ei ca știință, iar ce e înainte, cum sunt grecii antici, formează „preistoria” ei. Accentul la examen cade probabil pe istoria propriu-zisă, așa că nu zăbovi mult pe această temă. Filosofii moderni (Descartes, Locke, din Tema 3) rămân importanți: Schultz îi tratează ca fundalul direct al psihologiei științifice."},
    {"nr": 3, "titlu": "Evoluția preocupărilor psihologice în Evul Mediu și Epoca Modernă", "pagini": "25–32", "pagini_schultz": "48–74", "subtitlu": "Curs: U3 · Schultz: cap. 2"},
    {"nr": 4, "titlu": "Filosofii contemporane cu relevanță psihologică", "pagini": "33–39", "subtitlu": "Curs: U4", "pondere_marcaje": {"schultz": 0}},
    {"nr": 5, "titlu": "Nașterea psihologiei ca știință: asociaționismul, fiziologia și psihofizica", "pagini": "40–46", "pagini_schultz": "75–106", "subtitlu": "Curs: U5 · Schultz: cap. 2–3"},
    {"nr": 6, "titlu": "Introspecționismul: Wundt, Titchener și școala de la Würzburg", "pagini": "47–52", "pagini_schultz": "107–157", "subtitlu": "Curs: U6 · Schultz: cap. 4–5"},
    {"nr": 7, "titlu": "Funcționalismul: influențele (Darwin, Galton, psihologia animală)", "pagini": "", "pagini_schultz": "158–190", "subtitlu": "Schultz: cap. 6 · nu e în curs", "pondere_marcaje": {"schultz": 1}},
    {"nr": 8, "titlu": "Funcționalismul: William James, Hall și școlile de la Chicago și Columbia", "pagini": "", "pagini_schultz": "191–234", "subtitlu": "Schultz: cap. 7 · nu e în curs", "pondere_marcaje": {"schultz": 1}},
    {"nr": 9, "titlu": "Psihologia aplicată: testarea, psihologia clinică și cea industrială", "pagini": "", "pagini_schultz": "235–279", "subtitlu": "Schultz: cap. 8 · nu e în curs", "pondere_marcaje": {"schultz": 1}},
    {"nr": 10, "titlu": "Behaviorismul", "pagini": "53–58", "pagini_schultz": "280–376", "subtitlu": "Curs: U7 · Schultz: cap. 9–11"},
    {"nr": 11, "titlu": "Gestaltismul", "pagini": "59–64", "pagini_schultz": "377–408", "subtitlu": "Curs: U8 · Schultz: cap. 12"},
    {"nr": 12, "titlu": "Nativismul și psihologia genetică", "pagini": "65–70", "pagini_schultz": "503, 513", "subtitlu": "Curs: U9 · Schultz: cap. 15 (Piaget)"},
    {"nr": 13, "titlu": "Psihanaliza: Freud, Jung, Adler, Horney", "pagini": "71–77", "pagini_schultz": "409–479", "subtitlu": "Curs: U10 · Schultz: cap. 13–14"},
    {"nr": 14, "titlu": "Psihologia conduitei și psihologia umanistă", "pagini": "78–82", "pagini_schultz": "480–497", "subtitlu": "Curs: U11 · Schultz: cap. 14"},
    {"nr": 15, "titlu": "Psihologia cognitivă și evoluțiile contemporane", "pagini": "", "pagini_schultz": "498–526", "subtitlu": "Schultz: cap. 15 · nu e în curs", "pondere_marcaje": {"schultz": 1}}
  ],
  "runde": {"1": {"vizibile": 15, "ascunse": 5}, "2": {"vizibile": 15, "ascunse": 5}},
  "min_exemple_noi": 5,
  "exceptii": {
    "5": {"1": {"vizibile": 20, "ascunse": 10}, "2": {"vizibile": 20, "ascunse": 10}},
    "6": {"1": {"vizibile": 20, "ascunse": 10}, "2": {"vizibile": 20, "ascunse": 10}},
    "8": {"1": {"vizibile": 20, "ascunse": 10}, "2": {"vizibile": 20, "ascunse": 10}},
    "9": {"1": {"vizibile": 20, "ascunse": 10}, "2": {"vizibile": 20, "ascunse": 10}},
    "10": {"1": {"vizibile": 20, "ascunse": 10}, "2": {"vizibile": 20, "ascunse": 10}},
    "13": {"1": {"vizibile": 20, "ascunse": 10}, "2": {"vizibile": 20, "ascunse": 10}}
  },
  "tipuri_extra": [],
  "test_final": {"intrebari": 30, "raport_baza_aplicatii": 2, "seed": 1},
  "noutate": {"min_nou": 0.7},
  "test_orb": {"nivel": "oprit"},
  "marcaje": {
    "schultz": {"text": "Schultz", "fundal": "#fff3b0", "bordura": "#e0b400", "comutator": "Marchează întrebările din Schultz", "pondere": 0.3}
  },
  "pagini": {"capitole": {"1": "https://claude.ai/artifact/4ZEEdcqLDbZ36y62nC5tn3", "2": "https://claude.ai/artifact/DTp5MR7miby51eF6BoyYpb", "3": "https://claude.ai/artifact/5jUNDa38WE2vMsGDhFskdo", "4": "https://claude.ai/artifact/DgC6wR9GigTFf3HriAQGrz", "5": "https://claude.ai/artifact/U27W4dkvQCh8LpoSmPLHuV"}, "asamblata": "https://claude.ai/artifact/Kcj3hS2NDQe1WvVTbsfBkk"}
}
```

## Cele două surse
- **Manualul (cursul)**: `02. ISTORIA PSIHOLOGIEI.pdf`, în proiect. E materia de examen și scheletul fiecărei teme.
- **Cartea**: D.P. Schultz & S.E. Schultz, „O istorie a psihologiei moderne” (569 de pagini). Textul extras din stratul OCR stă în fișierul `O istorie a psihologiei moderne - text.md` (în proiect), cu marcaje `<!-- p. N -->` pentru numărul paginii din carte. Originalul: `C:\Psi\An1_Sem1\Istoria Psihologiei\O istorie a psihologiei moderne.pdf` pe laptop. Din carte se citesc doar paginile temei (din `pagini_schultz`, în lista temelor; subtitlul nu mai arată pagini, cerință a utilizatoarei, 11.12), căutând în text, nu tot fișierul.
- OCR-ul are greșeli mărunte (de pildă „Herb ar t”, „Iui”, „Homey” pentru Horney, „Sinet” pentru Binet); se corectează la scriere, nu se reproduc.

## Reguli pentru informația din carte (cerințe ale utilizatoarei, 11.12.2026)
- **Ce intră** în Mind Map și în quiz-uri: informația istorică — datele, lucrările principale, laboratoarele, revistele, instituțiile, „primele” de orice fel; formarea fiecărui psiholog (la cine a studiat, ce l-a influențat, ce a preluat, ce a respins); contextul care a schimbat direcția psihologiei (economic, războaiele, Zeitgeist-ul); curentele, definițiile, conceptele, metodele, sistemele, criticile și contribuțiile; legăturile dintre curente (cine reacționa împotriva cui). Scopul: parcursul psihologiei până azi și întrebările de examen.
- **Ce nu intră**: poveștile de deschidere ale capitolelor, anecdotele, viața personală (boli, relații, căsnicii, scandaluri, ciudățenii), rivalitățile povestite ca bârfă, fragmentele „Din scrierile lor” ca atare (ideile din ele pot intra, citatele lungi nu).
- **Zona gri**: un detaliu biografic intră doar dacă cartea îl folosește ca să explice o idee (de pildă bolile din copilărie ale lui Adler → inferioritatea de organ) și se formulează neutru, într-o propoziție.
- **Proporția**: la temele cu ambele surse, cam 30% din întrebări (vizibile și ascunse, pe fiecare rundă) vin exclusiv din carte, iar restul din curs. Temele 2 și 4 sunt doar din curs; temele 7, 8, 9 și 15 doar din carte (`pondere_marcaje` în listă). La tema 12 cartea are foarte puțin (Piaget pe câteva pagini, Chomsky deloc): din carte cât se poate, iar abaterea se notează la „Note pe capitole”.
- **Marcajul**: nodurile, elementele de listă sau ramurile al căror conținut vine din carte au `"marcaj": "schultz"` (eticheta galbenă „Schultz”, fără punct în față: cerință a utilizatoarei, 11.12). Întrebările din carte au `marcaj="schultz", pagina=N` în `Q(...)` (N = pagina din carte, din marcajele `<!-- p. N -->`). În quiz, comutatorul „Marchează întrebările din Schultz” e implicit oprit: eticheta apare în explicație, după răspuns; pornit, apare lângă enunț. La temele doar din carte, marcajul se pune tot la întrebări (pentru pagină); în Mind Map, ramurile nu se mai marchează una câte una, fiindcă subtitlul spune deja că tema e din carte.
- **Contradicții**: când cartea și cursul diferă (o dată, o atribuire, o grafie), întrebările folosesc varianta din curs; diferența se notează în nodul din hartă („Schultz: …”) și la „Note pe capitole”, nu se testează.
- **Trimiterile la carte în texte** se fac doar prin pagină („Schultz, p. 312”), nu „cap. 9”: validatorul respinge „cap. N” fără titlul unei teme. Unitățile cursului se scriu „U7”, nu „Unitatea 7”, din același motiv.
- **Explicațiile** întrebărilor din carte pot spune „Schultz, p. N”; eticheta cu pagina o adaugă oricum pagina.

## Ponderea temelor
Manualul are 85 de pagini, din care unitățile ocupă 75. Din carte intră 504 pagini (pp. 23–526, fără glosar, bibliografie și indexuri).

| Tema | Curs | Pagini curs | Schultz | Pagini carte | Întrebări pe rundă |
|---|---|---|---|---|---|
| 1 | U1 | 9 | cap. 1 | 25 | 15+5 |
| 2 | U2 | 8 | — | 0 | 15+5 |
| 3 | U3 | 8 | cap. 2 (prima parte) | 27 | 15+5 |
| 4 | U4 | 7 | — | 0 | 15+5 |
| 5 | U5 | 7 | cap. 2 (asociaționismul) + cap. 3 | 32 | 20+10 |
| 6 | U6 | 6 | cap. 4–5 | 51 | 20+10 |
| 7 | — | 0 | cap. 6 | 33 | 15+5 |
| 8 | — | 0 | cap. 7 | 44 | 20+10 |
| 9 | — | 0 | cap. 8 | 45 | 20+10 |
| 10 | U7 | 6 | cap. 9–11 | 97 | 20+10 |
| 11 | U8 | 6 | cap. 12 | 32 | 15+5 |
| 12 | U9 | 6 | cap. 15 (Piaget) | ~2 | 15+5 |
| 13 | U10 | 7 | cap. 13–14 (până la p. 479) | 71 | 20+10 |
| 14 | U11 | 5 | cap. 14 (pp. 480–497) | 18 | 15+5 |
| 15 | — | 0 | cap. 15 (fără Piaget) | 29 | 15+5 |

Temele mari (20+10 pe rundă) au peste 40 de pagini în carte sau combină mai multe capitole (cerință a utilizatoarei, 11.12).

Plan de sesiuni: câte o temă mare pe sesiune (5, 6, 8, 9, 10, 13); temele mici câte două (1+2, 3+4, 7+11, 12+14, 15); la final pagina asamblată.

## Setări
- Teme „funcționale” în locul unităților cursului (cerință a utilizatoarei, 11.12): cele 11 unități plus funcționalismul, psihologia aplicată și psihologia cognitivă din carte, în ordine istorică. Eticheta e „Tema”, ca numerotarea să nu se confunde cu U1–U11 din curs; subtitlul fiecărei teme arată unitatea din curs și capitolele din carte.
- Cotă de noutate activă (min. 70% „nou”), ca la 14.11.2026. Testul orb e oprit (cerință a utilizatoarei, 11.12): noutatea o apreciază autorul întrebărilor.
- Titlurile temelor care corespund unităților păstrează titlul din curs, uniformizat cu „:” unde e cazul.
- Atenționarea de sub titlul unei teme (`atentionare` în lista temelor, casetă roșie „Atenție: …”) e o opțiune generală a skill-ului, adăugată pe 11.12 pentru Temele 1–2.
- Eticheta „Schultz”, comutatorul din quiz și subtitlul temei sunt opțiuni generale ale skill-ului (`marcaje` și `subtitlu`), adăugate pe 11.12.
- Scripturile din skill-ul încărcat în cont (zip-ul) sunt mai vechi decât cele din `C:\Psi\_Claude\curs-mindmap-quiz` și nu au `marcaje`, `subtitlu` și `Q(..., marcaj, pagina)`. Tema 5 (11.12) s-a construit cu scripturile de pe laptop, aduse prin conexiunea cu laptopul (folderul, doar citire). Până se reface zip-ul, sesiunile următoare trebuie să facă la fel.

## Note pe capitole
- Tema 1: U1 și Schultz pornesc istoria din puncte diferite. U1 o scrie „de la începuturi” (credințele despre suflet, apoi psihologia filosofică); Schultz o începe în secolul al XIX-lea și numește abordările filosofice „preistorie” (Danziger, p. 26). E o diferență de abordare, nu o contradicție: apare în nodul „Danziger: «preistoria» psihologiei”, iar întrebările nu le pun una împotriva celeilalte. Din Schultz au rămas pe dinafară anecdotele (Freud și cocaina, regimul de studiu al lui Skinner, poveștile de discriminare la interviuri, schimbările de nume); exemplele de date pierdute (Watson, Fechner, Ebbinghaus, Jung, Köhler, Freud) intră doar ca ilustrare a problemei istoriografice, într-o listă neutră. Tabelul școlilor de gândire (structuralism → psihologia cognitivă, după planul cărții, pp. 45–46) servește ca hartă pentru temele 6–15. U1 numește în „Rezumat” fazele lui Comte și în „Concluzii” cele trei etape ale psihologiei; ambele intră în ramura „Fazele cunoașterii și etapele psihologiei”.
- Tema 2: doar din curs. Datele din U2 au câteva inexactități (Anaximandru 640–545 î.e.n., prezentat după Anaximenes ca „încheiere a ciclului”; Heraclit „504 –” fără an de final; Aristotel 383 în loc de 384); nu se testează date, iar Anaximandru e păstrat în ordinea din curs. Concluziile U2 descriu operațiile gândirii și intelectul activ/pasiv la Aristotel; au intrat în ramura „Aristotel”. Ultima ramură („Privire de ansamblu și legături”) are un tabel cu principiul lumii și sufletul la fiecare gânditor și trimiteri la Tema 1 (respirația, inima, transmigrarea).
- Temele 1–2 (cerință a utilizatoarei, 11.12): profesorul a spus la curs că istoria psihologiei începe cu întemeierea ei ca știință, iar grecii antici sunt „preistoria”; accentul la examen cade probabil pe istoria propriu-zisă. Temele 1 și 2 au atenționarea sub titlu. Utilizatoarea nu mai știe sigur dacă profesorul i-a inclus și pe medievali în „preistorie”, așa că atenționarea nu-i mai pomenește (corectat pe 11.12). Filosofii moderni (Descartes, Locke) rămân importanți: Schultz îi tratează ca fundal direct al psihologiei științifice (pp. 26–27 și pp. 48–74), iar atenționarea o spune.
- Tema 3: U3 + Schultz pp. 48–74 (spiritul mecanicist, Descartes, pozitivismul și materialismul, Locke, Berkeley și începutul lui Hume; pagina 74 se oprește la Hume, iar „impresiile și ideile” din Schultz încep pe p. 75, deci Hume e luat din U3, plus concluzia de pe p. 74 că, fără Dumnezeu, nu putem ști dacă lumea externă există). Hartley, James Mill și J.S. Mill (Schultz pp. 75–) rămân pentru Tema 5. Din Schultz au rămas pe dinafară anecdotele: rața care defeca ca poveste de deschidere, viața lui Descartes (visele, regina Christina, înmormântarea), Comte, Locke și Berkeley ca biografie, Babbage și flașnetarii, Ada Lovelace ca fiică a lui Byron, halucinația lui La Mettrie (rămâne doar teza lui). Automatele intră doar ca model al ideii „omul-mașină”. Contradicții, netestate: Berkeley are în U3 anii 1685–1735, în Schultz 1685–1753 (nodul „Esse est percipi” notează „în U3”); glanda pineală e în U3 unul dintre „sediile mai importante” ale sufletului, în Schultz punctul unic al interacțiunii (nodul o spune pe amândouă). Tabula rasa: U3 o dă lui Locke, Schultz notează că ideea apăruse la Aristotel (listă marcată). Concluziile U3 (Kant: intuiție, sensibilitate, fenomen, materie și formă, spațiul și timpul) au o ramură proprie, cu un tabel „gânditor – sursa cunoașterii – ideea-cheie”. U3 pomenește Hume și legile asocierii, care revin în U5: Tema 5 nu le mai testează pe ale lui Hume decât prin legătura cu asociaționismul. Despre atenționarea „preistoriei”: Tema 3 nu o primește. Descartes, Locke și ceilalți moderni sunt importanți, iar despre medievali nu e sigur ce a spus profesorul (11.12). Scripturile din laptop nu au oricum opțiunea `atentionare`.
- Tema 4: doar din curs (U4). Rezumatul U4 (schimbarea adusă de Kant, ruptura științei de filosofie în secolul al XIX-lea) și concluziile (filosofia rămâne relevantă) au ramura de deschidere. Hegel apare doar cu definiția fenomenologiei. Ultima ramură are un tabel cu existențialiștii (concept-cheie, calea spre existența autentică). Distractori legați de Tema 3: îndoiala metodologică (Descartes) față de epoche, senzația și reflecția (Locke) față de instinct și inteligență, spațiul și timpul (Kant).
- Tema 5: U5 integral + Schultz pp. 75–106 (de la Hume la Hartley, James Mill și J.S. Mill, apoi influențele fiziologiei, cu Helmholtz, Weber și Fechner, până la „întemeierea oficială”, p. 105). Herbart, neoasociaționismul și neoconexionismul sunt doar în U5; Hartley, James Mill, cercetarea creierului, „De ce Germania” și metodele psihofizicii doar în Schultz. Ramura „Hartley și James Mill” e marcată întreagă; nodurile mixte (Hume, Helmholtz, legile lui Weber și Fechner, psihofiziologia) au textul din U5, iar detaliile din carte stau în liste marcate „Schultz, p. N”. Tabelul „gânditor – legile asocierii – mintea și rezultatul” stă în ramura „John Stuart Mill și Herbart”. Din Schultz au rămas pe dinafară: povestea asistentului de la Greenwich (rămân doar Bessel și ecuația personală, cu „Greenwich, 1795” ca reper), educația lui J.S. Mill, depresia lui, relația cu Harriet Taylor și eseul despre femei, sinuciderea lui Müller, demonstrațiile lui Aldini, accidentul și boala lui Helmholtz, boala și vindecarea lui Fechner, pseudonimul „Dr. Mises”, francizele și târgurile frenologilor (rămân ca listă neutră Spurzheim, Combe, frații Fowler, revista din 1838 și selecția angajaților). Zona gri: principiul plăcerii al lui Fechner, care l-a influențat pe Freud, apare o dată, neutru, fără povestea bolii. Diferențe de accent, netestate: U5 îl pune pe J.S. Mill „pe urmele” tatălui său, Schultz subliniază că i-a contestat viziunea mecanicistă (în hartă: „J.S. Mill: cele trei teze” și „Chimia mentală”, alăturate); U5 spune că Helmholtz a studiat „viteza influxului nervos în funcție de timpul de reacție”, Schultz, că a măsurat-o pe nervul de broască și a abandonat timpii de reacție la oameni (nodul are textul din U5 și lista din Schultz; întrebarea de bază e despre broască, cu marcaj). U5 spune la Weber „raportul diferențial și valoarea stimulului etalon rămân constante”, formulare neclară; harta o redă ca raport constant, iar întrebările folosesc raportul constant (Schultz: 1:40). U6 numește 1879 „adevăratul început” al psihologiei, iar U5 spune că momentul exact nu se poate stabili: nicio întrebare nu le pune față în față.
- Tema 6: cursul pomenește concepția lui William James despre conștiință (U6). Detaliile din carte despre James merg la tema 8; la tema 6, doar conștiința la James, așa cum o dă cursul, plus ce leagă direct de introspecționism.
- Tema 13 și tema 14 își împart cap. 14 din carte: neofreudienii (Anna Freud, Klein, Kohut, Jung, Adler, Horney) la tema 13; psihologia umanistă (Maslow, Rogers) și psihologia pozitivă la tema 14.

## Teme testate
- Tema 1: psyché/psychron, pneumatologia, psiholog vs teolog, respirația ca preocupare inițială, aspectele raportului suflet–corp; egiptenii (pasărea, îmbălsămarea, inima-motor, moartea prin expirație, persoana în miniatură); chinezii (inima-sediu, creierul-sediu al senzațiilor, cele trei categorii de funcții); indienii (Atman–Brahman, organele sufletului, sediu efectiv/empiric, nervii aferenți/eferenți, karma, stările lui Atman, reîncarnarea ca condamnare); grecii (sufletul-dublură, visele cu morții, Cerber, Charon, Câmpiile Elizee); fazele lui Comte, etapele psihologiei, cele două moduri de a scrie istoria. Schultz: metodele ca deosebire față de filosofie, Danziger („preistoria”), datele istorice vs științifice, Einfall/traducerea, teoria naturalistă, descoperirile simultane, Zeitgeist-ul în știință, Kuhn (revoluție, stadiu preparadigmatic), oportunitățile economice, războaiele și relocarea în SUA, ciclul școlilor de gândire.
- Tema 2: Thales (nemurirea prin mișcare, gradarea simțitor/gânditor, apa), Anaximenes (moartea ca aer, Universul care respiră și obiecția adversarilor), Anaximandru (sufletul ca transformare a elementelor, originea viețuitoarelor), Pitagora (metempsihoza, corpul mai însuflețit, armonia), Heraclit (bivalența logosului, focul din inimă), eleații (gândire vs sensibilitate, a gândi = a fi), Anaxagoras (limitele senzațiilor, nous-ul), Empedocle (mișcarea substanțelor interne), Democrit (atomii și mortalitatea, sufletul difuz, emanațiile, exitus), Socrate (gândirea însăși, generalizare și abstractizare, sclavul și reminiscența, sufletul peste natură), Platon (sediile funcțiilor, cetatea, mitul cavernei, imaginația), Aristotel (regiunile sufletului, sufletul formă a trupului, operațiile gândirii, intelectul activ/pasiv, De anima).

- Tema 3: Augustin (senzația, credința înaintea înțelegerii), Toma (forma unică a corpului, intelectul agent, revelația și rațiunea), trecerea de la esență la fenomen, Descartes (animal rațional, substanța cugetătoare, pasiunile, îndoiala), Spinoza (Deus sive natura, afectele), Leibniz (ordinea prestabilită, ierarhia sufletelor), Locke (senzație și reflecție, tabula rasa, discernământul, operațiile ideilor complexe, memoria animalelor), Berkeley (ideile simțurilor vs ale imaginației), Hume (impresii și idei), Kant (spațiul și timpul, materie și formă, împăcarea disputei). Schultz: mecanicismul, Descartes (interacțiunea mutuală, glanda pineală, actul reflex), calitățile primare și secundare (cele trei vase), mentalismul, asocierea senzațiilor, percepția profunzimii, pozitivismul și cele trei fundamente, Hume fără Dumnezeu, Ada Lovelace.
- Tema 4: Bergson (metoda introspectivă, elanul vital pe două căi, instinct vs inteligență, intuiția incomunicabilă, spațializarea duratei, arta și creația, misiunea filosofiei), Hegel (fenomenologia), Husserl (epoche, eul pur, cele două etape, egologie vs psihologie pură, intenționalitatea, reflexia, noetic vs noematic), Kierkegaard (existența autentică, angoasa, clipa), Jaspers (iluminarea, comunicarea), existențialismul creștin (participare, revelație), Heidegger (ființa în lume, grija, Nimicul), Sartre (greața, condamnat să fie liber, fuga de libertate), Camus (absurdul), Kant și ruptura științei de filosofie.
- Tema 5: reticența față de psihologie (obiectul greu de măsurat, opoziția religioasă și academică), Comte (cine observă n-are ce observa), cele două curente, asociaționismul, Aristotel (contiguitate, asemănare, contrast), Locke (ideile ca asociații), Hume (cele trei legi, cauza–efectul ca noutate, asemănarea), J.S. Mill (cele trei teze, intensitatea ca repetiție, apa, pozitivismul logic), Herbart (psihologie măsurabilă, sistemul de reprezentări, stările afective din idei, leul din cușcă), neoasociaționismul, psihofizica și transdisciplinaritatea, psihofiziologia (Müller, Bernard), Helmholtz (vederea, auzul, viteza influxului), Weber (simțul tactil ca conglomerat, chinestezia, sensibilitatea mai fină la stimulii slabi, legea lui Weber, calcul 200→205 / 400→410 g), Fechner (măsurarea, legea logaritmică, calcul 1→10→100 becuri). Schultz: Hartley (contiguitate și repetiție), James Mill (mintea pasivă, mintea-mașină), J.S. Mill (chimia mentală, lumina albă, casa ca sumă vs calitate nouă), Hume (tunetul și fulgerul), Müller (energiile specifice), Bessel (ecuația personală), extirparea (Flourens), metoda clinică (Broca), frenologia și critica ei, de ce Germania, Helmholtz (broasca, 27,5 m/s), pragul între două puncte, senzațiile musculare (1:40 vs 1:30), metoda erorii medii, psihofizica internă vs externă.

## Starea curentă
- [x] Tema 1 — 11.12.2026: 8 ramuri (54 de noduri, 15 liste, 1 tabel: școlile de gândire), 3 ramuri și 4 noduri marcate „Schultz”; 15+5 / 15+5 întrebări, 12 exemple noi în Runda 2; Schultz 9/30 vizibile, 3/10 ascunse; noutate 37/40.
- [x] Tema 2 — 11.12.2026: 8 ramuri (38 de noduri, 10 liste, 1 tabel: principiul lumii și sufletul la fiecare gânditor); 15+5 / 15+5 întrebări, 11 exemple noi în Runda 2; doar din curs; noutate 37/40.
- [x] Tema 3 — 11.12.2026: 8 ramuri (53 de noduri, 26 de liste, 1 tabel: gânditor – sursa cunoașterii – ideea-cheie), 1 ramură (spiritul mecanicist), 12 noduri și 1 listă marcate „Schultz”; 15+5 / 15+5 întrebări, 13 exemple noi în Runda 2; Schultz 9/30 vizibile, 3/10 ascunse; noutate 37/40.
- [x] Tema 4 — 11.12.2026: 8 ramuri (38 de noduri, 11 liste, 1 tabel: existențialiștii); 15+5 / 15+5 întrebări, 13 exemple noi în Runda 2; doar din curs; noutate 37/40.
- [x] Tema 5 — 11.12.2026: 8 ramuri (56 de noduri, 32 de liste, 1 tabel: gânditor – legile asocierii – mintea și rezultatul), 1 ramură (Hartley și James Mill), 25 de noduri și 8 liste marcate „Schultz”; 20+10 / 20+10 întrebări, 16 exemple noi în Runda 2; Schultz 12/40 vizibile, 6/20 ascunse; noutate 57/60.
- [ ] Tema 6
- [ ] Tema 7
- [ ] Tema 8
- [ ] Tema 9
- [ ] Tema 10
- [ ] Tema 11
- [ ] Tema 12
- [ ] Tema 13
- [ ] Tema 14
- [ ] Tema 15
- [x] Pagina asamblată — 11.12.2026: temele 1–5 (160 de întrebări vizibile, 60 ascunse), 2 quiz-uri finale (30+30); artefact la `pagini.asamblata`, pe GitHub `An1_Sem1/IstoriaPsihologiei.html` (link în index.html). Se reface la cerere, pe măsură ce se adaugă teme.
