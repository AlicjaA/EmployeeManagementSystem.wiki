# Technologie front-endowe

## Czym jest front-end?
Front-end to określenie warstwy wizualnej, które stosowane jest w odniesieniu do modelu, w którym warstwa logiki aplikacji odseparowana jest od warstwy wizualnej. Pojęcie front-end może określać warstwę abstrakcji, lecz można to doprecyzować jako określenie aplikacji, dzięki której użytkownik może komunikować się z warstwą udostępniającą dane i obsługującą logikę biznesową, zwaną back-endem. Termin ten stosowany jest zazwyczaj w dziedzinie projektowania aplikacji webowych, które opierają się na technologiach uruchamianych w przeglądarce użytkownika. Nowoczesne aplikacje front-endowe to aplikacje zbudowane na podstawie języka znaczników HTML, kaskadowych arkuszy stylów CSS oraz interpretowanego języka skryptowego JavaScript z wykorzystaniem zaawansowanych bibliotek. Z pojęciem front-end można również powiązać zagadnienia takie jak projektowanie interfejsu użytkownika (UI Design) oraz user experience (UX Design).

## MPA vs SPA
MPA (Multi-Page Application) to standardowe podejście do tworzenia witryn internetowych, w którym serwer przesyła użytkownikowi zbudowane drzewo DOM wraz ze wszystkimi zasobami potrzebnymi do jego wyrenderowania. Każda akcja użytkownika (zatwierdzenie formularza, przejście na inną podstronę) wiąże się z koniecznością przeładowania strony i ponownego przesłania dokumentu HTML. Zazwyczaj serwer udostępniający dokument HTML pełni również rolę źródła logiki biznesowej aplikacji. Można więc stwierdzić, że w tym przypadku warstwa logiki nie jest odseparowana konstrukcyjnie od warstwy prezentacji. 

SPA (Single-Page Application) to stosunkowo nowe podejście w tworzeniu aplikacji internetowych. W tym przypadku dokument HTML udostępniany użytkownikowi jest tylko raz i zawiera kod JavaScript, który obsługuje zmiany w drzewie DOM dokumentu. Każda interakcja z użytkownikiem i potrzeba zmiany zawartości generuje operację zmiany jedynie fragmentu drzewa DOM, przez co strona nie musi zostać załadowana ponownie. Architektura SPA wymaga wykorzystania serwera udostępniającego dane, ponieważ w tym podejściu serwer udostępniający warstwę wizualną nie przechowuje żadnych danych odnośnie logiki biznesowej.

Wykorzystanie architektury SPA niesie za sobą szereg korzyści, takich jak chociażby lepszy odbiór aplikacji przez użytkownika, szybsza interakcja, odciążenie serwera (aktualizowane są jedynie fragmenty danych, nie ma potrzeby renderowania całej strony od nowa). Wadą tego rozwiązania jest konieczność pobrania stosunkowo dużych plików zawierających kod JavaScript (dotyczy to pierwszego załadowania strony). Z drugiej strony współczesne przeglądarki coraz lepiej obsługują tego typu strony, wykorzystując cache. Architektura SPA stosowana jest najczęściej w przypadku aplikacji użytkowych (np. B2B), natomiast MPA na stronach, gdzie istotnym czynnikiem jest optymalizacja pod kątem wyszukiwarek internetowych (SEO).

## Dlaczego nie klient desktopowy/mobilny?
Podczas realizowania zadania, można się zastanowić dlaczego nie zdecydowano się zbudować aplikacji desktopowej, czy też aplikacji mobilnej na system Android, iOS. Istnieją bowiem narzędzia, które usprawniłyby wydanie aplikacji na obydwa systemy (np. React Native, Xamarin). Problemem nadal pozostaje potrzeba stworzenia dodatkowo aplikacji dekstopowej. W związku z tym, przy realizacji projektu zdecydowano się na stworzenie aplikacji internetowej, która dostępna będzie niezależnie od platformy. Aplikacja wyświetlana w przeglądarce, dostosowana do urządzeń mobilnych poprzez wykorzystanie gotowych frameworków CSS, które pozwalają na prostą implementację widoków mobilnych. Kolejnym atutem aplikacji webowej jest dostępność oraz brak konieczności instalacji oprogramowania. Problemem może być tutaj jednak nieco gorsze odczucia i płynność przy korzystaniu z aplikacji, w porównaniu do wersji dekstopowej.

<div style="text-align:center;margin:30px 0;">
  <img width="220" src="https://i.imgur.com/W48h30E.png">
</div>


PWA (Progressive Web Apps) to pojęcie określające aplikację internetową, sprawiającą wrażenie działania jak aplikacja natywna. Aplikacja określona mianem PWA powinna być między innymi niezależna od sieci, progresywna, reagująca na działania użytkownika oraz bezpieczna. W celu zapewnienia wymienionych właściwości wykorzystywan są technologie service workers, local storage, push API, notifications API, reponsive web design.

## Dostępne technologie
Wymienione wcześniej założenia można spełnić ograniczając się do samego języka JavaScript. Tworzenie aplikacji SPA bez wykorzystania bibliotek byłoby uciążliwe i nieoptymalne. Społeczność zgromadzona wokół języka JavaScript jest duża, a liczba dostępnych bibliotek ciągle się zwiększa. Biblioteki JavaScript znajdują się w czołówce popularnych bibliotek wśród innych technologii.

![](https://i.imgur.com/kRg2Wt8.png)

Najpopularniejsze dostępne technologie frontendowe dla języka JavaScript to kolejno React, Angular i Vue. W zestawieniu znajduje się również jQuery, natomiast technologia ta uznawana jest przez społeczność jako przestarzała. Pomimo, że ilość pozostałych frameworków jest duża, to jednak ograniczymy się do tych najlepiej rozwiniętych i najpopularniejszych. Ważnym elementem jest również czy dana technologia nadal się rozwija. React, Angular oraz Vue są stale rozwijane i wokół nich zgromadzona jest duża społeczność. Wybrana technologia powinna być jak najbardziej elestyczna i skalowalna, tak aby umożliwić ewentualny rozwój aplikacji.



## Różnice pomiędzy technologiami
Głownymi technologiemi, które będzimy porównywać w tym punkcie będą React, Angular oraz Vue ze względu na ich wyższość nad innymi. Podstawowym elementem wyróżniającym Reacta od Vue oraz Angulara jest to, że jest jedynie biblioteką a nie pełnoprawnym frameworkiem. Reacta możemy uznać z framework dopiero wtedy kiedy weźmiemy pod uwagę react-router, flux, immutable itp. Jednak do działania Reacta rzeczy te nie są wymagane, dzięki temu technologia React posiada wysoką elestyczność przy integracji z bibliotekami czy innymi narzędziami. Natomiat jeżeli weźmiemy pod uwagę Angulara to jest on frameworkiem, który daje dobry początek na początku tworzenia aplikacji jednak aby zacząć poprawnie z niego korzystać należy dobrze poznać TrueScript oraz jego strukturę co nie jest już takie proste. Vue jest jednym z najprostrzych frameworków w tym zestawieniu. Pozwala na bezproblemowe utrzymanie kodu w czystości co jest szczególnie ważne dla małych zespołów oraz małych projektów. W sieci znajduje się masa odpowiedzi na popularne problemy przy użytkowniu Vue przez co próg wejścia jest stosunkowo niski. Aktualizacje Reacta czy Angulara nie należy się martwić ze względu na to, że jak do tej pory aktualizacje pojawiają się często i są rozbudowane. Ponadto obydwa frameworki należą do gigantów branży IT. Jeżeli chodzi o społeczność to zdecydowaną przwagę zdobywa React ze względu na to, że jest dostępny na rynku już 7 lat.

## Która technolgia została wybrana i dlaczego?
    // popularność, wsparcie, społeczność, poziom trudności, próg wejścia, aktualność

Biorąc pod uwagę czynniki opisane poniżej została wybrana technologia React. 
Biblioteka React została stworzona w 2014 roku więc nie jest technologią najmłodszą lecz napewno jedną z najpopularniejszych wykorzystywanych w dzisiejszych czasach. Liczba projektów opartych na React-cie sięga blisko 120 tysięcy, co wskazuje na bogatą społeczność. Ponadto jet znacznie łatwiejszy do wykorzystania niż np Angular czy Vue gdyż jest jedynie biblioteką. Sprawia to, że próg wejścia jest znacznie niższy. Jako jeden z najczęściej wykorzystywanych frameworków jest często aktualizowany. 
    
## Jak została zbudowana aplikacja