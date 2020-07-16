В качестве примера рассмотрим процесс создания CRUD-а книг и их авторов. Такой CRUD для сравнения уже реализован в нативном виде в данном пакете [execut/yii2-crud-native](https://github.com/execut/yii2-crud-native), а с использованием Yii2 CRUD в этом [execut/yii2-books](https://github.com/execut/yii2-books). Все примеры в дальнейшем будут ссылаться на них.

Список реализованного в нативном CRUD-е функционала описан на [этой странице](https://github.com/execut/yii2-books-native/wiki/Реализованный-функционал). С помощью Yii2 CRUD мы можем автоматизировать создание следующих блоков из этого списка:
* Навигация CRUD
* Контроллер CRUD
    * Вывод списка
        * Действие для вывода списка записей
           * Загрузка параметров фильтрации
           * Задание в модели правил валидации для сценария search путём объявления ```Book::rules()```
           * Валидация модели по сценарию grid
           * Вывод представления 
        * Представление для вывода списка записей
           * Вывод кнопки добавления новой записи
           * Вывод списка записей через виджет [kartik-v/yii2-dynagrid](https://github.com/kartik-v/yii2-dynagrid)
    * Создание или редактирование записей
        * Действие для создания или редактирования записей
            * Если это не новая запись, то поиск активной модели
            * Если новая, то создание
            * Задание сценария edit
            * Загрузка данных модели из запроса
            * Валидация данных модели
            * Сохранение модели
            * Вывод ошибок
        * Представление для вывода формы редактирования активной записи
            * Вывод формы редактирования
    * Действие для удаления записей

За счёт этого предлагаемый инструмент в разы сократит время разработки CRUD-ов без копи-паста\генераторов и тем самым повысит её эффективность.

## 1. Создаём БД

Перед началом создания CRUD у вас должно быть развёрнуто и настроено приложение Yii, а в нём установлен пакет [https://github.com/execut/yii2-crud](execut/yii2-crud).

Наш CRUD будет располагаться в vendor/execut/books. Там создаём миграции в папке ```migrations```. Для книг это [execut\books\migrations\m200708_105338_addBooksTable](https://github.com/execut/yii2-books-native/blob/master/migrations/m200708_105338_addBooksTable.php):
```php
use yii\db\Migration;
class m200708_105338_addBooksTable extends Migration
{
    // Use safeUp/safeDown to run migration code within a transaction
    public function safeUp()
    {
        $this->createTable('example_books', [
            'id' => $this->primaryKey()->notNull(),
            'name' => $this->string()->notNull(),
        ]);
    }

    public function safeDown()
    {
        $this->dropTable('example_books');
    }
}
```

 и их авторов [execut\books\migrations\m200713_112615_addAuthorsTable](https://github.com/execut/yii2-books-native/blob/master/migrations/m200713_112615_addAuthorsTable.php).
```php
class m200713_112615_addAuthorsTable extends \yii\db\Migration
{
    // Use safeUp/safeDown to run migration code within a transaction
    public function safeUp()
    {
        $this->createTable('example_authors', [
            'id' => $this->primaryKey(),
            'surname' => $this->string()->notNull(),
            'name' => $this->string()->notNull(),
            'short_description' => $this->text(),
            'biography' => $this->text(),
            'birthday' => $this->date(),
            'popularity' => $this->integer()->unsigned(),
            'email' => $this->string(),
            'image' => $this->binary(),
            'image_211' => $this->binary(),
            'image_name' => $this->string(),
            'image_extension' => $this->string(),
            'image_md5' => $this->string(64),
            'image_mime_type' => $this->string(),
            'main_book_id' => $this->integer()->unsigned(),
            'created' => $this->dateTime()->notNull()->defaultExpression('now()'),
            'updated' => $this->dateTime(),
        ]);
        $this->createTable('example_authors_vs_books', [
            'id' => $this->primaryKey(),
            'example_author_id' => $this->integer()->notNull(),
            'example_book_id' => $this->integer()->notNull(),
        ]);
        $this->addForeignKey('example_authors_vs_books_example_author_id_fk', 'example_authors_vs_books', 'example_author_id', 'example_authors', 'id');
        $this->addForeignKey('example_authors_vs_books_example_book_id_fk', 'example_authors_vs_books', 'example_book_id', 'example_books', 'id');
    }

    public function safeDown()
    {
        $this->dropTable('example_authors_vs_books');
        $this->dropTable('example_authors');
    }
}
```

Даный код можно в разы сократить, используя пакет [execut/yii2-migration](https://github.com/execut/yii2-migration). В качестве примера там приведён именно наш случай книг и их авторов. Обратитесь к его документации, чтобы узнать как это сделать. Применяем миграции:
```php
./yii migrate/up --migrationPath=vendor/execut/books/migrations --interactive=0
```

## 2. Создаём модуль
Необходимо создать модуль нашего будущего CRUD [execut\books\Module](https://github.com/execut/yii2-books/blob/master/Module.php). Чтобы Yii2 CRUD знал какая роль является администратором, в нём нужно реализовать интерфейс [execut\crud\bootstrap\Module](https://github.com/execut/yii2-crud/blob/master/bootstrap/Module.php):
```php
namespace execut\books;
class Module extends \yii\base\Module implements \execut\crud\bootstrap\Module
{
    public function getAdminRole() {
        return 'books_admin';
    }
}
```

## 3. Создаём модели
Необходимо создать 3 модели для управления книгами, авторами и связями между ними. В моделях, для которых нужен CRUD, для книг и авторов необходимо объявить 6 методов для успешной работы CRUD:
```php
    // Название таблицы в БД
    public static function tableName();
    // DataProvider для вывода списка
    public function search();
    // Правила валидации атрибутов
    public function rules();
    // Настройки колонок GridView
    public function getGridColumns();
    // Настройки атрибутов DetailView
    public function getFormFields();
    // Подписи атрибутов
    public function attributeLabels();
```
Можно взять готовые версии для этих моделей в нативной версии. Прежде чем использовать, замените пространство имён booksNative на books:
* [execut\booksNative\models\Book](https://github.com/execut/yii2-books-native/blob/master/models/Book.php)
* [execut\booksNative\models\Author](https://github.com/execut/yii2-books-native/blob/master/models/Author.php)
* [execut\booksNative\models\AuthorVsBook](https://github.com/execut/yii2-books-native/blob/master/models/AuthorVsBook.php)

Или другие модели в более компактном и функциональном [yii2-crud-fields](https://github.com/execut/yii2-crud-fields) варианте:
* [execut\books\models\Book](https://github.com/execut/yii2-books/blob/master/models/Book.php)
* [execut\books\models\Author](https://github.com/execut/yii2-books/blob/master/models/Author.php)
* [execut\books\models\AuthorVsBook](https://github.com/execut/yii2-books/blob/master/models/AuthorVsBook.php)

## 4. Создаём контроллер
Создадим контроллер [execut\books\controllers\BooksController](https://github.com/execut/yii2-books/blob/master/controllers/BooksController.php) с одним небольшим методом actions(), который объявляет все необходимые действия автоматически:

```php
namespace execut\books\controllers;

use execut\books\models\Book;
use execut\crud\params\Crud;
use yii\web\Controller;
class BooksController extends Controller
{
    /** ... */

    public function actions()
    {
        $crud = new Crud([
            'modelClass' => Book::class,
            'modelName' => Book::MODEL_NAME,
        ]);
        return $crud->actions();
    }
}
```

Если сравнить с нативным способом реализации данного контроллера [execut\booksNative\controllers\BooksController](https://github.com/execut/yii2-books-native/blob/master/controllers/BooksController.php), то мы видим, что новый [execut\books\controllers\BooksController](https://github.com/execut/yii2-books/blob/master/controllers/BooksController.php) имеет следующие преимущества:
1. Не нужно объявлять дейcтсвия index, update и delete, они сформировались автоматически
1. Не нужно писать никакого функционала действий по работе с моделью (index, update, delete), всё инкапсулировано в действиях компонента [execut/yii2-actions](https://github.com/execut/yii2-actions)
1. Нет представлений index и update, все обявлено автоматически и инкапсулировано с помощью [execut/yii2-actions](https://github.com/execut/yii2-actions)
1. Нет необходимости формировать по всем интефейсам подписи-названия модели, они рассчитываются автоматически

Теперь нашим CRUD-ом уже можно пользоваться, подключив модуль в конфиге приложения:
```php
return [
    'modules' => [
        'books' => [
            'class' => \execut\books\Module::class,
        ]
    ]
];
```

## 5. Настраиваем навигацию
Если вы хотите, чтобы Yii2 CRUD автоматически настраивал вашу навигацию, то для этого подключите к своему проекту [execut/yii2-navigation](https://github.com/execut/yii2-navigation) и настройте его.

Пишем пускатель навигации для нашей модели [execut\books\bootstrap\backend\Bootstrapper](https://github.com/execut/yii2-books/blob/master/bootstrap/backend/Bootstrapper.php):
```php
<?php
namespace execut\books\bootstrap\backend;
use execut\crud\navigation\Configurator;
use execut\navigation\Component;
use execut\books\models\Book;
//...
class Bootstrapper implements \execut\crud\bootstrap\Bootstrapper
{
    public function bootstrapForAdmin(Component $navigation)
    {
        //...
        $navigation->addConfigurator([
            'class' => Configurator::class,
            'module' => 'books',
            'moduleName' => 'Books CRUD examples',
            'modelName' => Book::MODEL_NAME,
            'controller' => 'books',
        ]);
        //...
    }
}
```
## 5. Делаем пускатель модуля
Чтобы модуль успешно открывался и срабатывали его переводы, нам необходимо сделать его запуск с помощью класса:
```php
<?php
namespace execut\books\bootstrap;
use execut\books\Module;
use execut\yii\Bootstrap;
class Common extends Bootstrap
{
    protected $isBootstrapI18n = true;
    protected $_defaultDepends = [
        'modules' => [
            'books' => [
                'class' => Module::class,
            ]
        ]
    ];
}
```

Заметим, что здесь используется класс [\execut\yii\Bootstrap](https://github.com/execut/yii2-base/blob/master/Bootstrap.php). Он позволяет автоматически настроить переводы модуля, хранящиеся в папке модуля messages и подключить к приложению модуль под идентификатором books. Все подбробности о классе читайте в его пакете [execut/yii-base](https://github.com/execut/yii2-base).

Пишем пускатель для бэкенда, где подключаем написанный нами пускатель навигации и основного модуля:
```php
<?php
namespace execut\books\bootstrap;
use execut\crud\bootstrap\Bootstrapper;
class Backend extends \execut\crud\bootstrap\Backend
{
    public $moduleId = 'books';
    protected $_defaultDepends = [
        'bootstrap' => [
            'booksCommon' => [
                'class' => Common::class,
            ]
        ]
    ];

    /**
     * @return Bootstrapper
     */
    public function getBootstrapper(): Bootstrapper
    {
        if ($this->bootstrapper === null) {
            $this->bootstrapper = new \execut\books\bootstrap\backend\Bootstrapper;
        }

        return $this->bootstrapper;
    }
}
```

## 6. Запускаем приложение
Добавляем пускатель в конфигурацию бэкенд приложения и CRUD после этого должен успешно заработать по адресу /books:
```php
return [
    'bootstrap' => [
        'books' => [
             'class' => \execut\books\bootstrap\Backend::class,
        ]
    ]
];
```

После этого в админке должно появиться меню с разделом:

![Меню раздела](https://raw.githubusercontent.com/execut/yii2-crud/master/docs/i/books-menu.jpg)

И сам CRUD:

![Список раздела](https://raw.githubusercontent.com/execut/yii2-crud/master/docs/i/books-list.jpg)