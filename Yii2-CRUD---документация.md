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

## Подготавливаем проект
Установите пример CRUD-а из этого пакета [execut/yii2-books](https://github.com/execut/yii2-books). С помощью него мы увидем все преимущества использования Yii2 CRUD без траты времени на такие подробности вроде миграции базы данных и разворачивания инфраструктуры модуля книг. Далее я укажу шаги, которые необходимо повторить при создании нового CRUD-а с оглядкой на указанный пример.

## Создаём модуль
Необходимо создать модуль книг для наших будущих CRUD-ов [execut\books\Module](https://github.com/execut/yii2-books/blob/master/Module.php). Чтобы Yii2 CRUD знал какая роль является администратором, в нём нужно реализовать интерфейс [execut\crud\bootstrap\Module](https://github.com/execut/yii2-crud/blob/master/bootstrap/Module.php):
```php
namespace execut\books;
class Module extends \yii\base\Module implements \execut\crud\bootstrap\Module
{
    public function getAdminRole() {
        return 'books_admin';
    }
}
```

## Создаём модели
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

Или другие модели в более компактном и функциональном варианте с использованием [yii2-crud-fields](https://github.com/execut/yii2-crud-fields):
* [execut\books\models\Book](https://github.com/execut/yii2-books/blob/master/models/Book.php)
* [execut\books\models\Author](https://github.com/execut/yii2-books/blob/master/models/Author.php)
* [execut\books\models\AuthorVsBook](https://github.com/execut/yii2-books/blob/master/models/AuthorVsBook.php)

## Создаём контроллер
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

Тоже самое повторяем и с моделью авторов в контроллере [execut\books\controllers\AuthorsController](https://github.com/execut/yii2-books/blob/master/controllers/AuthorsController.php)

## Настраиваем навигацию
Чтобы Yii2 CRUD автоматически настраивал вашу навигацию, можно использовать [execut/yii2-navigation](https://github.com/execut/yii2-navigation).

Пишем пускатель навигации для наших моделей [execut\books\bootstrap\backend\Bootstrapper](https://github.com/execut/yii2-books/blob/master/bootstrap/backend/Bootstrapper.php):
```php
namespace execut\books\bootstrap\backend;
use execut\crud\navigation\Configurator;
use execut\navigation\Component;
use execut\books\models\Book;
use execut\books\models\Author;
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

        $navigation->addConfigurator([
            'class' => Configurator::class,
            'module' => 'books',
            'moduleName' => 'СRUD fields examples',
            'modelName' => 'Authors',
            'controller' => 'authors',
        ]);
        //...
    }
}
```

И подключаем его в пускателе модуля [execut\books\bootstrap\Backend](https://github.com/execut/yii2-books/blob/master/bootstrap/Backend.php):
```php
namespace execut\books\bootstrap;
use execut\crud\bootstrap\Bootstrapper;
class Backend extends \execut\crud\bootstrap\Backend
{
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

После этого в админке должно появиться меню с разделом:

![Меню раздела](https://raw.githubusercontent.com/execut/yii2-crud/master/docs/i/books-menu.jpg)

И сам CRUD:

![Список раздела](https://raw.githubusercontent.com/execut/yii2-crud/master/docs/i/books-list.jpg)