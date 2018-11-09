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
Później w przeglądarce w pasku adresu wpisujesz: `localhost` i powinna się wyświetlić strona główna

### Problemy z node <br/>
Przykład:<br/>
W pliku apple-collection-controller.js na samej górze znajduje się linia:<br/>
`const mysql = require('mysql');`<br/>
Oznacza to, że chcemy skorzystać z zewnętrzenj biblioteki 'mysql', którą najpierw trzeba zainstalować. Jeżeli nie będzie zainstalowana, podczas uruchamiania programu pojawi się błąd: <br/>
`"Cannot find module mysql"` <br/>
Wtedy musisz wpisać w konsolę: `npm install mysql`
npm to node pachage manager - program instalowany razem z nodem do zarządzania zewnętrznymi bibliotekami.