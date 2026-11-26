LAB 25 — XSS, CSRF I SSRF
SPRAWOZDANIE ZADANIA 0–8

============================================================
ZADANIE 0 — PRZYGOTOWANIE ŚRODOWISKA
============================================================

1. ZADANIE 
   Aplikacje: DVWA, Juice Shop i OWASP WebGoat.
   Środowisko: Kali Linux z Docker Compose.
   Poziom trudności: podstawowy.

2. CEL
   Uruchomić laboratorium, potwierdzić dostępność aplikacji i rozpoznać
   przykładowe żądanie HTTP.

3. WŁASNE KROKI
   W katalogu ~/lab23kali sprawdzono uruchomione kontenery komendą:

   sudo docker compose ps -a

   Następnie otwarto DVWA w przeglądarce Firefox i użyto DevTools →
   Network. Sprawdzono też dostępność WebGoat za pomocą curl i logów
   kontenera, ponieważ Docker pokazywał jego stan jako „unhealthy”.

4. DANE TESTOWE / ADRESY
   DVWA:      http://127.0.0.1:8080/
   Juice Shop:http://127.0.0.1:3000/
   WebGoat:   http://127.0.0.1:8081/WebGoat/

   Przykładowe żądanie DVWA:
   GET /vulnerabilities/xss_r/?name=TEST%21%40%23%24

   Diagnostyka WebGoat:
   curl -I http://127.0.0.1:8081/WebGoat/
   sudo docker compose logs --tail=80 webgoat

5. DOWODY
   Docker wskazywał działające kontenery DVWA i Juice Shop. WebGoat
   miał stan „Up (unhealthy)”, lecz jego log zawierał informację
   o uruchomieniu Tomcata. Polecenie curl otrzymało HTTP 302 oraz
   przekierowanie do /WebGoat/login. W DVWA zarejestrowano żądanie
   GET i status 200 OK. Późniejsze testy w WebGoat potwierdziły, że
   aplikacja faktycznie działała.

6. ANALIZA
   Status „unhealthy” nie musi oznaczać niedostępności serwera.
   Przykładowy request w Network pozwolił ustalić metodę, ścieżkę
   i wynik komunikacji z aplikacją.

7. REMEDIATION / DOBRE PRAKTYKI
   Należy poprawnie konfigurować, sprawdzać logi i rzeczywiste
   odpowiedzi HTTP. Aplikacje szkoleniowe powinny być dostępne tylko
   w odizolowanym środowisku lokalnym, bez wystawiania na Internet.

ŹRÓDŁA WIEDZY
   https://github.com/digininja/DVWA
   https://github.com/WebGoat/WebGoat
   https://docs.docker.com/reference/cli/docker/compose/ps/

============================================================
ZADANIE 1 — „ODBICIE DANYCH” — REFLECTED XSS W DVWA
============================================================

1. ZADANIE I POZIOM
   Aplikacja: DVWA → XSS (Reflected).
   Poziom zabezpieczeń: Low. Trudność: podstawowa.

2. CEL
   Znaleźć parametr przyjmujący dane użytkownika i wykazać wykonanie
   nieszkodliwego JavaScript w przeglądarce.

3. WŁASNE KROKI
   Do formularza wpisano zwykły tekst TEST!@#$. W Firefox DevTools →
   Network wybrano żądanie GET oraz sprawdzono odpowiedź HTML.
   Następnie wpisano własny skrypt z alert(), wysłano formularz
   i otwarto stronę ponownie bez parametru name.

4. DANE TESTOWE
   Zwykła wartość: TEST!@#$
   Parametr: name
   Metoda: GET
   Ścieżka: /vulnerabilities/xss_r/
   Payload:
   <script>alert('Test XSS - DVWA')</script>

5. DOWODY
   Adres URL zawierał parametr name z tekstem testowym.
   Na stronie pojawiło się „Hello TEST!@#$”.
   Po wysłaniu payloadu Firefox wyświetlił alert „Test XSS - DVWA”.
   W Response → Raw odnaleziono wstrzyknięty skrypt we fragmencie HTML.
   Po otwarciu strony bez parametru name alert już się nie pojawił.

6. ANALIZA
   Dane z parametru GET zostały bez odpowiedniego kodowania
   umieszczone w odpowiedzi HTML. Przeglądarka wykonała JavaScript.
   Jest to Reflected XSS: skrypt jest odbijany w konkretnej odpowiedzi,
   a nie przechowywany trwale przez aplikację. Ponowne otwarcie URL
   z payloadem może uruchomić go kolejny raz, lecz bez parametru
   efekt znika.

7. REMEDIATION / ZABEZPIECZENIE
   Kodować dane użytkownika przed umieszczeniem w HTML.
   Nie wstawiać surowego wejścia jako HTML;
   stosować walidację danych i dodatkowe mechanizmy obronne.

ŹRÓDŁA WIEDZY
   https://github.com/digininja/DVWA/tree/master/vulnerabilities/xss_r
   https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html

============================================================
ZADANIE 2 — „WPIS, KTÓRY WRACA” — STORED XSS W DVWA
============================================================

1. ZADANIE I POZIOM
   Aplikacja: DVWA → XSS (Stored).
   Poziom zabezpieczeń: Low. Trudność: podstawowa/średnia.

2. CEL
   Sprawdzić, czy skrypt zapisany jako komentarz wykona się ponownie
   oraz czy limit długości formularza jest kontrolowany przez serwer.

3. WŁASNE KROKI
   Dodano zwykły komentarz do księgi gości. Następnie wpisano
   kod JavaScript w polu Message. Po wysłaniu formularza odświeżono
   stronę, zamknięto kartę i ponownie otwarto moduł XSS (Stored).
   W Inspector i Console sprawdzono atrybut maxlength pola Message.
   Zmieniono jego wartość z 50 na 150 i wysłano dłuższą wiadomość.
   Po wyczyszczeniu księgi gości alert przestał się pojawiać.

4. DANE TESTOWE
   Name: Tester
   Message: To jest komentarz testowy dla lab25.
   Payload:
   <script>alert('lab25-stored-xss')</script>

   Sprawdzenie limitu w Console:
   document.querySelector('[name="mtxMessage"]').getAttribute('maxlength')
   Wynik: "50"
   Pierwotne limity: Name 10 znaków; Message 50 znaków.
   Zmiana w Inspector: maxlength="50" → maxlength="150".
   Wiadomość kontrolna: dłuższy ciąg cyfr „1234567890” powtarzanych
   wielokrotnie, przekraczający pierwotny limit 50 znaków.

5. DOWODY
   Zwykły komentarz pojawił się w księdze gości. Po przesłaniu
   skryptu wyświetliło się okno „lab25-stored-xss”.
   Alert pojawiał się ponownie po F5, po ponownym wejściu do modułu
   oraz po zamknięciu i ponownym otwarciu karty DVWA.
   W Network widoczny był POST z dłuższym tekstem, który został
   przyjęty i wyświetlony w księdze gości. Po usunięciu wpisów
   zapisany skrypt przestał się wykonywać.

6. ANALIZA
   Stored XSS polega na zapisaniu niebezpiecznego wpisu przez
   aplikację i ponownym dołączaniu go do HTML bez zabezpieczenia.
   Dlatego skrypt uruchamiał się przy kolejnych odwiedzinach strony.
   Zmiana maxlength w przeglądarce pokazała, że serwer nie wymuszał
   pierwotnego limitu 50 znaków w badanym przypadku.

7. REMEDIATION / ZABEZPIECZENIE
   Kodować zapisane dane przy wyświetlaniu ich w HTML.
   Długość i format danych sprawdzać także po stronie serwera.
   Nie traktować tekstu komentarza jako kodu wykonywalnego.

ŹRÓDŁA WIEDZY
   https://github.com/digininja/DVWA/tree/master/vulnerabilities/xss_s
   https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html

============================================================
ZADANIE 3 — „KTO ZMIENIŁ STRONĘ?” — DOM-BASED XSS W DVWA
============================================================

1. ZADANIE I POZIOM
   Aplikacja: DVWA → XSS (DOM).
   Poziom zabezpieczeń: Low. Trudność: średnia.

2. CEL
   Ustalić, jak dane z adresu URL zmieniają dokument HTML
   już w przeglądarce i wskazać source oraz sink.

3. WŁASNE KROKI
   Wybrano język French. Następnie wpisano w URL parametr
   default=lab25test i odszukano nową opcję listy w Inspector.
   W Network → Response → Raw znaleziono JavaScript czytający URL.
   Przetestowano payload wyświetlający alert.

4. DANE TESTOWE
   Parametr: default
   Metoda: GET
   Ścieżka: /vulnerabilities/xss_d/
   Wartości kontrolne: French, lab25test
   Payload, który zadziałał:
   English</option></select><script>alert('lab25-dom-xss')</script>

5. DOWODY
   URL zawierał default=lab25test, a w Inspector pojawiła się
   dodatkowa opcja „lab25test” w rozwijanej liście języków.
   Po wysłaniu payloadu Firefox wyświetlił alert „lab25-dom-xss”.
   W Inspector znaleziono element <script> z funkcją alert().
   W surowej odpowiedzi HTML nie było bezpośrednio całego payloadu,
   lecz znajdował się kod pobierający parametr URL i zmieniający DOM.

6. ANALIZA
   Source: document.location.href (dane adresu z parametru default).
   Sink: document.write() (wstawianie danych jako HTML).
   Skrypt uruchomiony w przeglądarce pobiera wartość z adresu
   i tworzy na jej podstawie elementy dokumentu. Niezaufana wartość
   może zostać zinterpretowana jako kod. To DOM-based XSS,
   a nie zwykłe odbicie (reflected) payloadu przez serwer.

7. REMEDIATION / ZABEZPIECZENIE
   Nie używać document.write() do wstawiania danych z adresu URL.
   Tworzyć elementy przez bezpieczne API DOM i używać textContent.
   Akceptować jedynie dozwolone nazwy języków (np. dozwolona lista).

ŹRÓDŁA WIEDZY
   https://github.com/digininja/DVWA/tree/master/vulnerabilities/xss_d
   https://owasp.org/www-community/attacks/DOM_Based_XSS
   https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html

============================================================
ZADANIE 4 — „NIE KAŻDY PAYLOAD PASUJE WSZĘDZIE” — XSS W WEBGOAT
============================================================

1. ZADANIE I POZIOM
   Aplikacja: OWASP WebGoat 2026.5.
   Moduł: (A3) Injection → Cross Site Scripting.
   Ćwiczenie: nr 7, „Try It! Reflected XSS”.
   Trudność: średnia/trudna.

2. CEL
   Rozpoznać miejsce wstawiania danych i sprawdzić, czy skrypt
   skuteczny w DVWA musi działać tak samo w WebGoat.

3. WŁASNE KROKI
   W formularzu zakupowym wprowadzono zwykły tekst LAB25TEST
   i kod testowy 111. Po kliknięciu Purchase odszukano tekst
   w wyniku strony i Inspector. Potem wysłano payload z alert().
   Sprawdzono żądanie GET, odpowiedź JSON oraz końcowy DOM.

4. DANE TESTOWE
   Pole numeru karty (testowe): LAB25TEST
   Pole trzycyfrowego kodu (testowe): 111
   Parametry: field1, field2
   Endpoint: /WebGoat/CrossSiteScripting/attack5a
   Metoda: GET
   Payload:
   <script>alert('LAB25-WEBGOAT')</script>

5. DOWODY
   Dla LAB25TEST strona wyświetliła:
   „We have charged credit card:LAB25TEST”.
   W Inspector znaleziono przekazany tekst. Po wysłaniu skryptu
   WebGoat pokazał „Congratulations”, a odpowiedź JSON zawierała
   „lessonCompleted”: true. Skrypt widniał w końcowym DOM.

6. ANALIZA
   Ćwiczenie dotyczy Reflected XSS: dane podane w field1 wracają
   w odpowiedzi JSON i są wstawiane na stronę. Nie wykazano trwałego
   zapisywania danych. Zaliczenie WebGoat oraz obecność <script> w DOM
   potwierdzają przyjęcie payloadu, ale nie dowodzą jego wykonania.
   W DVWA skrypt znalazł się bezpośrednio w HTML otrzymanym
   z serwera. W WebGoat odpowiedź miała format JSON, a strona
   później wykorzystywała jej zawartość. Dlatego identyczny payload
   nie musi zachowywać się tak samo.

7. REMEDIATION / ZABEZPIECZENIE
   Wstawiać tekst użytkownika jako zwykły tekst, np. przez
   textContent, a nie interpretować go jako HTML. Kodować wyjście
   odpowiednio do kontekstu i nie ufać polom formularza.

ŹRÓDŁA WIEDZY
   https://owasp.org/www-project-webgoat/
   https://github.com/WebGoat/WebGoat/blob/main/src/main/java/org/owasp/webgoat/lessons/xss/CrossSiteScriptingLesson5a.java
   https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html
   https://developer.mozilla.org/en-US/docs/Web/API/Element/innerHTML

============================================================
ZADANIE 5 — „ROZBIERZ ŻĄDANIE NA CZĘŚCI” — CSRF W DVWA
============================================================

1. ZADANIE I POZIOM
   Aplikacja: DVWA → CSRF; poziom zabezpieczeń: Low.
   Trudność: średnia.

2. CEL
   Zrozumieć żądanie zmiany hasła oraz sprawdzić, czy aplikacja
   wymaga tokenu anty-CSRF.

3. WŁASNE KROKI
   Zmieniono hasło normalnie z formularza DVWA. W DevTools →
   Network przechwycono żądanie, sprawdzono parametry i nagłówki.
   Następnie w Firefox Edit and Resend ponowiono je ze zmienionym
   hasłem. Sprawdzono możliwość logowania i przywrócono hasło
   obowiązujące przed zadaniem.

4. DANE TESTOWE
   Metoda: GET
   Ścieżka: /vulnerabilities/csrf/
   Parametry: password_new, password_conf, Change
   Pierwsza zmiana:
   password_new=LAB25CSRF01&password_conf=LAB25CSRF01&Change=Change
   Żądanie ponowione:
   password_new=LAB25CSRF02&password_conf=LAB25CSRF02&Change=Change
   Cookie w żądaniu: PHPSESSID=[ZAMASKOWANIE]; security=low

5. DOWODY
   W Headers widoczny był GET i wszystkie trzy parametry.
   Zakładka Request podawała „No payload for this request”,
   ponieważ wartości przekazano w URL, nie w treści żądania.
   Po ponowieniu żądania Response → Raw pokazało „Password Changed.”,
   a HTTP miał status 200 OK. Logowanie hasłem z końcówką 02
   udało się. Następnie przywrócono pierwotne hasło.

6. ANALIZA
   Zmiana hasła odbywała się metodą GET bez tokenu anty-CSRF.
   Cookie PHPSESSID wskazywało zalogowaną sesję. Serwer przyjął
   żądanie powtórzone w tej samej sesji.

7. REMEDIATION / ZABEZPIECZENIE
   Wymagać metody POST dla zmian stanu i weryfikowanego tokenu
   anty-CSRF. Ustawiać poprawnie SameSite, sprawdzać pochodzenie
   żądania oraz rozważyć ponowne uwierzytelnienie przy zmianie hasła.
   Wymagać podania obowwiązującego hasła.

ŹRÓDŁA WIEDZY
   https://github.com/digininja/DVWA/blob/master/vulnerabilities/csrf/source/low.php
   https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html

============================================================
ZADANIE 6 — „INNA STRONA, TA SAMA SESJA” — CSRF W DVWA
============================================================

1. ZADANIE I POZIOM
   Aplikacja: DVWA → CSRF; poziom zabezpieczeń: Low.
   Trudność: trudna.

2. CEL
   Sprawdzić, czy inna lokalna strona HTML może uruchomić
   zmianę hasła bez użycia formularza DVWA.

3. WŁASNE KROKI
   Na podstawie zadania 5 przygotowano plik csrf-test2.html,
   zawierający formularz GET oraz automatyczne wysłanie danych
   do DVWA. Udostępniono go na lokalnym serwerze HTTP:

   python3 -m http.server 8000 --bind 127.0.0.1

   Pozostając zalogowanym w DVWA, otwarto stronę testową w tej
   samej przeglądarce. W Network sprawdzono żądanie, odpowiedź
   i cookie. Po teście sprawdzono działanie nowego hasła
   i przywrócono pierwotne hasło.

4. DANE TESTOWE
   Plik: csrf-test2.html
   Strona inicjująca: http://127.0.0.1:8000/csrf-test2.html
   Aplikacja docelowa: http://127.0.0.1:8080/vulnerabilities/csrf/
   Metoda: GET
   Parametry:
   password_new=LAB25CSRF06&password_conf=LAB25CSRF06&Change=Change
   Cookie: PHPSESSID=[ZAMASKOWANIE]; security=low
   Referer: http://127.0.0.1:8000/

5. DOWODY
   Network pokazał, że żądanie do DVWA zostało zainicjowane
   przez osobny plik HTML na porcie 8000. Serwer DVWA odpowiedział
   200 OK i „Password Changed.”. Przeglądarka dołączyła
   cookie PHPSESSID. Nowe hasło LAB25CSRF06 pozwoliło się zalogować.
   Jest to potwierdzenie rzeczywistej zmiany hasła konta testowego.

6. ANALIZA
   Strona na porcie 8000 i DVWA na porcie 8080 mają różne origins,
   przez port który jest jego częścią. Są jednak same-site,
   gdyż korzystają z tego samego hosta i schematu HTTP.
   Dlatego SameSite nie zablokowało tego żądania. Aplikacja nie
   wymagała tokenu anty-CSRF i wykonała zmianę hasła korzystając
   z aktywnej sesji użytkownika. Nie badano zachowania z osobnej
   faktycznej domeny jako cross-site.

7. REMEDIATION / ZABEZPIECZENIE
   Sprawdzać token anty-CSRF przed wykonaniem zmiany hasła.
   Używać POST, kontrolować Origin/Referer i stosować poprawne
   SameSite. Dla zmiany hasła wymagać ponownego potwierdzenia
   tożsamości użytkownika. Wymagać podania obowwiązującego hasła przy podaniu nowego
   i potwierdzenia nowego.

ŹRÓDŁA WIEDZY
   https://github.com/digininja/DVWA/blob/master/vulnerabilities/csrf/source/low.php
   https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html
   https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Same-origin_policy

============================================================
ZADANIE 7 — „OBEJŚCIE CZY SKUTECZNA OCHRONA?” — CSRF W WEBGOAT
============================================================

1. ZADANIE I POZIOM
   Aplikacja: OWASP WebGoat 2026.5.
   Moduł: Cross-Site Request Forgeries.
   Lekcja 4: „Post a review on someone else's behalf”.
   Trudność: trudna.

2. CEL
   Porównać dwa żądania HTTP i sprawdzić, czy parametr kontrolny
   rzeczywiście chroni operację zapisywania recenzji.

3. WŁASNE KROKI
   Dodano normalną recenzję, przechwycono żądanie POST i sprawdzono
   parametry. Następnie przez Edit and Resend usunięto validateReq,
   a treść recenzji zmieniono na „LAB25 - Test inny1”, aby odróżnić
   drugi zapis. Porównano odpowiedzi oraz listę recenzji.
   Dodatkowo przygotowano csrf-review.html i udostępniono tę stronę
   na porcie 8000. Z niej wysłano POST do WebGoat na porcie 8081.

4. DANE TESTOWE
   Metoda: POST
   Endpoint: /WebGoat/csrf/review
   Parametry: reviewText, stars, validateReq
   Wartość testowa stars: 5
   Przykładowe wpisy:
   - LAB25 - Test normal
   - LAB25 - Test inny1
   - LAB25 - CSRF7 strona 8000
   Parametr kontrolny: validateReq (wartość stała w kodzie)
   Zmiana żądania: usunięcie validateReq i oznaczenie próby osobnym
   tekstem recenzji. Metoda, endpoint, stars=5 i sesja pozostały
   takie same.
   Strona inicjująca: http://127.0.0.1:8000/csrf-review.html
   Cel: http://127.0.0.1:8081/WebGoat/csrf/review
   Cookie: JSESSIONID=[ZAMASKOWANIE]

5. DOWODY
   Oryginalny formularz zapisał recenzję; w Network odnotowano
   POST i status 200 OK. Widoczne były m.in. nagłówki Cookie,
   Origin, Referer i X-Requested-With. Komunikat o żądaniu z tego
   samego hosta nie przeszkodził w zapisaniu recenzji.
   Po usunięciu validateReq WebGoat zwrócił komunikat o brakującym
   elemencie i „lessonCompleted”: false, jednak recenzja
   „LAB25 - Test inny1” została zapisana i pokazana na stronie.
   Po teście z osobnej strony HTML nagłówki Origin i Referer
   wskazywały port 8000, dołączono JSESSIONID, a WebGoat zwrócił
   „lessonCompleted”: true. Na koncie testowym kalilab25 zapisała się
   recenzja „LAB25 - CSRF7 strona 8000”.

6. ANALIZA
   Nie sprawdzanie jest validateReq i Referer. Komunikat błędu
   i „lessonCompleted”: false nie oznaczały, że zapis zablokowano.
   Wartość validateReq jest stała, zamiast być losowym tokenem
   powiązanym z sesją. To nieskuteczna ochrona przed CSRF.
   Porty 8000 i 8081 tworzą różne origins, lecz nadal ten sam site.
   Test pokazuje nieautoryzowane wywołanie operacji z osobnej strony,
   ale nie bada zachowania cookie z zupełnie innej witryny.

7. REMEDIATION / ZABEZPIECZENIE
   Używać nieprzewidywalnego tokenu anty-CSRF związanego z sesją.
   ZWERYFIKOWAĆ token i pochodzenie żądania PRZED zapisaniem recenzji.
   Brak tokenu lub jego błędna wartość powinny oznaczać odrzucenie
   operacji bez zmiany danych. Stosować także SameSite i kontrolę
   Origin/Referer jako ochronę dodatkową.

ŹRÓDŁA WIEDZY
   https://github.com/WebGoat/WebGoat/blob/main/src/main/java/org/owasp/webgoat/lessons/csrf/ForgedReviews.java
   https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html

============================================================
ZADANIE 8 — „KTO NAPRAWDĘ WYSYŁA REQUEST?” — SSRF W WEBGOAT
============================================================

1. ZADANIE I POZIOM
   Aplikacja: OWASP WebGoat 2026.5.
   Moduł: (A10) Server-side Request Forgery.
   Ćwiczenie 2: „Find and modify the request to display Jerry”
                (SSRFTask1).
   Ćwiczenie 3: „Change the request, so the server gets information
                from http://ifconfig.pro” (SSRFTask2).
   Trudność: trudna.

2. CEL
   Odróżnić zwykłe wskazanie obrazka w HTML od próby pobierania
   danych z podanego adresu przez serwer WebGoat.

3. WŁASNE KROKI
   W ćwiczeniu 2 kliknięto „Steal the Cheese”, przechwycono POST
   i zmieniono parametr url. WebGoat zwrócił kod HTML Jerry'ego,
   a obrazek pojawił się w interfejsie.
   W ćwiczeniu 3 kliknięto „try this”, znaleziono ukryty parametr
   url w Inspector, zmieniono jego wartość i sprawdzono żądanie
   oraz JSON w Network. Następnie porównano kod SSRFTask1 i SSRFTask2.

4. DANE TESTOWE
   Ćwiczenie 2 — SSRFTask1:
   POST /WebGoat/SSRF/task1
   Wartość pierwotna: url=images/tom.png
   Wartość zmieniona: url=images/jerry.png

   Ćwiczenie 3 — SSRFTask2:
   POST /WebGoat/SSRF/task2
   Wartość pierwotna: url=images/cat.png
   Wartość zmieniona: url=http://ifconfig.pro
   (Cel ten został wskazany w treści lekcji na WebGoat)

5. DOWODY
   SSRFTask1: odpowiedź JSON zawierała „lessonCompleted”: true,
   „You rocked the SSRF!” oraz HTML z obrazkiem Jerry'ego.
   Przeglądarka wyświetliła Jerry'ego.

   SSRFTask2: końcowy POST zakończył się statusem 200 OK,
   „lessonCompleted”: true i „You rocked the SSRF!”.
   W output znalazł się komunikat, że ifconfig.pro jest niedostępny,
   lecz lekcja została zaliczona. Nie otrzymano rzeczywistych
   danych docelowego serwisu. W Network widniało także wcześniejsze
   żądanie ze statusem 500, którego przyczyny nie zbadano.

6. ANALIZA
   SSRFTask1 zwraca jedynie HTML zawierający odpowiedni <img>.
   Pokazuje mechanizm wyboru obrazka. W badanym przypadku aplikacja wyświetliła komunikat
   zastępczy po błędzie odczytu. Zaliczenie lekcji nie potwierdza
   udanego połączenia ani uzyskania danych z ifconfig.pro

   Droga żądania:
   SSRFTask1: przeglądarka → WebGoat → HTML z adresem obrazka
              → przeglądarka wyświetla grafikę.
   SSRFTask2: przeglądarka → WebGoat → próba połączenia z ifconfig.pro
              → dane albo błąd/komunikat zastępczy.

7. REMEDIATION / ZABEZPIECZENIE
   Pozwalać serwerowi pobierać zasoby tylko z dozwolonych źródeł
   (odwołania do listy zaufanych adresów). Sprawdzać schemat URL, domenę
   i docelowy adres IP, blokować nieuprawnione zasoby. Monitorować błędy
   i wykonywane połączenia.

ŹRÓDŁA WIEDZY
   https://github.com/WebGoat/WebGoat/blob/main/src/main/java/org/owasp/webgoat/lessons/ssrf/SSRFTask1.java
   https://github.com/WebGoat/WebGoat/blob/main/src/main/java/org/owasp/webgoat/lessons/ssrf/SSRFTask2.java
   https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html

KONIEC SPRAWOZDANIA
