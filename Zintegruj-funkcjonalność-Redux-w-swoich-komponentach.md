Komponent ProductList
Zainicjalizuj stan koszyka w sklepie Redux, aby śledzić przedmioty w koszyku.
Kliknij tutaj, aby zobaczyć wskazówki
1
dispatch(addItem(product));

Copied!

Wrap Toggled!
Użyj akcji addItem, aby dodać wybrane produkty do koszyka.
Uzyskaj dostęp do sklepu Redux, aby pobrać i wyświetlić łączną ilość przedmiotów aktualnie w koszyku.
Kliknij tutaj, aby zobaczyć wskazówki

const calculateTotalQuantity = () => {
 return CartItems ? CartItems.reduce((total, item) => total + item.quantity, 0) : 0;
  };

Copied!

Wrap Toggled!
Komponent CartItem
Użyj akcji updateQuantity, aby zmienić liczbę przedmiotów w koszyku.
Użyj akcji addItem, aby dodać nowy produkt do koszyka.
Użyj akcji removeItem, aby całkowicie usunąć przedmiot z koszyka.
Kliknij tutaj, aby zobaczyć wskazówki
Uwaga: Upewnij się, że zapisujesz te zmiany, przesyłając swój kod do swojego repozytorium na GitHubie

