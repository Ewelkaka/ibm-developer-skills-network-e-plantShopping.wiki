## Masz podstawowy układ w pliku CartSlice.jsx.

Zdefiniuj funkcje reduktora

Teraz zaimplementuj właściwość reduktora slice do dodawania, usuwania i aktualizowania liczby przedmiotów w koszyku.

Te funkcje reduktora będą wywoływane, gdy użytkownik będzie chciał dodać lub usunąć ilość roślin w komponencie cartItems.

Reduktor addItem() dodaje nowy przedmiot rośliny do tablicy items, którą zainicjowałeś w poprzednim kroku.

Funkcja addItem() powinna być wywoływana, gdy użytkownik wybierze Dodaj do koszyka na stronie z listą roślin. Następnie zostanie wywołana funkcja handleAddToCart(), która ma typ rośliny jako parametr.

Funkcja handleAddToCart() następnie wyśle szczegóły rośliny do funkcji reduktora addItem() w CartSlice.jsx.

przykładowe rozwiązanie reduktora addItem()

addItem: (state, action) => {
  const { name, image, cost } = action.payload; // Destructure product details from the action payload
  // Check if the item already exists in the cart by comparing names
  const existingItem = state.items.find(item => item.name === name);
  if (existingItem) {
    // If item already exists in the cart, increase its quantity
    existingItem.quantity++;
  } else {
    // If item does not exist, add it to the cart with quantity 1
    state.items.push({ name, image, cost, quantity: 1 });
  }
},

Copied!

Wrap Toggled!
Teraz musisz dokończyć kod dla reduktorów removeItem() i updateQuantity().

removeItem(): Ten reduktor usuwa przedmiot z koszyka na podstawie jego nazwy i jest wywoływany, gdy użytkownik chce usunąć produkty z koszyka.

Przykładowe rozwiązanie reduktora removeItem()
1
state.items = state.items.filter(item => item.name !== action.payload);

Copied!

Wrap Toggled!
updateQuantity(): Aby stworzyć tę funkcję, zacznij od wyodrębnienia nazwy przedmiotu i ilości z action.payload. Następnie, poszukaj przedmiotu w tablicy state.items, który odpowiada wyodrębnionej nazwie. Jeśli przedmiot zostanie znaleziony, zaktualizuj jego ilość na nową wartość podaną w ładunku. To zapewnia, że ilość przedmiotu jest prawidłowo aktualizowana w zależności od akcji.
przykładowe rozwiązanie reduktora updateQuantity()

const { name, quantity } = action.payload; // Destructure the product name and new quantity from the action payload
// Find the item in the cart that matches the given name
const itemToUpdate = state.items.find(item => item.name === name);
if (itemToUpdate) {
  itemToUpdate.quantity = quantity; // If the item is found, update its quantity to the new value
}

Copied!

Wrap Toggled!
Obsługa Akcji
Eksportuj twórców akcji, addItem(), do użycia w ProductList.jsx, removeItem() oraz updateQuantity(), do użycia w CartItem.jsx.
Eksportuj również reduktor jako domyślny do użycia w store.js.
Upewnij się, że zapisujesz te zmiany, przesyłając swój kod do repozytorium na GitHubie.