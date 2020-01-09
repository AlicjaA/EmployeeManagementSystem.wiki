# Technologie front-endowe

## Czym jest front-end?
Front-end to określenie warstwy wizualnej, które stosowane jest w odniesieniu do modelu, w którym warstwa logiki aplikacji odseparowana jest od warstwy wizualnej. Pojęcie front-end może określać warstwę abstrakcji, lecz można to doprecyzować jako określenie aplikacji, dzięki której użytkownik może komunikować się z warstwą udostępniającą dane i obsługującą logikę biznesową, zwaną back-endem. Termin ten stosowany jest zazwyczaj w dziedzinie projektowania aplikacji webowych, które opierają się na technologiach uruchamianych w przeglądarce użytkownika. Nowoczesne aplikacje front-endowe to aplikacje zbudowane na podstawie języka znaczników HTML, kaskadowych arkuszy stylów CSS oraz interpretowanego języka skryptowego JavaScript z wykorzystaniem zaawansowanych bibliotek. Z pojęciem front-end można również powiązać zagadnienia takie jak projektowanie interfejsu użytkownika (UI Design) oraz user experience (UX Design).

## MPA vs SPA
MPA (Multi-Page Application) to standardowe podejście do tworzenia witryn internetowych, w którym serwer przesyła użytkownikowi zbudowane drzewo DOM wraz ze wszystkimi zasobami potrzebnymi do jego wyrenderowania. Każda akcja użytkownika (zatwierdzenie formularza, przejście na inną podstronę) wiąże się z koniecznością przeładowania strony i ponownego przesłania dokumentu HTML. Zazwyczaj serwer udostępniający dokument HTML pełni również rolę źródła logiki biznesowej aplikacji. Można więc stwierdzić, że w tym przypadku warstwa logiki nie jest odseparowana konstrukcyjnie od warstwy prezentacji. 

SPA (Single-Page Application) to stosunkowo nowe podejście w tworzeniu aplikacji internetowych. W tym przypadku dokument HTML udostępniany użytkownikowi jest tylko raz i zawiera kod JavaScript, który obsługuje zmiany w drzewie DOM dokumentu. Każda interakcja z użytkownikiem i potrzeba zmiany zawartości generuje operację zmiany jedynie fragmentu drzewa DOM, przez co strona nie musi zostać załadowana ponownie. Architektura SPA wymaga wykorzystania serwera udostępniającego dane, ponieważ w tym podejściu serwer udostępniający warstwę wizualną nie przechowuje żadnych danych odnośnie logiki biznesowej.

Wykorzystanie architektury SPA niesie za sobą szereg korzyści, takich jak chociażby lepszy odbiór aplikacji przez użytkownika, szybsza interakcja, odciążenie serwera (aktualizowane są jedynie fragmenty danych, nie ma potrzeby renderowania całej strony od nowa). Wadą tego rozwiązania jest konieczność pobrania stosunkowo dużych plików zawierających kod JavaScript (dotyczy to pierwszego załadowania strony). Z drugiej strony współczesne przeglądarki coraz lepiej obsługują tego typu strony, wykorzystując cache. Architektura SPA stosowana jest najczęściej w przypadku aplikacji użytkowych (np. B2B), natomiast MPA na stronach, gdzie istotnym czynnikiem jest optymalizacja pod kątem wyszukiwarek internetowych (SEO).

## Dlaczego nie klient desktopowy/mobilny?
Podczas realizowania zadania, można się zastanowić dlaczego nie zdecydowano się zbudować aplikacji desktopowej, czy też aplikacji mobilnej na system Android, iOS. Istnieją bowiem narzędzia, które usprawniłyby wydanie aplikacji na obydwa systemy (np. React Native, Xamarin). Problemem nadal pozostaje potrzeba stworzenia dodatkowo aplikacji desktopowej. W związku z tym, przy realizacji projektu zdecydowano się na stworzenie aplikacji internetowej, która dostępna będzie niezależnie od platformy. Aplikacja wyświetlana w przeglądarce, dostosowana do urządzeń mobilnych poprzez wykorzystanie gotowych frameworków CSS, które pozwalają na prostą implementację widoków mobilnych. Kolejnym atutem aplikacji webowej jest dostępność oraz brak konieczności instalacji oprogramowania. Problemem może być tutaj jednak nieco gorsze odczucia i płynność przy korzystaniu z aplikacji, w porównaniu do wersji desktopowej.

<div style="text-align:center;margin:30px 0;">
  <img width="220" src="https://i.imgur.com/W48h30E.png">
</div>


PWA (Progressive Web Apps) to pojęcie określające aplikację internetową, sprawiającą wrażenie działania jak aplikacja natywna. Aplikacja określona mianem PWA powinna być między innymi niezależna od sieci, progresywna, reagująca na działania użytkownika oraz bezpieczna. W celu zapewnienia wymienionych właściwości wykorzystywane są technologie service workers, local storage, push API, notifications API, responsive web design.

## Dostępne technologie
Wymienione wcześniej założenia można spełnić ograniczając się do samego języka JavaScript. Tworzenie aplikacji SPA bez wykorzystania bibliotek byłoby uciążliwe i nieoptymalne. Społeczność zgromadzona wokół języka JavaScript jest duża, a liczba dostępnych bibliotek ciągle się zwiększa. Biblioteki JavaScript znajdują się w czołówce popularnych bibliotek wśród innych technologii.

![](https://i.imgur.com/kRg2Wt8.png)

Najpopularniejsze dostępne technologie frontendowe dla języka JavaScript to kolejno React, Angular i Vue. W zestawieniu znajduje się również jQuery, natomiast technologia ta uznawana jest przez społeczność jako przestarzała. Pomimo, że ilość pozostałych frameworków jest duża, to jednak ograniczymy się do tych najlepiej rozwiniętych i najpopularniejszych. Ważnym elementem jest również czy dana technologia nadal się rozwija. React, Angular oraz Vue są stale rozwijane i wokół nich zgromadzona jest duża społeczność. Wybrana technologia powinna być jak najbardziej elastyczna i skalowalna, tak aby umożliwić ewentualny rozwój aplikacji.

## Różnice pomiędzy technologiami
Głównymi technologiami, które będziemy porównywać w tym punkcie będą React, Angular oraz Vue. Podstawowym elementem wyróżniającym Reacta na tle Angulara oraz Vue jest to, że jest jedynie biblioteką a nie pełnoprawnym frameworkiem. Angular dostarcza kompleksowych narzędzi do budowy rozbudowanych aplikacji, natomiast React jest wysoce skalowalny poprzez możliwość rozbudowy o dedykowane biblioteki. Vue charakteryzuje się najniższym progiem wejścia oraz uproszczoną strukturą, w większym stopniu wspiera budowę aplikacji niż determinuję jej strukturę.

### React
- aby być pełnoprawnym frameworkiem wymaga dołączenia dodatkowych bibliotek;
- średni próg wejścia;
- wykorzystuje virtual DOM;
- umożliwia szybkie zbudowanie aplikacji dzięki Create React App;
- wysoka popularność, ponad 70tyś wątków na stackoverflow;
- dobrze skalowalny;
- reużywalne komponenty;

### Angular
- wymaga znajomości TypeScript;
- wysoki próg wejścia;
- oparty o programowanie obiektowe;
- dużo wbudowanych komponentów;
- możliwość budowy bez użycia dodatkowych bibliotek;

### Vue
- wymaga podstawowej znajomości JS;
- niski próg wejścia;
- wysoka elastyczność;
- wykorzystuje virtual DOM podobny do Reacta;
- niewielkie rozmiary;
- wysoka wydajność;
- sporadyczne aktualizacje;
- bibliotekę tworzy niewielki zespół;

React może być traktowany jako pełnoprawny framework, jeśli rozpatrzymy go w połączeniu z bibliotekami react-router, redux, itd. Jednak do działania Reacta rzeczy te nie są wymagane, dzięki temu technologia ta posiada wysoką elastyczność przy integracji z bibliotekami czy innymi narzędziami. Natomiast Angular jest frameworkiem, który daje dobry początek do tworzenia rozbudowanych aplikacji. Aby zacząć z niego poprawnie korzystać wymagana jest znajomość TypeScript. Vue jest jednym z najprostszych frameworków w tym zestawieniu. Pozwala na bezproblemowe utrzymanie kodu w czystości, co jest szczególnie ważne dla małych zespołów oraz małych projektów. W sieci znajduje się dużo odpowiedzi na popularne problemy przy użytkowaniu Vue, przez co próg wejścia jest stosunkowo niski. Częstotliwość aktualizacji Reacta i Angulara jest wysoka ze względu na to, że pracują nad nimi duże zespoły, a ponadto obydwa frameworki należą do gigantów branży IT.

## Która technologia została wybrana i dlaczego?
Rozważając wszystkie za i przeciw, biorąc pod uwagę osobiste preferencje oraz dotychczasową znajomość, jako podstawę budowy aplikacji front-end został wybrany React. Biorąc pod uwagę stopień zaawansowania zespołu jak i projektu, zdaje się on słusznym wyborem.

## Jak została zbudowana aplikacja
Jako podstawę tworzenia aplikacji został wybrany React w wersji 16.12. Projekt został zbudowany przy użyciu narzędzia Create React App. Do zarządzania zależnościami wykorzystano menadżer pakietów Yarn, można również bez przeszkód wykorzystać NPM.

### Struktura projektu

```
app
├── package.json
├── public
│   ├── favicon.ico
│   └── ...
├── README.md
├── src
│   ├── actions
│   ├── api.js
│   ├── assets
│   │   ├── images
│   │   │   └── logo.png
│   │   └── scss
│   │       └── index.scss
│   ├── components
│   │   ├── main
│   │   │   └── App
│   │   │       ├── App.jsx
│   │   │       └── index.jsx
│   │   ├── modules
│   │   │   ├── Aside
│   │   │   │   ├── Aside.jsx
│   │   │   │   ├── index.jsx
│   │   │   │   └── Submenu
│   │   │   │       ├── index.jsx
│   │   │   │       └── Submenu.jsx
│   │   │   ├── GuestRoute
│   │   │   │   ├── GuestRoute.jsx
│   │   │   │   └── index.jsx
│   │   │   ├── ProtectedRoute
│   │   │   │   ├── index.jsx
│   │   │   │   └── ProtectedRoute.jsx
│   │   │   ├── Search
│   │   │   │   ├── index.jsx
│   │   │   │   └── Search.jsx
│   │   │   └── ...
│   │   ├── views
│   │   │   ├── Home
│   │   │   │   ├── Home.jsx
│   │   │   │   └── index.jsx
│   │   │   └── SignIn
│   │   │       ├── index.jsx
│   │   │       └── SignIn.jsx
│   │   └── ...
│   ├── config.js
│   ├── index.jsx
│   ├── reducers
│   │   ├── agencies.js
│   │   ├── index.js
│   │   └── session.js
│   ├── serviceWorker.js
│   └── store.js
└── yarn.lock
```
### Nawigacja po aplikacji
Do nawigacji po aplikacji wykorzystano bibliotekę `react-router-dom`, która pozwala na przemieszczanie się pomiędzy stworzonymi komponentami w zależności od adresu URL podanego w przeglądarce. Przełączanie pomiędzy podstronami zrealizowane jest w języku JavaScript, nie ma więc konieczności na komunikację z serwerem.

Poniżej przedstawiono deklarację adresów, pod którymi będą dostępne komponenty. Komponenty pełnią w tym przypadku rolę podstron.
```javascript
import {
  Route,
  Switch,
  BrowserRouter,
} from 'react-router-dom';

const App = () => (
    <BrowserRouter>
      <Header />
      <Switch>
        <Route exact path="/" component={Home} />
        <Route exact path="/employees" component={Employees} />
        <Route exact path="/agencies" component={Agencies} />
        // ...
      </Switch>
    </BrowserRouter>
);
```

### Zapytania do API
Zapytania do serwera wykonywane są przy użyciu biblioteki Axios. Uwierzytelnianie odbywa się poprzez dołączenie danych uwierzytelniających do zapytania Axios przy użyciu Axios Interceptors.

### Zarządzanie stanem aplikacji
Do zarządzania stanem aplikacji została wykorzystana biblioteka Redux oraz React Redux, która pozwala na wykorzystanie architektury Redux wraz z biblioteką React. W katalogu `reducers` zlokalizowano metody obsługujące akcje, które modyfikują stan aplikacji. Akcje wywoływane są z poziomu komponentów, natomiast zapytania do serwera kierowane są z poziomu akcji, co jest możliwe do osiągnięcia dzięki middleware. Biblioteka Redux Thunk pozwala na wykonywanie asynchronicznych zapytań do API z poziomu akcji.

Przykład definicji akcji do pobierania listy pracowników:
```javascript
const fetchUsers = () => async dispatch => {
  // Use dispatch using redux-thunk syntax
  dispatch({ type: 'FETCH_USERS_REQUEST' })

  try {
    const response = await axios.get('/api/users')
    const { data } = response

    dispatch({ type: 'FETCH_USERS_SUCCESS', data })
  } catch (error) {
    dispatch({ type: 'FETCH_USERS_FAILURE', error })
  }
}
```

### Podejście Atomic Design
Do budowy struktury aplikacji planujemy wykorzystać podejście Atomic Design. W tym systemie projektowania interfejsu tworzone komponenty dzielone są na grupy, które odpowiadają składnikom występującym w rzeczywistości. Elementy interfejsu dzielone są na najmniejsze struktury, z których budowane są coraz większe grupy elementów. Przy takim podejściu cały interfejs budowany jest z wcześniej przygotowanych fragmentów. Pozwala to na ujednolicenie elementów aplikacji oraz wielokrotne wykorzystanie struktur, eliminując jednocześnie ich powielanie, co pozwala w prosty sposób wprowadzać w nich zmiany.