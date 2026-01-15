### Przejdź do pliku main.jsx w folderze src.

Komponent Provider z biblioteki react-redux jest już zaimportowany. Ten komponent umożliwia wszystkim komponentom w aplikacji dostęp do sklepu Redux.

1
import { Provider } from 'react-redux';

Copied!

Wrap Toggled!
Sklep Redux jest importowany z pliku store.js. Ten sklep przechowuje stan aplikacji, korzystając z reduktora zdefiniowanego w pliku CartSlice.jsx.
1
import store from './store.js';

Copied!

Wrap Toggled!
Komponent App jest opakowany w komponent Provider, do którego jako prop przekazywany jest sklep Redux. Dzięki temu wszystkie komponenty w aplikacji mogą uzyskać dostęp do globalnego stanu zarządzanego przez Redux i wchodzić z nim w interakcje.
1
2
3
<Provider store={store}>
  <App />
</Provider>

Copied!

Wrap Toggled!
Wdrażanie aplikacji za pomocą GitHub Pages
Wdróż za pomocą GitHub Pages
Aby wdrożyć swoją aplikację react na GitHubie, musisz zainstalować gh-pages. Umożliwia to użycie go jako narzędzia do wdrażania projektu na GitHub Pages. Wykonaj podane polecenie w terminalu


npm install gh-pages --save-dev

Copied!

Wrap Toggled!
Dodaj podane linie przed "build": "vite build" w pliku package.json.


"predeploy": "npm run build",
"deploy": "gh-pages -d dist",

Copied!

Wrap Toggled!


Następnie w pliku vite.config.js dodaj tę linię przed plugins: [react()]

1
base: "/NAZWA_TWOJEGO_REPOZYTORIUM",

Copied!

Wrap Toggled!


Uwaga: Zamiast <NAZWA_TWOJEGO_REPOZYTORIUM> wpisz swoją własną nazwę repozytorium, na przykład, jeśli twoja nazwa repozytorium na GitHubie to learning_react, powinno to wyglądać jak base: "/learning_react".

Teraz wykonaj polecenie wdrożenia w terminalu, aby wykonać skrypt “deploy” zdefiniowany w pliku package.json, wdrażając projekt na GitHub Pages za pomocą narzędzia gh-pages.

1
npm run deploy

Copied!

Wrap Toggled!


Uwaga: Kiedy dokonasz jakiejkolwiek zmiany w swoim kodzie, musisz zapisać wszystkie pliki i wykonać polecenia git dla nich.

Wykonaj polecenia git add i git commit, aby zaktualizować zmiany w swoim kodzie. Następnie wykonaj polecenie git push, aby zaktualizować swoje repozytorium na GitHubie w celu odpowiedniego zarządzania kodem.

Przejdź do swojego repozytorium na GitHubie. Następnie przejdź do repozytorium swojej strony, które utworzyłeś.

Pod nazwą swojego repozytorium kliknij Ustawienia.



Przejdź do lewego paska nawigacyjnego. W sekcji Kod i automatyzacja w pasku bocznym kliknij Strony.

Zakładka Ustawienia z zaznaczonymi Stronami

Zobaczysz stronę pokazującą poniższy widok. Kliknij menu rozwijane, gdzie widzisz Brak, a następnie kliknij gh-pages, a potem kliknij przycisk Zapisz.



Odśwież swoją stronę ponownie, a zobaczysz link, tak jak poniżej. Zamiast shoppingreact, zobaczysz nazwę swojego repozytorium na GitHubie.



Uwaga: Jeśli nie możesz zobaczyć linku, poczekaj (1-2) minuty i odśwież stronę ponownie.

Kliknij powyższy wygenerowany link, aby zobaczyć swoją stronę internetową na żywo.

gh react.png

Uwaga:

Ten kod jest wstępnie skonfigurowany w repozytorium i gotowy do użycia.
Upewnij się, że zapisujesz te zmiany, przesyłając swój kod do repozytorium na GitHubie.
Po wdrożeniu na GitHub Pages może minąć trochę czasu, zanim wszystkie treści i obrazy pojawią się prawidłowo. Proszę poczekać kilka dodatkowych minut na pełne załadowanie aplikacji.