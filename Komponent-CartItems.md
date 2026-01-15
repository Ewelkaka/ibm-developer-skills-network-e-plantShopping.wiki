Następnie ukończysz rozwój komponentu CartItem.jsx, który wyświetla przedmioty znajdujące się w koszyku. Ten komponent ma szereg funkcjonalności, które znajdziesz w typowym koszyku na zakupy:

Oblicz całkowity koszt wszystkich przedmiotów w koszyku.
Oblicz subtotal dla każdego rodzaju rośliny w koszyku.
Kontynuuj zakupy
Zwiększaj i zmniejszaj liczbę każdego rodzaju rośliny w koszyku
Usuń (skasuj) całkowicie dany rodzaj rośliny z koszyka.
Będziesz wysyłać szczegóły dotyczące zwiększania, zmniejszania i aktualizacji ilości z pliku Redux.

Po zakończeniu, strona koszyka powinna wyglądać podobnie do poniższego:


Koszt wszystkich przedmiotów w koszyku
W funkcji calculateTotalAmount() potrzebujesz funkcji do obliczenia kosztu wszystkich przedmiotów w koszyku. Istnieje kilka sposobów, aby to obliczyć.
Przykładowy opis algorytmu obliczania całkowitego kosztu
Kontynuuj zakupy
Użytkownicy powinni mieć możliwość powrotu do strony z listą roślin, aby kontynuować zakupy, będąc na stronie koszyka. W funkcji handleContinueShopping() wywołaj funkcję onContinueShopping(e), przekazaną z komponentu nadrzędnego.
Zakupy
W tym projekcie nie jest wymagane dostarczenie funkcji handleCheckoutShopping(), ale możesz chcieć to zrobić dla dalszego zgłębiania tematu i praktyki. Na razie po prostu dodaj poniższy kod, aby powiadomić użytkownika, że ta funkcja zostanie dodana w późniejszym terminie.

const handleCheckoutShopping = (e) => {
  alert('Functionality to be added for future reference');
};

Copied!

Wrap Toggled!
Inkrementacja i dekrementacja
Dla funkcji handleIncrement() i handleDecrement() musisz wywołać reduktor updateQuantity() w pliku CartSlice.jsx. W argumencie funkcji dodaj jeden do wartości item.quantity lub odejmij jeden, odpowiednio.

Ponadto, dla handleDecrement() będziesz potrzebować instrukcji if-else, aby obsłużyć ten przypadek.
– Jeśli ilość przedmiotu jest większa niż 1, wywołaj updateQuantity, aby zmniejszyć ilość o 1.
– W przeciwnym razie, jeśli ilość spadnie do 0, wywołaj akcję removeItem, aby usunąć typ rośliny z koszyka.

Kliknij tutaj, aby zobaczyć wskazówki
Usuń roślinę z koszyka
Dla funkcji handleRemove() musisz wywołać akcję removeItem, aby usunąć przedmiot z koszyka.
Podsubtotal przedmiotu
Oblicz całkowity koszt przedmiotu, mnożąc jego ilość przez cenę jednostkową w funkcji calculateTotalCost().
Wyodrębnij wartość numeryczną z ciągu kosztów przedmiotu, używając parseFloat(item.cost.substring(1)) przed wykonaniem mnożenia.
Uwaga: Upewnij się, że te obsługiwacze zdarzeń aktualizują interfejs użytkownika w czasie rzeczywistym. Gdy użytkownik zmienia liczbę danego typu rośliny, powinny być odpowiednio aktualizowane:
• Ilość pojedynczej rośliny.
• Podsubtotal przedmiotu.
• Całkowity koszt.
• Całkowita liczba przedmiotów w ikonie koszyka.
• Po kliknięciu przez użytkownika przycisku „Dodaj do koszyka” dla przedmiotu rośliny, przycisk powinien stać się nieaktywny i szary, a jego etykieta powinna zaktualizować się na „Dodano do koszyka”, aby wskazać, że przedmiot został już dodany.



Upewnij się, że zapisujesz te zmiany, przesyłając swój kod do swojego repozytorium GitHub.

