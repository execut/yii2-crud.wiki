В качестве примера рассмотрим процесс создания CRUD-а книг и их авторов. Такой CRUD для сравнения уже реализованн в нативном виде в данном пакете [execut/yii2-crud-native](https://github.com/execut/yii2-crud-native) и с использованием Yii2 CRUD в этом [execut/yii2-books](https://github.com/execut/yii2-books) и в дальнейшем будут идти ссылки на готовые результаты в нём.

Функционал, реализованный в нативном CRUD-е раcсписан на [этой странице](https://github.com/execut/yii2-books-native/wiki/Реализованный-функционал). С помощью Yii2 CRUD мы можем автоматизировать создание следующих блоков:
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

За счёт этого предлагаемый инструмент сократит время разработки CRUD-ов и повысит её эффективность.

## 1. Создаём модуль
Чтобы Yii2 CRUD знал какая роль является администратором, необходимо в модуле реализовать интерфейс (execut\crud\bootstrap\Module)[https://github.com/execut/yii2-crud/blob/master/bootstrap/Module.php]:
```php
<?php
namespace execut\books;
class Module extends \yii\base\Module implements \execut\crud\bootstrap\Module
{
    public function getAdminRole() {
        return 'books_admin';
    }
}
```

## 2. Создаём контроллер
Создаём контроллер [execut\books\controllers\BooksController](https://github.com/execut/yii2-books/blob/master/controllers/BooksController.php) с одним небольшим методом actions(), который объявляет все необходимые действия автоматически:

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

## 3. Настраиваем навигацию
Вы можете подключить к своему проекту ещё один компонент [execut/yii2-navigation](https://github.com/execut/yii2-navigation).
Как его установить и настроить вы можете прочитать в его [документации](https://github.com/execut/yii2-navigation).

```php
    /**
     * @var Component $navigation
     */
    $navigation = $app->navigation;
    $navigation->addConfigurator([
        'class' => \execut\crud\navigation\Configurator::class,
        'module' => 'users',
        'moduleName' => 'Users',
        'modelName' => \execut\users\models\User::MODEL_NAME,
        'controller' => $model . 's',
    ]);

