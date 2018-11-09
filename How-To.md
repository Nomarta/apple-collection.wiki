### Pobieranie aktualnego kodu z repozytorium <br/>
Otwórz terminal, używając `cd` przejść do folderu projektu, a następnie: <br/>
`git pull` <br/>

### Wysyłanie kodu do repozytorium <br/>
Otwórz terminal, używając `cd` przejść do folderu projektu, a następnie: <br/>
`git status` <br/>
`git add --all` <br/>
`git commit -m "your_message"` <br/>
`git push` <br/>

### Start aplikacji<br/>
Otwórz terminal, używając `cd` przejść do folderu projektu, a następnie: <br/>
`node apple-collection-controller.js`
Później w przeglądarce w pasku adresu wpisujemy: `localhost` i powinna się wyświetlić strona główna

### node.js "Cannot find module" <br/>
Przykład: w pliku apple-collection-controller.js na samej górze znajduje się linia:<br/>
`const mysql = require('mysql');`<br/>
Oznacza to, że chcemy skorzystać z zewnętrzenj biblioteki 'mysql', którą najpierw trzeba zainstalować. Jeżeli nie będzie zainstalowana, podczas uruchamiania programu pojawi się mniej więcej taki błąd: <br/>
`"Cannot find module mysql"` <br/>
Wtedy wpisujemy w konsolę: `npm install mysql` <br/>
npm - "node package manager" - program instalowany razem z nodem do zarządzania zewnętrznymi bibliotekami.