# LAB 25 — XSS, CSRF i SSRF: od podstaw do analizy ataku

**Kurs:** Cybersecurity Engineer  
**Środowisko:** Kali Linux, Docker, DVWA, OWASP WebGoat  
**Narzędzia:** przeglądarka, DevTools, terminal, Docker Compose  
**Forma oddania:** indywidualne sprawozdanie (Markdown lub PDF)

> **Zasada laboratorium:** testuj wyłącznie lokalne aplikacje udostępnione do ćwiczeń. Nie wykorzystuj kont, sekretów ani systemów produkcyjnych. W zadaniach **nie ma gotowych payloadów ani kodu exploitów**: masz samodzielnie opracować rozwiązanie, pokazać rezultat i wyjaśnić mechanizm.

## 1. Cel i zasady pracy

Ćwiczenia są ułożone **od najprostszych do najtrudniejszych**. Zamiast wykonywać ten sam test kilka razy, będziesz kolejno: obserwować dane w HTTP, tworzyć prosty payload, udowadniać trwałość, analizować DOM, badać sesję użytkownika, przygotowywać własne żądania oraz analizować pobieranie zasobów przez backend WebGoat.

**Legenda trudności:** 🟢 podstawowe · 🟡 średnie · 🟠 trudne · 🔴 zaawansowane.  
**Wymagane:** zadania 0–8.
**Dowód (PoC):** nie wystarczy napisać, że „działa”. Pokaż żądanie, wynik oraz krótką interpretację.

### Zadanie 0 — Przygotowanie środowiska 🟢

1. Uruchom kontenery DVWA i WebGoat przy użyciu zestawu od prowadzącego.
2. Sprawdź ich status i mapowania portów. Nie zakładaj z góry konkretnych adresów localhost.
3. Zaloguj się na kontach laboratoryjnych i ustaw **DVWA Security = Low**.
4. Otwórz **DevTools → Network**. Wykonaj dowolną czynność w DVWA i znajdź jej żądanie HTTP.

**Do raportu:** status kontenerów, adresy/porty, jeden opisany request (metoda, ścieżka, status). Zrzuty tylko tam, gdzie coś potwierdzają.

---

## 2. XSS — skrypty wykonujące się w przeglądarce

### Zadanie 1 — „Odbicie danych” — Reflected XSS w DVWA 🟢

**Moduł:** DVWA → `XSS (Reflected)` · **Poziom:** Low  
**Cel:** znaleźć punkt wejścia i wykonać nieszkodliwy kod JavaScript wyświetlający własny komunikat.

1. Wpisz zwykłe słowo do formularza i wyślij je.
Używam TEST!@#$
2. W DevTools znajdź parametr przekazujący to słowo i wskaż jego lokalizację w odpowiedzi HTML.
Parametr name jest przekazywany metodą GET w adresie URL. Odbicie w aplikacji DVWA odbywa się w odpowiedzi HTML wyświetlając nam: Hello TEST!@#$
3. Przygotuj **własny payload** wywołujący okno dialogowe z krótkim identyfikatorem zadania.
<script>alert('Test XSS - DVWA')</script>
4. Wyślij payload i udowodnij, że został wykonany przez przeglądarkę.
Po wysłaniu payloadu przeglądarka wyświetliła okno dialogowe z komunikatem: Test XSS - DVWA. W response potwierdzono obecność tego skryptu.
Wykonanie tego kodu potwierdza podatność Reflected XSS.
5. Otwórz tę samą stronę bez wstrzykniętego parametru. Sprawdź, czy efekt się utrzymuje.
Po odświeżeniu strony bez nadanych parametrów nie pojawia się już okno dialogowe. Paylod nie został tam na stałe - odróżnieniu od Stored XSS.

**Dowód:** request z parametrem, wynik w przeglądarce i odpowiedź na pytanie: dlaczego to *Reflected*, a nie *Stored* XSS?  

### Zadanie 2 — „Wpis, który wraca” — Stored XSS w DVWA 🟢→🟡

**Moduł:** DVWA → `XSS (Stored)` · **Poziom:** Low  
**Cel:** wykazać różnicę między jednorazową odpowiedzią a payloadem zapisanym przez aplikację.

1. Dodaj zwykły komentarz i zaobserwuj, jak aplikacja go wyświetla.
Name: Tester
Message: To jest komentarz testowy dla lab25.
Wyświetla go jako kolejny wpis w liście gości.
2. Przygotuj **inny komunikat JavaScript niż w Zadaniu 1** i wstaw go w wybrane pole.
<script>alert('lab25-stored-xss')</script>
3. Wyślij formularz, potem odśwież stronę. Sprawdź, czy kod uruchamia się ponownie.
Kod uruchamia się ponownie po odświeżeniu F5 jak zarówno po ponownym wejściu w zakładkę XSS (Stored) - w formie alertu.
4. Zamknij kartę i wróć do modułu. Sprawdź, czy efekt nadal występuje.
Po zamknięciu karty i ponownym uruchomieniu w nowej karcie DVWA -> odpaleniu zakładki SXX (Stored) - ponownie widoczny jest alert.
Po wyczyszczeniu wpisów z księgi gości alert już nie występuje.
5. Przetestuj wpływ ograniczenia długości pola formularza: ustal, czy ograniczenie wynika tylko z interfejsu, czy jest sprawdzane na serwerze. Nie wykraczaj poza lokalne ćwiczenie.
W narzędziach deweloperskich skrót F12 w przeglądarce Firefox sprawdzono atrybut maxlength dla formularza XSS (Stored).
Pole name posiada ograniczenie 10 znaków, pole MEssage do 50 znaków.
Zmodyfikowano ograniczenie w zakładce Inspector w narzędziach deweloperskich z 50 na 150 znaków i serwer nie weryfikuje długości przesyłanej wiadomości.
Udało się wysłać dłuższą treśćz pola Message.
6. Ustal, dlaczego ponowne wyświetlenie zawartości uruchamia kod.
Kod (skrypt), który wpisaliśmy do księgi gości DVWA jest tam zapisany. Powone otwarcie tej pozycji pobiera zapisany wpis i umieszcza go w odpowiedzi HTML.
Potwierdza to mechanizm XSS Stored, ponieważ strona przechowuje niebezpieczne dane i przekazuje.

**Dowód:** wpis przed zapisem, zachowanie po odświeżeniu i opis miejsca trwałego przechowywania danych.  

### Zadanie 3 — „Kto zmienił stronę?” — DOM-based XSS w DVWA 🟡

**Moduł:** DVWA → `XSS (DOM)` · **Poziom:** Low  
**Cel:** rozpoznać ścieżkę od danych w URL do niebezpiecznej operacji na DOM.

1. Zmień język lub inną wartość dostępną w interfejsie modułu.
Z listy została wybrana opcja French i zaakceptowana przyciskiem Select.
2. Ustal, który parametr URL wpływa na dokument.
W adresie URL przeglądarki pojawił sie parametr default=French.
Potwierdzono, że wybór języka jest przekazywany metodą GET.
W DevTools sprawdzono kod strony. JavaScript pobiera wartość z default z adresu URL
i za pomocą document.write() dodaje ją do listy rozwijanej wyboru języka.
Po wpisaniu default=lab25test na stronie - pojawia się nowa opcja o tej nazwie na liście rozwijanej.
4. Przygotuj własny payload odpowiedni do rozpoznanego kontekstu. Pokaż jego efekt w przeglądarce.
English</option></select><script>>alert('lab25-dom-xss')</script>
W parametrze default umieszczono powyższy kod JavaScript wyświetlający komunikat: lab25-dom-xss.
Po otwarciu tego odresu przeglądarka wykonała skrypt i wyświetliła okno dialogowe.
Potwierdzono wykonanie kodu przez przeglądarkę.
5. Porównaj **surową odpowiedź HTML z serwera** z końcowym DOM widocznym w DevTools.
Network -> Response - sprawdzono surowy kod html otrzymany z serwera. Nie zawierał on bezpośrednio wstrzykniętego payloadu.
W zakładcę Inspector widoczny jest wstrzyknięty kod JavaScript.
Kod został dodany przez JavaScript działające w przeglądarce, a nie bezpośrednio przez serwer.
6. Wskaż *source* (źródło danych) i *sink* (miejsce niebezpiecznego użycia).
Source: document.location.href, które pobiera wartość z parametru default (w adresie URL).
Sink: document.write(), wstawia pobraną wartość do dokumentu.
Aplikacja na serwerze nie zabezpiecza wprowadzanych danych i wykonuje je jako kod za pomocą JavaScript.

**Dowód:** adres z parametrem, wynik, source/sink i krótkie porównanie źródła HTML z DOM.  

### Zadanie 4 — „Nie każdy payload pasuje wszędzie” — XSS w WebGoat 🟡→🟠

**Moduł:** WebGoat → lekcja `Cross-Site Scripting` (nazwa/numer zależne od wersji)  
**Cel:** rozpoznać **kontekst wstrzyknięcia**, a nie kopiować payload z DVWA.

1. Wybierz dostępne ćwiczenie XSS w WebGoat i zapisz jego dokładną nazwę/numer.
(A3) Injection -> Cross Site Scripting -> Try It! Reflected XSS (Numer7)
2. Podaj bezpieczny testowy tekst, przeanalizuj request/response lub zmianę w DOM.
Pole numeru karty (Enter your credit card number:): LAB25TEST
Pole 3 znakowego kodu (Enter your three digit access code:): 111
Po kliknieciu Purchase - aplikacja wyswietlila komunikat: 'We have charged credit card:LAB25TEST'
3. Ustal, czy kontrolowana wartość trafia do: tekstu HTML, atrybutu, kodu JavaScript czy operacji DOM.
W Inspector potwierdzono obecnosc wpisanego tekstu w strukturze strony (HTML). Wykorzystywana sa dane uzytkownika do wyswietlania odpowiedzi.
Nie potwierdzono wykonania JavaScript.
4. Opracuj **własny** niewyrządzający szkody payload dla tego konkretnego kontekstu.
Pole numeru karty (Enter your credit card number:): <script>alert('LAB25-WEBGOAT)</script>
Pole 3 znakowego kodu (Enter your three digit access code:): 111
5. Zademonstruj wykonanie albo udokumentuj, dlaczego mechanizm aplikacji zablokował próbę.
Po wyslaniu payloadu '<script>alert('LAB25-WEBGOAT)</script>' dostalismy komunikat "Congratulations".
W zakladce Network -> Response potwierdzono "lessonCompleted": true, a w Inspector znajdowala sie tresc skryptu.
6. Zidentyfikuj rodzaj XSS i uzasadnij na podstawie obserwacji, nie tylko nazwy lekcji.
Jest to Reflected XSS, poniewaz kod przeslany w parametrze field1 metoda GET zostal zwrocony w odpowiedzi JSON i umieszczony na stronie.
Nie zostal na stale zapisany.
7. Wyjaśnij, dlaczego payload z DVWA może nie działać w tej sytuacji.
W DVWA kod trafil bezposrednio do odpowiedzi HTML i zostal wykonany. W WebGoat dane zostaly zwrocone za pomoca JSON.
Skuteczny payload w jednej aplikacji nie musi koniecznie dzialac gdzie indziej.

**Dowód:** numer ćwiczenia, rozpoznany kontekst, payload, efekt i uzasadnienie klasyfikacji.  

---

## 3. CSRF — operacja wykonana z wykorzystaniem sesji użytkownika

### Zadanie 5 — „Rozbierz żądanie na części” — CSRF w DVWA 🟡

**Moduł:** DVWA → `CSRF` · **Poziom:** Low  
**Cel:** zrozumieć mechanikę żądania zmiany hasła **zanim** przygotujesz stronę inicjującą atak.

1. Używając konta laboratoryjnego, wykonaj normalną zmianę hasła w DVWA.
Modul CSRF (Security: Low) wykonano standardowa zmiane hasla na koncie.
W dostepnym w tym module formularzu podano nowe haslo i potwierdzenie nowego hasla, nastepnie kliknieto Change.
2. W Burp Suite lub DevTools przechwyć żądanie modyfikujące hasło.
Wykorzystano DevTools w Firefox.
3. Zapisz metodę, ścieżkę, parametry, istotne nagłówki i sposób dołączenia cookie sesji (wartości cookie zamaskuj w raporcie).
Metoda: GET
Sciezka: /vulnerabilities/csrf/
PArametry: ?password_new=LAB25CSRF01&password_conf=LAB25CSRF01&Change=Change#
Cookie: PHPSESSID, security=low
4. Sprawdź, czy występuje token anty-CSRF oraz czy zmiana stanu jest wykonywana przez GET czy POST.
Zmiana hasla odbywa sie metoda GET. Nie wystepuje token anty-CSRF na zabezpieczeniach LOW.
5. **Bez budowania osobnej strony** odtwórz żądanie w kontrolowany sposób za pomocą narzędzia do testowania HTTP (np. Repeater), modyfikując wyłącznie laboratoryjne hasło.
Za pomoca funkcji Edit and Resend w DevTools ponowiono wczesniej przechwycone zadanie GET, zmieniajac haslo z LAB25CSRF01 na LAB25CSRF02.
6. Zweryfikuj, czy operacja została wykonana, i przywróć hasło znane z początku ćwiczenia.
Serwer ponownie zaakceptowal zadanie i zmienil haslo.
Potwierdzono, ze operacje zmiany hasla mozna wywolac poprzez odpowiednio przygotowanie zadanie HTTP.
Przywrocono pierwotne haslo przed testami laboratoryjnymi.

**Dowód:** porównanie pierwotnego i ponowionego żądania, metoda HTTP, rola cookie sesyjnego.  

### Zadanie 6 — „Inna strona, ta sama sesja” — CSRF w DVWA 🟠

**Moduł:** DVWA → `CSRF` · **Poziom:** Low  
**Cel:** uruchomić zmianę hasła z **oddzielnej strony HTML**, bez korzystania z formularza DVWA.

1. Na bazie analizy z Zadania 5 przygotuj samodzielnie plik HTML, który wywołuje odpowiednie żądanie do DVWA.
Utworzono pl;ik csrf-test2.html, który automatycznie wysyła żadanie zmianyt hasła
w DVWA.
2. Udostępnij go z odrębnego lokalnego serwera HTTP na innym porcie niż DVWA.
Stronę udostępnuiono na porcie 8000 za pomocą lokalnego serwera Python.
DVWA na porcie 8080.
////bash
'python3 -m http.server 8000 --bind 127.0.0.1'
3. Otwórz przygotowaną stronę, pozostając zalogowanym w DVWA.
DVWA zalogowane, otwarta przygotowana strona otwarta w przeglądarce Firefox.
4. Zaobserwuj ruch sieciowy i sprawdź, czy żądanie trafiło do aplikacji.
DevTools - > Network potwierdzono żądanie GET /vulnerabilities/csrf/
z paramertami password_new, password_conf i Change.
Odpowiedź z serwera status 200 OK i komunikat na stronie "Password Changed"
5. Zweryfikuj rezultat operacji na **własnym koncie laboratoryjnym**.
Sprawdzone nowe hasło LAB25CSRF06 - logowanie się powiodło, nastąpiła
rzeczywista zmiana hasła do zalogowanego konta admin.
6. Sprawdź, czy i kiedy cookie sesyjne było dołączane. Uwzględnij `SameSite`, a także fakt, że **inny port oznacza inny origin, ale niekoniecznie inny site**.
W nagłówkach żądania potwierdzono cookie PHPSESSID oraz Referer wskazywał port 8000.
Strony działały na różnych portach, więc dlatego miały tóżne origins. Mimo tego były
same-site. Sam mechanizm SameSite nie zablokował tego żądania w przeprowadzonym
teście.
7. Jeżeli test się nie powiedzie, wskaż **konkretną przyczynę** na podstawie ruchu HTTP; nie zakładaj, że porażka dowodzi braku podatności.
Test powiódł się. Żądanie dotarło do DVWA, zostało zaakceptowane i nastapiła
zmiana hasła na wskazane w kodzie html przygotowanej strony "csrf-test2.html".
8. Przywróć pierwotne hasło.
Przywrócono pierwotne hasło do konta admin.

**Dowód:** opis własnego dokumentu HTML (kod może być załącznikiem raportu), dwa origins, przechwycone żądanie i wynik.  
EDIT: Dowod w osobnym pliku.

### Zadanie 7 — „Obejście czy skuteczna ochrona?” — CSRF w WebGoat 🟠

**Moduł:** WebGoat → dostępna lekcja `Cross-Site Request Forgery`  
**Cel:** ocenić działanie zabezpieczeń na podstawie **porównania dwóch żądań**, a nie tylko końcowego wyniku ćwiczenia.

1. Otwórz lekcję CSRF, wybierz ćwiczenie i zapisz jego nazwę/numer (zależne od wersji WebGoat).
OWASP WebGoat 2026.5
Moduł: Cross-Site Request Forgeries
Ćwiczenier: Lekcja 4 - Post a review on someone else's behalf
2. Wykonaj akcję normalnie w interfejsie, przechwyć request i rozpoznaj wszystkie parametry.
Dodana recenzja WebGoat "LAB25 - Test normal" z oceną 5 gwiazdek.
W DevTools przechwycono żądanie POST do /WebGoat/csrf/review i sprawdzono parametry.
3. Ustal, czy aplikacja wymaga tokenu, niestandardowego nagłówka lub dodatkowej wartości związanej z sesją.
Znaleziono parametr validateReq, cookie JSESSIONID, nagłówki Origin, Referr
i X-Requestred-With. Parametr validateReq miał mieć funkcję kontrolną ale nie
przeszkodził w umieszczeniu wpisu.
4. Przygotuj **zmodyfikowane żądanie testowe**: pomiń lub zmień pojedynczy element mający chronić operację, zgodnie z celem ćwiczenia.
Za pomocą Edit and Resend w DevTools przeglądarki Firefox - ponowione żądanie metodą
POST, usuni ęto parametr validateReq. Nie zmieniano pozostasłych danych i parametrów.
5. Porównaj rezultat żądania oryginalnego i zmodyfikowanego; sprawdź status HTTP oraz faktyczny stan aplikacji.
Obydwa żądania miały status 200 OK. Po usunięciu 'validateReq' WebGoat pokazał błąd
i LessonCompleted:false, mimo tego zapisał tą rezencję "LAB25 - Test inny1".
Potwierdzona nieskuteczność zabezpieczenia 'validateReq'
6. Jeśli lekcja wymaga strony HTML, opracuj ją samodzielnie i przetestuj tylko w lokalnym WebGoat.
Utworzono plik csrf-review.html i uruchomiuono go na lokalnym serwerze Python
na porcie 8000.
W zakłądce Network zaobserwowane Origin i Referer wskazywały na port 8000.
WebGoiat zwrócił 'lessonCompleted: true'.
7. Wyjaśnij, czy zaobserwowany mechanizm chroni przed CSRF oraz jakie ma ograniczenia.
Zabezpieczenie w tym ćwiczeniu nie zapewnia skutecznej ochrony przed CSRF.
Znalazły się dwa następujące problemy:
a) Po usunięciu 'validateReq' WebGoat zgłosił błąd, a mimo tego zapisał recenzję/wpis.
b) Spreparowana strona HTML z portu 8000 mogła wysłać żądanie, które zapisało recenzje
na koncie obecnie zalogowanego użytkownika.

**Dowód:** identyfikator lekcji, dwa porównane żądania, odpowiedzi i interpretacja znaczenia tokenu/nagłówków/cookies.  

---

## 4. SSRF — serwer wysyła żądanie w imieniu użytkownika — WebGoat

**Moduł:** WebGoat → `Server-Side Request Forgery (SSRF)`; nazwa kategorii i numery slajdów zależą od wersji. Korzystaj z kontenera WebGoat z zadania 0, bez dodatkowych usług.

> **Zakres ćwiczenia:** wszystkie żądania testowe wysyłaj do lokalnego WebGoat. 

### Zadanie 8 — „Kto naprawdę wysyła request?” — SSRF w WebGoat 🟠

**Ćwiczenia:** `Find and modify the request to display Jerry` oraz kolejne ćwiczenie pobierania informacji z adresu wskazanego przez WebGoat.  
**Cel:** rozpoznać kontrolowany parametr i odróżnić wybór obrazka od rzeczywistego pobrania zasobu przez backend.

1. Otwórz lekcję SSRF i zapisz nazwy oraz numery obu ćwiczeń w swojej wersji.
    (A10) Server-side Request Forgery
    Server-Side Request Forgery
    Ćwiczenie numer 2 "Find and modify the request to display Jerry"

    Ćwiczenie numer 3 "Change the request, so the server gets information from http://ifconfig.pro"
2. W pierwszym ćwiczeniu kliknij przycisk i przechwyć żądanie w Burp lub DevTools. Zidentyfikuj parametr `url`, metodę i endpoint.
Kliknięto w przycisk "Steal the Cheese" i przechycono żądanie w DevTools Firefox.
Zidentyfikowano method POST, endpoint /WebGoat/SSRF/task1, parametr url,
który nawiązuje do wyświetlanego obrazka kota.
Wartość parametru: images/tom.png
3. Zmień wartość parametru zgodnie z celem ćwiczenia, aby wyświetlić Jerry'ego. Porównaj odpowiedzi i żądania pobrania obrazków widoczne w Network.
Nowa zmieniona wartość parametru url z images/tom.png na images/jerry.png.
Po wysłaniu zmodyfikowanego żądania WebGoart zwrócił kod wskazujący na obrazek Jerry.
4. W drugim ćwiczeniu przechwyć żądanie początkowe. Zmodyfikuj parametr celu zgodnie z treścią lekcji i ponów żądanie do lokalnego WebGoat.
SSRFT Task 2 przechwycone żądanie metodą POST do /Webgoat/SSRF/task2.
Zakładka Inspector pozwoliła znaleźć parametr url, który miał na początku wartość
images/cat.png.
Pierwotna wartość została zmieniona na http://ifconfig.pro, zgodnie z poleceniem
na WebGoat.
5. Sprawdź odpowiedź backendu i wynik lekcji. Rozróżnij zwrócone dane serwisu docelowego, błąd połączenia i komunikat zastępczy aplikacji.
Po zmianie parametru url na http://ifconfig.pro WebGoat zwrócił status 200 OK
i 'lessonCompleted:true'
DevTools zw¶óciły informację 500, że strona docelowa jest niedostepna.
Nie potwierdzono udanego pobrania informacji z zewnętrznej strony, natomiast
WebGoat zwrócił nam informację o zaliczeniu zadania mimo tego.
6. Porównaj implementacje `SSRFTask1` i `SSRFTask2` dla używanej wersji. Wskaż, gdzie backend jedynie zwraca HTML z obrazkiem, a gdzie otwiera połączenie do URL. Korzystaj z kodu jako dowodu sposobu implementacji; nie przedstawiaj go jako dowodu udanego połączenia w swojej instancji.
SSRFTask1 zwraca HTML wskazujący obrazek, który wyświetla nam przeglądarka.

SSRFTask2 próbuje pobrać dane ze wskazanego adresu ze zmienionego zapytania.
7. Opisz drogę żądania: przeglądarka → lokalny WebGoat → cel wskazany przez lekcję. Jeśli masz dostęp do logów lub obserwacji ruchu wychodzącego kontenera, dołącz je; w przeciwnym razie zaznacz ograniczenie dowodu.
SSRFTask1 Przeglądka wysyła żądanie do WebGoat, a serwer zwraca HTML pokazujący obrazek.
Ostateczniie przeglądarka wyświetla nam grafikę.
SSRFTask2 przeglądarka przesyła adres do WebGoatr, a serwer próbujer pobrać dane
z http://ifconfig.pro.

Otrzymano w teście komunikat "You rocked the SSRF!
Although the http://ifconfig.pro site is down, you still managed to solve this exercise the right way!" - czyli nie potwierdzono skutecznego pobrania danych z linka.

**Dowód:** identyfikatory ćwiczeń, pierwotne i zmodyfikowane żądania, wyniki oraz wskazanie miejsca wykonywania połączenia w kodzie. Sam obrazek lub zielony status lekcji nie potwierdza udanego żądania serwer–serwer.  


---

## 5. Wyzwania dodatkowe — analiza i obrona

### Zadanie 9 — „Czy filtr naprawdę działa?” — DVWA XSS 🟠 (dodatkowe)

1. Wybierz **jeden** z wcześniej wykorzystanych modułów XSS DVWA.
2. Przetestuj go na poziomach `Low`, `Medium` i `High`; nie musisz uzyskać eksploatacji każdego poziomu.
3. Porównaj requesty, odpowiedzi i efekt w przeglądarce.
4. Wyjaśnij, dlaczego samo wyszukiwanie ciągu `<script>` nie jest wystarczającą ochroną.
5. Wskaż naprawę właściwą dla konkretnego kontekstu wyjściowego (HTML / atrybut / JavaScript / DOM).

**Dowód:** tabela porównawcza trzech poziomów z wnioskami, nie tylko trzy screenshoty.

### Zadanie 10 — „Raport inżyniera bezpieczeństwa” — analiza porównawcza 🔴 (dodatkowe)

1. Wybierz po jednym wykonanym przykładzie XSS, CSRF i SSRF.
2. Dla każdego opisz: kontrolowane wejście, granicę zaufania, warunki powodzenia, wpływ i skuteczną poprawkę.
3. Dla XSS uwzględnij `HttpOnly` i właściwe kodowanie wyjścia; dla CSRF — token i `SameSite`; dla SSRF — allowlist i ograniczenie ruchu wychodzącego.
4. Przygotuj **trzy krótkie findings** w formacie: *Title, Severity (uzasadnione), Evidence, Impact, Remediation, Verification*.
5. Wyjaśnij, w jaki sposób sprawdzisz po naprawie, czy regresja nie przywróciła podatności.

**Dowód:** trzy findings z dowodami z własnego laboratorium oraz planem ponownego testu.

---

## 6. Sprawozdanie — co oddać

Dla **każdego wymaganego zadania** zamieść:

1. **Zadanie i poziom:** aplikacja, moduł / numer lekcji, poziom trudności.
2. **Cel:** co miał pokazać test.
3. **Własne kroki:** jak wykonałeś test, bez przepisywania całego README.
4. **Dane testowe:** dokładny użyty payload, URL lub parametry (pomimo braku gotowca w instrukcji).
5. **Dowody:** zrzut ekranu, request/response, log albo porównanie przed/po — według wymagań konkretnego zadania.
6. **Analiza:** dlaczego działało, a jeśli nie działało — na czym się zatrzymało.
7. **Remediation:** konkretna zmiana zapobiegająca problemowi.



Na końcu odpowiedz: **które ćwiczenie było najtrudniejsze i dlaczego; co odróżnia demonstrację podatności od pełnego potwierdzenia wpływu; jakie ograniczenia miało Twoje laboratorium?**

Które najtrudniejsze i dlaczego?


Co odróżnia demonstracje podatności od pełnego potwierdzenia wpływu?
Demonstracja (ćwiczenia) pokazują, że podatność wystepuje.
Potwierdzenie wymaga pokazania rzeczywistego skutku (zmianyt hasła, zapisania danych,
pobrania danych)

Ograniczenia:
Wyłącznie lokalne środowidka DVWA i WebGoat. Nie zawsze dało się potwierdzić ruch sieciowy.
Część wyników opierała się na komunikatach na stronie i analizie DevTools.

## 7. Materiały pomocnicze

- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [OWASP XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [OWASP CSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
- [OWASP SSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
- [DVWA](https://github.com/digininja/DVWA) · [OWASP WebGoat](https://owasp.org/www-project-webgoat/)
- [Kod ćwiczeń SSRF WebGoat: Task 1](https://github.com/WebGoat/WebGoat/blob/main/src/main/java/org/owasp/webgoat/lessons/ssrf/SSRFTask1.java) · [Task 2](https://github.com/WebGoat/WebGoat/blob/main/src/main/java/org/owasp/webgoat/lessons/ssrf/SSRFTask2.java)

> **Wynik labu:** liczy się nie tylko to, czy test zakończył się sukcesem, lecz także **jak to potwierdziłeś**, **dlaczego do tego doszło** i **jak zapobiec ponownemu wystąpieniu**.
