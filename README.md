# ArtSwap

Marketplace NFT stworzony jako praca inżynierska. Użytkownik tworzy kolekcje i tokeny NFT, a następnie wymienia je za kryptowalutę trzymaną w portfelu MetaMask. Transakcje obsługuje własny smart kontrakt uruchamiany na lokalnym blockchainie.

> Projekt studencki przeznaczony do uruchamiania lokalnie. Nie jest gotowy do użycia produkcyjnego.

## Funkcje

- rejestracja i logowanie e-mailem i hasłem oraz przez Google i GitHub
- połączenie konta z portfelem MetaMask
- tworzenie, edycja i usuwanie kolekcji oraz tokenów NFT
- zakup NFT i historia transakcji tokenu z wykresem
- profil użytkownika ze zdjęciem profilowym i tłem
- wyszukiwanie z filtrami i doładowywanie list podczas przewijania
- licznik wyświetleń i wolumen sprzedaży kolekcji
- przechowywanie grafik na Google Drive

## Technologie

| Warstwa | Technologie |
|---|---|
| Frontend | React 18, TypeScript, Vite, Zustand, Bootstrap, ethers.js, Chart.js |
| Backend | PHP 8, Symfony 6, Doctrine ORM, JWT (LexikJWTAuthenticationBundle) |
| Blockchain | Solidity 0.8.27, Hardhat, OpenZeppelin (ERC721), Ganache, MetaMask |
| Baza danych | MariaDB 10.9 |
| Środowisko | Docker Compose, Apache, phpMyAdmin |

## Struktura

```
React/      aplikacja frontendowa
Symfony/    API
Solidity/   smart kontrakt, testy i skrypt wdrożeniowy
docker/     konfiguracja kontenerów
```

## Smart kontrakt

Kontrakt [`MyNFT.sol`](Solidity/contracts/MyNFT.sol) rozszerza `ERC721URIStorage`.

| Funkcja | Działanie |
|---|---|
| `createNFT` | tworzy token z danymi i ceną |
| `editNFT` | zmienia dane i cenę tokenu |
| `deleteNFT` | usuwa token |
| `buyNFT` | przenosi własność i przekazuje zapłatę sprzedającemu |
| `getNftHistory` | zwraca historię zakupów tokenu |

## Uruchomienie

### Wymagania

- Docker z Docker Compose
- Node.js 20.19 lub nowszy
- [Ganache](https://archive.trufflesuite.com/ganache/) nasłuchujący na porcie `7545`
- rozszerzenie MetaMask w przeglądarce
- własne dane dostępowe Google (OAuth i konto usługi z dostępem do Google Drive) oraz aplikacja OAuth GitHub

### 1. Konfiguracja

Skopiuj pliki przykładowe:

```bash
cp docker/.env.example docker/.env
cp Symfony/.env.dist Symfony/.env.local
```

- w [`docker/.env`](docker/.env.example) ustaw `MYSQL_PASSWORD` i `MYSQL_ROOT_PASSWORD`,
- w [`Symfony/.env.local`](Symfony/.env.dist) uzupełnij puste pola: `APP_SECRET`, `JWT_PASSPHRASE` i dane Google.

Utwórz plik `React/.env`:

```env
VITE_API_URL=http://localhost:1000/api/
VITE_SITE_URL=http://localhost:5173
VITE_GOOGLE_CLIENT_ID=
VITE_GITHUB_CLIENT_ID=
```

Dodatkowo:

- klucz konta usługi Google zapisz w `Symfony/google/` i ustaw jego nazwę w [`UploadImageService.php`](Symfony/src/Service/UploadImageService.php),
- identyfikator i sekret aplikacji GitHub ustaw dla logowania w [`AuthenticationController.php`](Symfony/src/Controller/AuthenticationController.php).

Plików z hasłami i kluczami nie dodawaj do repozytorium.

### 2. Kontenery i backend

```bash
cd docker
docker compose up -d --build
docker exec artswap-server composer install
docker exec artswap-server php bin/console lexik:jwt:generate-keypair
docker exec artswap-server php bin/console doctrine:migrations:migrate
```

### 3. Smart kontrakt

Przy uruchomionym Ganache:

```bash
cd Solidity
npm install
npx hardhat compile
npx hardhat run scripts/deploy.ts --network ganache
```

Następnie:

1. Wypisany adres kontraktu wstaw jako `CONTRACT_ADDRESS` w [`contractConnector.tsx`](React/src/utils/Contract/contractConnector.tsx).
2. Po zmianach w kontrakcie skopiuj `Solidity/artifacts/contracts/MyNFT.sol/MyNFT.json` do `React/src/contractABI/MyNFT.json`.

### 4. MetaMask

Dodaj sieć z adresem RPC `http://127.0.0.1:7545` (identyfikator łańcucha pokazuje Ganache, zwykle `1337`) i zaimportuj jedno z testowych kont Ganache.

### Adresy

| Usługa | Adres |
|---|---|
| Aplikacja | http://localhost:5173 |
| API | http://localhost:1000/api/ |
| phpMyAdmin | http://localhost:1010 |
| MariaDB | `localhost:1020` |

## Testy kontraktu

```bash
cd Solidity
npx hardhat test
```

## Znane ograniczenia

- `editNFT` i `deleteNFT` sprawdzają adres przekazany w parametrze zamiast `msg.sender`.
- `buyNFT` nie weryfikuje, czy `msg.value` pokrywa cenę tokenu.
- Endpointy API nie wymagają obecnie tokenu JWT.
- Adres kontraktu i adres węzła są wpisane na stałe w kodzie frontendu.
