<h1 align="center">Konfiguracja VSCode</h1>

Mając w projekcie plik tslint.json zwróć uwagę na za komentowanie sobie w nim następujących właściwości
```json
// "indent": [
// 	true,
// 	"spaces"
// ],
```
z uwagi na to że WebStorm i VScode inaczej interpretują ta sama właściwość

<a href="https://github.com/bialka104b/Head-Hunter-Backend/wiki/Konfiguracja-dla-zespo%C5%82u-w-VSCode">https://github.com/bialka104b/Head-Hunter-Backend/wiki/Konfiguracja-dla-zespo%C5%82u-w-VSCode</a>
<h1 align="center">Konfiguracja WebStorm</h1>
<a href="https://github.com/bialka104b/Head-Hunter-Backend/wiki/CONFIGURE-TS-LINT-WEBSTORM">https://github.com/bialka104b/Head-Hunter-Backend/wiki/CONFIGURE-TS-LINT-WEBSTORM</a>


<h1 align="center">REFAKTORYZACJA</h1>
<hr>
<br>


This project is under license from MIT. For more details, see the [LICENSE](LICENSE.md) file.
Made with :heart: by <a href="https://github.com/bialka104b" target="_blank">mjamroz</a>


## :monkey: 1.Nie używamy zmiennych 'var' (dotyczy to również deklaracji w pętlach) :monkey: ##
:question: Dlaczego :question: Zmienne typu var mają tendencje do przeciekania poza zasięg bloku kodu co może powodować nieoczekiwane wartości zmiennej i błędy w całym programie. Trudniej jest zapanować nad tego typu zmiennymi.

- Słowo kluczowe **var** deklaruje zmienną o aktualnym kontekście wykonania, wraz z opcjonalnym zaincjalizowaniem wartością. Można je nadpisywać.
- Słowo kluczowe **let** deklaruje zmienną w zasięgu bloku, i tak jak zmienną **var** można ją nadpisywać.
- Słowo kluczowe **const** deklaruje stałe w zasięgu bloku, podobne do słowa kluczowego **let**, ale nie można nadpisywać tej stałej. Można jednak wykonywać na nich metody tablicowe typu push(). Deklaracja const tworzy referencję typu read-only do wartości.

:bulb: Ponadto:
- Zmienne typu **'var'**, którym nie przypiszesz wartości na początku mają wartość undefined;
- Zmienne zadeklarowane jako **const** i **let** przed przypisaniem im wartości są w stanie zwanym Temporal Dead Zone
Jest to spowodowane tak zwanym WINDOWANIEM

[Więcej](https://bulldogjob.pl/readme/var-let-i-const-hoisting-i-zasieg-w-javascript)
<!-- <a href="#top">Back to top</a> -->

## :camel: 2. Nazwy zmiennych oraz funkcji piszemy wg zasady camelCase  :camel:

:x: BAD
```js
const name_animal = 'Camel';
function camel_case(){}

const nameanimal = 'Camel';
function camelcase(){}

const NameAnimal = 'Camel';
function CamelCase(){}
```
:heavy_check_mark: GOOD
```js
const nameAnimal = 'Camel';
function camelCase(){}
```
:bangbang: wyjątkiem są nazwy klas i konstruktorów, które zaczynają się wielką literą – User, MyModel itp. jest to tzw. PascalCase :bangbang:

## :hamburger: 3. Nazwy klas i identyfikatorów do styli CSS piszemy konwencją burger-case :hamburger:

:x: BAD
```html
<span class="FontXSmall">
	Przykładowy tekst
</span>

<span class="fontXSmall">
	Przykładowy tekst
</span>

<span class="font_X_Small">
	Przykładowy tekst
</span>
```
:heavy_check_mark: GOOD
```html
<span class="font-x-small">
	Przykładowy tekst
</span>
```

##  :hatched_chick: 4. Przy pisaniu kodu uzywamy wcięć 'TAB' (o rozmiarze 4 spacji)  :hatched_chick:
:heavy_check_mark: Przykład:
```js
function camelCase(){
    console.log("Hello World")
    const arrayAnimals = [
        "Duck",
        "Cat",
        "Chicken"
    ]
}
```
## :snake: 5. Przy deklarowaniu wartości zmiennych string uzywamy podwójnych cudzysłowiów lub TEMPLATE-STRING :snake:

:heavy_check_mark: GOOD
```js
const animal = "Duck";
```
:x: BAD
```js
const animal = 'Duck';
```
W sytuacjach gdzie mamy tłumaczenia używamy cudzysłowiów pojedynczych.
**Tam gdzie to możliwe** używamy **templete stringów** do łączenia ciógów w całość.
:cherries: Na przykład:
```js
const animal1 = "Duck";
const animal2 = "Chicken";

const myString = `The ${animal1} and the ${animal1} are birds`;
```

##  :bug: 6. W edytorze korzystamy z formatowania, które powoduje że maksymalna ilość znaków w 1 lini kodu to 80 ##
Zwiększy to czytelność kodu.
VisualStudioCode oferuje domyslnie takie formatowanie. Mozna skorzystać również z różnych linterów.

##  :chicken: 7. Nie używamy zmiennych typu 'x', 'y', 'z' w callback-ach  :chicken:
Zmienne powinny odzwierciedlać nazwę elementu tablicy w poszczególnej iteracji.
Nie zmuszaj ludzi do zapamiętywania kontekstu zmiennych. Zmienne należy rozumieć nawet wtedy, gdy czytelnikowi nie udało się prześledzić całej historii ich powstania.

:x: BAD
```js
const names = ["John", "Jane", "Joseph"];
names.forEach(v => {
    doStuff();
    doSomethingExtra();
    dispatch(v);
});
```
:heavy_check_mark: GOOD
```js
const names = ["John", "Jane", "Joseph"];
names.forEach(name => {
    doStuff();
    doSomethingExtra();
    dispatch(name);
});
```

##  :panda_face: 8. Nie dodawaj zbędnego kontekstu do nazw właściwości  :panda_face:
Jeśli nazwa klasy lub obiektu mówi Ci, czym one są, to nie umieszczaj tego w nazwie zmiennej.

:x: BAD
```js

const Book = {
    bookName: "Programming with JavaScript", //here book...
    bookPublisher: "Penguin", //here book...
    bookColour: "Yellow" //here book...
};

function wrapBook(book) {
    book.bookColour = "Brown";
}
```
:heavy_check_mark: GOOD
```js
const Book = {
    name: "Programming with JavaScript",
    publisher: "Penguin",
    colour: "Yellow"
};
function wrapBook(book) {
    book.colour = "Brown";
}
```

## :elephant: 9. Używaj domyślnych argumentów :elephant:
Jeśli to możliwe to warto zadbać o dodanie sensownych domyślnych wartości dla argumentów, co ułatwi wykorzystanie funkcji.

:x: BAD
```js
function addEmployeeType(type){
    const employeeType = type || "intern";
}
```
:heavy_check_mark: GOOD
```js
function addEmployeeType(type = "intern"){}
```

##  :bird: 10. Używaj ścisłego sprawdzania typu :bird:
**Jeśli uzywasz zmiennych nietypowanych to:**
:heavy_check_mark: Zamiast ==, użyj ===.
Pomogłoby to uniknąć później wszelkiego rodzaju niepotrzebnych problemów. Jeżeli sprawdzenie przy pomocy == nie zostanie poprawnie obsłużone, może to wtedy dramatycznie wpłynąć na logikę programu.
```js
0 == false // true
0 === false // false
2 == "2" // true
2 === "2" // false
```

## :octopus: 11. Używaj opisowych nazw funkcji i zmiennych, które mówią same za siebie :octopus:
Lepiej uzyć dłuższej nazwy która opisuje co robi funkcja niż krótkiej która za wiele nie mówi.

:x: BAD
```js

function sMail(user){}
```
:heavy_check_mark: GOOD
```js
function sendEmail(emailAddress){}
```

## :penguin: 12. Funkcje powinny robić jedną rzecz :penguin:
Jeśli to możliwe unikaj zbyt skomblikowanej logiki i wielu czynności w obrębie 1 funkcji.
Funkcję przypisaną do tylko jednej czynności można łatwo refaktoryzować, a Twój kod będzie wtedy o wiele bardziej czytelny.

:x: BAD
```js
function notifyListeners(listeners) {
  listeners.forEach(listener => {
    const listenerRecord = database.lookup(listener);
    if (listenerRecord.isActive()) {
      notify(listener);
    }
  });
}
```
:heavy_check_mark: GOOD
```js
function notifyActiveListeners(listeners) {
  listeners.filter(isListenerActive).forEach(notify);
}

function isListenerActive(listener) {
  const listenerRecord = database.lookup(listener);
  return listenerRecord.isActive();
}
```

## :pig: 13. Usuwamy niepotrzebne linie kodu z naszego programu :pig:
Zasada dotyczy:
- :cherries: nieużywanych importów w plikach .ts, .js
- :grapes: pozostawionych console.log()
- :watermelon: komentarzy które nie opisują lub nie dokumentują kodu. Komentuj tylko rzeczy, które mają złożoność logiki biznesowej.
- :strawberry: zbędnych białych znaków typu ENTER które nie poprawiają czytelności
- :banana: klas w plikach html które nie posiadają żadnych styli

**Podświetlanie niepotrzebnych lini umozliwia dodatek do VSC:
Angular Theme v3.2.0 autor: MichaellAlavedraMunayco***

## :dragon_face: 14. Starajmy się uzywać destrukturyzacji tablic i obiektów jeśli jest to możliwe :dragon_face:

:x: BAD
```js
const address = "One Infinite Loop, Cupertino 95014";
const cityZipCodeRegex = /^[^,\\]+[,\\\s]+(.+?)\s*(\d{5})?$/;
saveCityZipCode(
  address.match(cityZipCodeRegex)[1],
  address.match(cityZipCodeRegex)[2]
);
```

:heavy_check_mark: GOOD
```js
const address = "One Infinite Loop, Cupertino 95014";
const cityZipCodeRegex = /^[^,\\]+[,\\\s]+(.+?)\s*(\d{5})?$/;
const [_, city, zipCode] = address.match(cityZipCodeRegex) || []; //destructuring array
saveCityZipCode(city, zipCode);
```

# :four_leaf_clover: POLECANE DODATKI DO VisualStudioCode :four_leaf_clover:
- Bracket Pair Colorizer - kolorowanie klamerek {} [] kodu. Możliwośc ustawienia własnych kolorów
- GitGraph - pokazuje drzewo branchy w projekcie oraz daje dostęp do podglądu comittów
- SVG autor: jock - umożliwia podgląd obrazu SVG z poziomu edytora
- Auto RenameTag - zmiana nazwy taga otwierającego powoduje jednocześnie zmiane nazwy tagu zamykającego
- ESDocMDN - dokumentacja MDN z poziomu edytora w formie podglądu strony html
- Colorful Comments - kolorowanie komentarzy dokumntujących (7 kolorów)
- ReadmePattern - dodatek do pisania i generowania szablonu Readme
