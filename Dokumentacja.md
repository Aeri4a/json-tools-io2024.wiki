Dokumentacja pisana po polsku, w trzeciej osobie i generowana jako JavaDoc.

Pierwsze zdanie będące zwięzłym opisem zaczyna się od czasownika.
## Przykładowy doc comment dla metody:
```java
/**
* Oblicza iloraz dwóch liczb.
*
* @param a dzielna 
* @param b dzielnik
* @return wynik dzielenia liczby a przez liczbę b
*/
```
## Kolejność tagów:
- `@param` (dla metod i konstruktorów)
- `@return` (dla metod)
- `@exception` (dla metod)
- `@see` (dla metod)
## Zalecane jest używanie  `<code>...</code>` dla kluczowych słów/nazw takich jak:
- Java keywords
- package names
- class names
- method names
- interface names
- field names
- argument names
- code examples

W celu wygenerowania dokumentacji na potrzeby jej zweryfikowania, można posłużyć się komendą `mvn javadoc::javadoc`.
Dokumentacja zostanie umieszczona w **target -> reports-> apidocs**.