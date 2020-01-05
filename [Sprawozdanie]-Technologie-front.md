# Technologie front-endowe

## Czym jest front-end?
Front-end to określenie warstwy wizualnej, które stosowane jest w odniesieniu do modelu, w którym warstwa logiki aplikacji odseparowana jest od warstwy wizualnej. Pojęcie front-end może określać warstwę abstrakcji, lecz można to doprecyzować jako określenie aplikacji, dzięki której użytkownik może komunikować się z warstwą udostępniającą dane i obsługującą logikę biznesową, zwaną back-endem. Termin ten stosowany jest zazwyczaj w dziedzinie projektowania aplikacji webowych, które opierają się na technologiach uruchamianych w przeglądarce użytkownika. Nowoczesne aplikacje front-endowe to aplikacje zbudowane na podstawie języka znaczników HTML, kaskadowych arkuszy stylów CSS oraz interpretowanego języka skryptowego JavaScript z wykorzystaniem zaawansowanych bibliotek. Z pojęciem front-end można również powiązać zagadnienia takie jak projektowanie interfejsu użytkownika (UI Design) oraz user experience (UX Design).

## MPA vs SPA
MPA (Multi-Page Application) to standardowe podejście do tworzenia witryn internetowych, w którym serwer przesyła użytkownikowi zbudowane drzewo DOM wraz ze wszystkimi zasobami potrzebnymi do jego wyrenderowania. Każda akcja użytkownika (zatwierdzenie formularza, przejście na inną podstronę) wiąże się z koniecznością przeładowania strony i ponownego przesłania dokumentu HTML. Zazwyczaj serwer udostępniający dokument HTML pełni również rolę źródła logiki biznesowej aplikacji. Można więc stwierdzić, że w tym przypadku warstwa logiki nie jest odseparowana konstrukcyjnie od warstwy prezentacji. 

SPA (Single-Page Application) to stosunkowo nowe podejście w tworzeniu aplikacji internetowych. W tym przypadku dokument HTML udostępniany użytkownikowi jest tylko raz i zawiera kod JavaScript, który obsługuje zmiany w drzewie DOM dokumentu. Każda interakcja z użytkownikiem i potrzeba zmiany zawartości generuje operację zmiany jedynie fragmentu drzewa DOM, przez co strona nie musi zostać załadowana ponownie. Architektura SPA wymaga wykorzystania serwera udostępniającego dane, ponieważ w tym podejściu serwer udostępniający warstwę wizualną nie przechowuje żadnych danych odnośnie logiki biznesowej.

Wykorzystanie architektury SPA niesie za sobą szereg korzyści, takich jak chociażby lepszy odbiór aplikacji przez użytkownika, szybsza interakcja, odciążenie serwera (aktualizowane są jedynie fragmenty danych, nie ma potrzeby renderowania całej strony od nowa). Wadą tego rozwiązania jest konieczność pobrania stosunkowo dużych plików zawierających kod JavaScript (dotyczy to pierwszego załadowania strony). Z drugiej strony współczesne przeglądarki coraz lepiej obsługują tego typu strony, wykorzystując cache. Architektura SPA stosowana jest najczęściej w przypadku aplikacji użytkowych (np. B2B), natomiast MPA na stronach, gdzie istotnym czynnikiem jest optymalizacja pod kątem wyszukiwarek internetowych (SEO).

## Dlaczego nie klient desktopowy/mobilny?
    // dostępność, PWA, wydajność
Podczas realizowania zadania, można się zastanowić dlaczego nie zdecydowano się zbudować aplikacji desktopowej, czy też aplikacji mobilnej na system Android, iOS. Istnieją bowiem narzędzia, które usprawniłyby wydanie aplikacji na obydwa systemy (np. React Native, Xamarin). Problemem nadal pozostaje potrzeba stworzenia dodatkowo aplikacji dekstopowej. W związku z tym, przy realizacji projektu zdecydowano się na stworzenie aplikacji internetowej, która dostępna będzie niezależnie od platformy. Aplikacja wyświetlana w przeglądarce, dostosowana do urządzeń mobilnych poprzez wykorzystanie gotowych frameworków CSS, które pozwalają na prostą implementację widoków mobilnych. Kolejnym atutem aplikacji webowej jest dostępność oraz brak konieczności instalacji oprogramowania. Problemem może być tutaj jednak nieco gorsze odczucia i płynność przy korzystaniu z aplikacji, w porównaniu do wersji dekstopowej.

Aby aplikacja była szeroko dostępna należy ją udostępnić na przeglądarkach internetowych, które w dzisiejszych czasach posiada prawie każdy. Aplikacja umieszczona w serwisie WWW jest zupełnie niezależna sprzętowo, oznacza to, że istnieje możliwośc uruchomienia jej również na urządzeniach mobilnych. Ponadto dzisiejsze aplikacje internetowe do złudzenia przypominają programy lokalne.

## Dostępne technologie
Najpopularniejsze dostępne technologie frontendowe to React, Angular i Vue. Pomimo, że ilość pozostałych frameworków jest znacznie większa to jednak tylko te trzy biorą górę nad innymi i z nich warto wybrać tego, z którym będziemy pracować. 

## Różnice pomiędzy technologiami
Głównym elementem wyróżniającym Reacta od innych jest to, że jest jedynie biblioteką a nie pełnoprawnym frameworkiem.

## Która technolgia została wybrana i dlaczego?
    // popularność, wsparcie, społeczność, poziom trudności, próg wejścia, aktualność

Biorąc pod uwagę czynniki opisane poniżej została wybrana technologia React. 
Biblioteka React została stworzona w 2014 roku więc nie jest technologią najmłodszą lecz napewno jedną z najpopularniejszych wykorzystywanych w dzisiejszych czasach. Liczba projektów opartych na React-cie sięga blisko 120 tysięcy, co wskazuje na bogatą społeczność. Ponadto jet znacznie łatwiejszy do wykorzystania niż np Angular czy Vue gdyż jest jedynie biblioteką. Sprawia to, że próg wejścia jest znacznie niższy. Jako jeden z najczęściej wykorzystywanych frameworków jest często aktualizowany. 
    
## Jak została zbudowana aplikacja