Importowanie niezbędnych funkcji i plików:

Funkcja configureStore() z pakietu @reduxjs/toolkit jest importowana w celu skonfigurowania sklepu Redux.
cartReducer z pliku CartSlice.jsx, który jest importowany, zarządza fragmentem stanu związanym z koszykiem zakupowym.
1
2
import { configureStore } from '@reduxjs/toolkit';
import cartReducer from './CartSlice';

Copied!

Wrap Toggled!
Konfiguracja sklepu:

Funkcja configureStore() jest używana do skonfigurowania sklepu Redux.
W obiekcie konfiguracyjnym przekazywanym do configureStore(), klucz reducer określa funkcje redukujące. W tym przypadku cartReducer jest przypisany do zarządzania fragmentem stanu cart.


// Create a Redux store using configureStore from Redux Toolkit
const store = configureStore({
    // Define the root reducer object
    reducer: {
        // 'cart' is the name of the slice in the store, and it's managed by cartReducer
        cart: cartReducer,
    },
});
export default store; // Export the store for use in the app (e.g., in <Provider store={store}>)

Copied!

Wrap Toggled!
Eksportowanie sklepu:

Skonfigurowany sklep Redux jest eksportowany za pomocą export default store;, aby mógł być używany w całej aplikacji do zarządzania stanem.
1
export default store;

Copied!

Wrap Toggled!
Uwaga:
- Ten kod store.js jest wstępnie skonfigurowany w repozytorium i gotowy do użycia.
- Upewnij się, że zapiszesz te zmiany, przesyłając swój kod do swojego repozytorium na GitHubie.