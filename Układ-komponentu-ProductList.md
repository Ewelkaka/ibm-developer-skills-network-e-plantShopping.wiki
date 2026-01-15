Strona produktu umożliwi Twoim użytkownikom zakupy różnych roślin, które sprzedajesz. Każda roślina będzie wyświetlana na własnej “karcie” z danymi związanymi z obiektem rośliny. Obiekty roślin będą przechowywane w tablicy. Postępuj zgodnie z tymi krokami dla tablicy i obiektów roślin.

Wyświetl tablicę roślin
Przejdź do komponentu ProductList.jsx, a zobaczysz tablicę o nazwie plantsArray z danymi roślin.
Każdy obiekt rośliny zawiera kategorie, nazwy właściwości, URL obrazu, opis i koszt.
Wyświetl szczegóły rośliny w tagu div z klasą product-grid.
Wykorzystaj metody tablicowe, aby przejść przez tablicę roślin.

Wskazówka: użyj metody map(), aby iterować po tablicy.

Renderuj szczegóły każdej rośliny na stronie, w tym nazwę, obraz, opis i koszt.

Wyświetl przycisk Dodaj do koszyka dla każdej rośliny.
Rozwiązanie wyświetlania roślin i przycisku dodania do koszyka
### 
{plantsArray.map((category, index) => ( // Loop through each category in plantsArray
  <div key={index}> {/* Unique key for each category div */}
    <h1>
      <div>{category.category}</div> {/* Display the category name */}
    </h1>
    <div className="product-list"> {/* Container for the list of plant cards */}
      {category.plants.map((plant, plantIndex) => ( // Loop through each plant in the current category
        <div className="product-card" key={plantIndex}> {/* Unique key for each plant card */}
          <img 
            className="product-image" 
            src={plant.image} // Display the plant image
            alt={plant.name} // Alt text for accessibility
          />
          <div className="product-title">{plant.name}</div> {/* Display plant name */}
          {/* Display other plant details like description and cost */}
          <div className="product-description">{plant.description}</div> {/* Display plant description */}
          <div className="product-cost">${plant.cost}</div> {/* Display plant cost */}
          <button
            className="product-button"
            onClick={() => handleAddToCart(plant)} // Handle adding plant to cart
          >
            Add to Cart
          </button>
        </div>
      ))}
    </div>
  </div>
))}

Copied!

Wrap Toggled!
Umieść powyższy kod w klasie o nazwie product-grid.
Utwórz jedną zmienną o nazwie addedToCart do zarządzania stanem przy użyciu hooka useState, aby śledzić, które produkty zostały dodane do koszyka.
Przykładowe rozwiązanie dla hooka useState
1
const [addedToCart, setAddedToCart] = useState({});

Copied!

Wrap Toggled!
Funkcjonalność Dodawania do Koszyka
Utwórz funkcję handleAddToCart, aby zaimplementować funkcjonalność dodawania rośliny do koszyka, gdy użytkownik wybierze przycisk Dodaj do koszyka. Funkcja ta powinna przyjmować jeden parametr, który zawiera informacje o wybranej roślinie. Te informacje powinny być następnie wysłane do addItem wewnątrz komponentu funkcjonalnego CartSlice.

Dodatkowo, odzwierciedl, że produkt został dodany do koszyka. Zaktualizuj stan setAddedToCart, ustawiając nazwę produktu jako klucz, a jego wartość na true.

Przykładowe rozwiązanie dla dodawania do koszyka
1
2
3
4
5
6
7
8
const handleAddToCart = (product) => {
  dispatch(addItem(product)); // Dispatch the action to add the product to the cart (Redux action)
  setAddedToCart((prevState) => ({ // Update the local state to reflect that the product has been added
    ...prevState, // Spread the previous state to retain existing entries
    [product.name]: true, // Set the current product's name as a key with value 'true' to mark it as added
  }));
};

Copied!

Wrap Toggled!
Uwaga: Upewnij się, że importujesz reduktor addItem z CartSlice.jsx

Funkcja handleAddToCart() przekaże szczegóły tej rośliny, którą użytkownik chce dodać do koszyka. A szczegóły rośliny do koszyka na poziomie globalnym za pomocą CartSlice.jsx.

Upewnij się, że zapisujesz te zmiany, przesyłając swój kod do swojego repozytorium na GitHubie.


