# Wymagania

* PHP 5.6,
* Baza danych MySQL bądź MariaDB,
* Serwer poczty lub (do celów rozwoju) program Mailcatcher,
* Git

# Instalacja

Zaczynamy od ściągnięcia projektu do siebie:

    # mkdir cantiga-app
    # cd cantiga-app
    # git clone https://github.com/zyxist/cantiga.git .
    # git submodules init
    # git submodules update

Następnie tworzymy pustą bazę danych i wgrywamy do niej po kolei pliki z katalogu `db/schema` zgodnie z numerami. Na końcu wgrywamy plik `db/fixtures/initial.sql` Przy okazji możemy zmienić login pierwszemu użytkownikowi w tabeli `cantiga_users`.

Ostatnim krokiem jest edycja pliku plików. Tworzymy nowy plik `app/config/parameters.yml` i **kopiujemy** do niego zawartość pliku `app/config/parameters.yml.dist`. Wyjaśnienie opcji:

* `database_host` - host, na jakim pracuje baza danych,
* `database_port` - port bazy danych (zostaw wartość null dla domyślnego),
* `database_name` - nazwa bazy danych,
* `database_user` - użytkownik bazy danych,
* `database_password` - hasło do bazy danych,

Opcje zaczynające się od *mailer* definiują ustawienia serwera pocztowego. Jeśli instalujesz system na produkcyjnym serwerze, należy też tutaj podać ustawienia produkcyjnego konta, które ma być używane do wysyłania e-maili. Jeżeli do celów testowych chcemy skorzystać z programu Mailcatcher, możemy użyć poniższych ustawień:

    mailer_transport: smtp
    mailer_host: 127.0.0.1
    mailer_port: 1025
    mailer_user: null
    mailer_password: null

Pozostałe opcje:

* `secret` - zwiększa entropię w systemach bezpieczeństwa; w praktyce używany do generowania tokenów CSRF,
* `locale` - domyślny język,
* `defaultTimezone` - nazwa domyślnej strefy czasowej, w konwencji `Państwo/Miasto`,
* `sourceMail` - adres nadawcy dodawany do wysyłanych wiadomości e-mail,
* `recaptcha_siteKey` oraz `recaptcha_secretKey` - integracja z ReCaptcha.

Tworzymy plik `app/Branding.php` i kopiujemy do niego zawartość pliku `app/Branding.example.php`. Tutaj możemy spersonalizować naszą aplikację, nadać jej własną nazwę, logo itd.

To wszystko. Możemy teraz uruchomić aplikację poleceniem:

    # php app/console server:run

Aplikacja wstanie pod adresem http://localhost:8000/