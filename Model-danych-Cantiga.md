W tym dokumencie opisane są podstawy pracy z modelem danych w aplikacji Cantiga. Dane składowane są w zwykłej, relacyjnej bazie danych, z którą komunikujemy się za pośrednictwem biblioteki Doctrine DBAL, będącej nakładką na standardowy interfejs bazodanowy PDO dostępny w PHP.

Aby uzyskać dostęp do danych z kodu aplikacji, musimy skorzystać z warstwy logiki biznesowej mającej postać obiektów encji oraz towarzyszących im repozytoriów. Do mapowania obiektowo-relacyjnego nie jest wykorzystywana żadna zewnętrzna biblioteka, ale ręcznie napisany kod. Cantiga udostępnia proste API oraz kilka konwencji, które ułatwiają to zadanie. Są one opisane właśnie w tym dokumencie.

# Encje i repozytoria

Encja to obiekt, który reprezentuje COŚ; jakiś byt, którym zarządzamy. Może to być użytkownik, projekt bądź grupa w ramach projektu. W encji mamy dostęp zarówno do danych tego obiektu, jak i do metod umożliwiających zmianę jego stanu. Encja poza dowiązaniami do innych encji nie posiada żadnych referencji do usług frameworka. Jeżeli jakaś metoda encji wymaga obecności konkretnej usługi do wykonania zadania, musimy podać ją jako argument. Testowaliśmy rozwiązanie ze wstrzykiwaniem usług do encji w prototypie systemu Cantiga i jednoznacznie możemy stwierdzić, że było z tego więcej problemów niż pożytku.

Repozytorium to klasa usługi, która zarządza zbiorem encji danego typu z jakiejś perspektywy. To właśnie za pomocą repozytorium możemy zmaterializować jakiś wiersz z bazy do postaci encji, a także zapisać stan encji z powrotem do bazy. Repozytorium ma dostęp do usług frameworka takich, jak połączenie z bazą danych czy system transakcji, dlatego wszelkie trwałe zmiany stanu muszą być zawsze realizowane w kontekście repozytorium.

Dopuszczalne jest istnienie kilku repozytoriów dla tego samego typu encji. Dzięki temu możemy patrzeć na encję z różnych perspektyw i sprawić, by np. w jednym kontekście przy okazji jakiejś operacji była wykonywana dodatkowa operacja, a w innym nie. Niekiedy może też zaistnieć potrzeba odwołania się do jakiejś encji w repozytorium innym niż macierzyste tylko dla potrzeb jednej operacji. W tym celu większość kodu związanego z komunikacją z bazą zapisana jest w metodach encji tak, by można je było łatwo wykorzystać w różnych miejscach. Są to metody dwojakiego rodzaju:

* `MyEntity::fetchXYZ()` - pozwalają zmaterializować jakiś wiersz z bazy do postaci encji zgodnie z jakimiś kryteriami,
* `$entity->insert()` - metody operujące na konkretnej (istniejącej) encji.

Wszystkie te metody mają kilka cech wspólnych:

* ich pierwszym argumentem jest obiekt klasy `Doctrine\DBAL\Connection`,
* zakładają, że transakcja jest aktywna,
* mogą w pewnych określonych sytuacjach skorzystać z niektórych usług frameworka (np. translatora albo usługi czasu), ale zasadniczo nie zajmują się np. wysyłaniem zdarzeń do systemu,
* metody `fetchXYZ()` zwracają **FALSE** w przypadku nieznalezienia wiersza.

Innymi słowy, encja ma się dobrze komunikować z bazą i nic więcej, a wszelkie dodatki, jak wysłanie zdarzenia do Event Dispatchera robimy w repozytorium.

# Encja - budowa

Każda encja powinna implementować interfejs `IdentifiableInterface` dodający do niej metodę `getId()`, oraz posiadać statyczną metodę `fromArray($array, $prefix = '')` wstawiającą dane z tablicy do pól obiektu. W najprostszym wariancie te metody wyglądają następująco:

    class MyEntity implements IdentifiableInterface
    {
        private $id;
 
        public static function fromArray($array, $prefix = '')
        {
            $item = new MyEntity;
            DataMappers::fromArray($item, $array, $prefix);
            return $item;
        }

        public function getId()
        {
            return $this->id;
        }

        public function setId($id)
        {
            DataMappers::noOverwritingId($this->id);
            $this->id = $id;
            return $this;
        }
    }

Do budowania encji mamy kilka użytecznych narzędzi zgromadzonych w klasie `DataMappers`. M.in. jest tam domyślna metoda `fromArray()`, która na podstawie dostępnych getterów i setterów wypełnia obiekt danymi z podanej tablicy. Jeżeli w jednym zapytaniu pobraliśmy dane dla więcej niż jednej encji, możemy łatwo zbudować dwie encje pod warunkiem, że klucze dla jednej z nich mają w tablicy dodatkowy prefiks. Podając ten prefiks jako drugi argument do metody `fromArray()`, możemy je w sposób jednoznaczny wyciągnąć.

Kolejna grupa użytecznych interfejsów to `InsertableEntityInterface`, `EditableEntityInterface` oraz `RemovableEntityInterface`. Dodają one metody `insert()`, `update()` oraz `remove()`, z których każda posiada jeden argument: połączenie do bazy danych. W nich implementujemy operacje zapisywania danych w bazie. Przykładowa implementacja znajduje się poniżej:

    public function insert(Connection $conn)
    {
        $conn->insert(
            FooTables::MY_ENTITY_TBL,
            DataMappers::pick($this, ['name', 'type'])
        );
        return $this->id = $conn->lastInsertId();
    }

Objaśnienie:

* `FooTables::MY_ENTITY_TBL` - nazwy tabel zapisujemy w postaci stałych w klasie, która znajduje się w głównej przestrzeni nazw naszego bundle'a,
* `DataMappers::pick` - odwrotność `fromArray()` - zapisuje dane z obiektu do postaci tablicy. Drugim argumentem jest tablica z listą wszystkich pól, które chcemy wyciągnąć.

Interesującą rzeczą jest to, że operacja `pick()` może pracować z relacjami. W bazie danych relacja reprezentowana jest przez kolumnę o nazwie w stylu `costamId`, w której jest ID innego wiersza. Tymczasem w encji odpowiadać jej będzie pole `$costam` oraz metody `getCostam()` i `setCostam()`. Możemy utworzyć w encji statyczną publiczną metodę `getRelationships()` i zwrócić w niej nazwy wszystkich pól będących relacjami:

    public static function getRelationships()
    {
        return ['project', 'category', 'entity'];
    }

Działa to następująco: gdy metoda `pick()` napotyka na pole wymienione na liście powyżej, traktuje je jako obiekt encji implementującej interfejs `IdentifiableInterface` i wywołuje jego metodę `getId()`, aby pobrać ID. Jednocześnie aby uzyskać prawidłową nazwę kolumny, do nazwy pola dokleja przyrostek *Id*.

# Repozytorium - budowa

# QueryBuilder

# Dodatkowe interfejsy