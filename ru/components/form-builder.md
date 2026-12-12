# FormBuilder

- [Основы](#basics)
- [Основные методы](#basic-methods)
  - [Поля](#fields)
  - [Имя формы](#form-name)
  - [Заполнение полей](#fill-fields)
  - [Приведение к типу](#type-cast)
  - [Кнопки](#buttons)
- [Настройка атрибутов](#attributes)
- [Асинхронный режим](#asynchronous-mode)
  - [Вызов методов](#calling-methods)
  - [Реактивность](#reactive)
  - [Значения полей](#fields-values)
  - [Селекторы](#selectors)
- [Валидация](#validation)
  - [Отображение ошибок валидации](#displaying-validation-errors)
  - [Отключение Toast с ошибками](#disabling-toasts)
  - [Прекогнитивная валидация](#precognitive)
  - [Несколько форм одновременно](#multiple-forms)
- [Применение](#apply)
- [Отправка событий](#dispatch-events)

---

<a name="basics"></a>
## Основы

Поля и компоненты в `FormBuilder` используются внутри форм, которые обрабатываются `FormBuilder`.
Благодаря `FormBuilder` поля отображаются и заполняются данными.
`FormBuilder` используется на странице редактирования, а также для полей отношений, таких как `HasOne`.
Вы также можете использовать `FormBuilder` на своих собственных страницах, в модальных окнах или даже за пределами **MoonShine**.

```php
make(
  string $action = '',
  FormMethod $method = FormMethod::POST,
  FieldsContract|iterable $fields = [],
  mixed $values = [],
)
```

- `action` - обработчик,
- `method` - тип запроса,
- `fields` - поля и компоненты,
- `values` - значения полей.

~~~tabs
tab: Class
```php
FormBuilder::make(
    action:'/crud/update',
    method: FormMethod::POST,
    fields: [
        Hidden::make('_method')->setValue('put'),
        Text::make('Text')
    ],
    values: ['text' => 'Value']
)

// or

FormBuilder::make()
    ->action('/crud/update')
    ->method(FormMethod::POST)
    ->fields([
        Hidden::make('_method')->setValue('put'),
        Text::make('Text')
    ])
    ->fill(['text' => 'Value'])
```
tab: Blade
```blade
<x-moonshine::form
name="crud-form"
:errors="$errors"
precognitive
>
    <x-moonshine::form.input
        name="title"
        placeholder="Title"
        value=""
    />
    <x-slot:buttons>
        <x-moonshine::form.button type="reset">Cancel</x-moonshine::form.button>
        <x-moonshine::form.button class="btn-primary">Submit</x-moonshine::form.button>
    </x-slot:buttons>
</x-moonshine::form>
```
~~~

@preview('form-builder')

<a name="basic-methods"></a>
## Основные методы

<a name="fields"></a>
### Поля

Метод `fields()` для объявления полей формы и компонентов:

```php
fields(FieldsContract|Closure|iterable $fields)
```

```php
FormBuilder::make('/crud/update')
    ->fields([
        Heading::make('Title'),
        Text::make('Text'),
    ])
```

<a name="form-name"></a>
### Имя формы

Метод `name()` позволяет установить уникальное имя для формы, через которое можно вызывать события.

```php
FormBuilder::make('/crud/update')
    ->name('main-form')
```

<a name="fill-fields"></a>
### Заполнение полей

Метод `fill()` для заполнения полей значениями:

```php
fill(mixed $values = [])
```

```php
FormBuilder::make('/crud/update')
    ->fields([
        Heading::make('Title'),
        Text::make('Text'),
    ])
    ->fill(['text' => 'value'])
```

<a name="casting"></a>
### Приведение типов

Метод `cast()` для приведения значений формы к определенному типу.
Поскольку по умолчанию поля работают с примитивными типами.

```php
cast(DataCasterContract $cast)
```

```php
// torchlight! {"summaryCollapsedIndicator": "namespaces"}
// [tl! collapse:1]
use MoonShine\Laravel\TypeCasts\ModelCaster;

FormBuilder::make('/crud/update')
    ->fields([
        Heading::make('Title'),
        Text::make('Text'),
    ])
    ->values(
        ['text' => 'value'],
    )
    ->cast(new ModelCaster(User::class))
```

В этом примере мы приводим данные к формату модели `User`, используя `ModelCaster`.

> [!NOTE]
> Для более подробной информации обратитесь к разделу [TypeCasts](/docs/{{version}}/advanced/type-casts).

<a name="fill-cast"></a>
#### Заполнение и приведение к типу

Метод `fillCast()` позволяет привести данные к определенному типу и сразу заполнить их значениями.

```php
fillCast(
    mixed $values,
    DataCasterContract $cast
)
```

```php
// torchlight! {"summaryCollapsedIndicator": "namespaces"}
// [tl! collapse:1]
use MoonShine\Laravel\TypeCasts\ModelCaster;

FormBuilder::make('/crud/update')
    ->fields([
        Heading::make('Title'),
        Text::make('Text'),
    ])
    ->fillCast(
        ['text' => 'value'],
        new ModelCaster(User::class)
    )
```

или

```php
// torchlight! {"summaryCollapsedIndicator": "namespaces"}
// [tl! collapse:1]
use MoonShine\Laravel\TypeCasts\ModelCaster;

FormBuilder::make('/crud/update')
    ->fields([
        Heading::make('Title'),
        Text::make('Text'),
    ])
    ->fillCast(
        User::query()->first(),
        new ModelCaster(User::class)
    )
```

<a name="buttons"></a>
### Кнопки

Кнопки формы можно модифицировать и добавлять.

Для настройки кнопки "submit" используйте метод `submit()`.

```php
submit(
    string $label,
    array $attributes = []
)
```

- `label` - название кнопки,
- `attributes` - дополнительные атрибуты.

```php
FormBuilder::make('/crud/update')
    ->submit(
        label: 'Click me',
        attributes: ['class' => 'btn-primary']
    )
```

Метод `hideSubmit()` позволяет скрыть кнопку "submit".

```php
FormBuilder::make('/crud/update')
    ->hideSubmit()
```

Для добавления новых кнопок на основе `ActionButton` используйте метод `buttons()`.

```php
buttons(iterable $buttons = [])
```

```php
FormBuilder::make('/crud/update')
    ->buttons([
        ActionButton::make('Delete', route('name.delete'))
    ])
```

<a name="attributes"></a>
## Настройка атрибутов

Вы можете установить любые html атрибуты для формы с помощью метода `customAttributes()`.

```php
FormBuilder::make()
    ->customAttributes(['class' => 'custom-form'])
```

<a name="asynchronous-mode"></a>
## Асинхронный режим

Если необходимо отправить форму асинхронно, используйте метод `async()`.

```php
async(
    Closure|string|null $url = null,
    string|array|null $events = null,
    ?AsyncCallback $callback = null,
)
```

- `url` - url запроса (по умолчанию запрос отправляется по url action),
- `events` - события, поднимаемые после успешного запроса,
- `callback` - js callback функция после получения ответа.

```php
FormBuilder::make('/crud/update')
    ->async()
```

После успешного запроса можно вызвать события, добавив параметр `events`.

```php
FormBuilder::make('/crud/update')
        ->name('main-form')
        ->async(events: [
            AlpineJs::event(JsEvent::TABLE_UPDATED, 'crud-table'),
            AlpineJs::event(JsEvent::FORM_RESET, 'main-form'),
        ])
```

Чтобы [заблокировать фрагмент](/docs/{{version}}/components/fragment#loading-indicator) на время отправки формы, добавьте `withFragmentLoader('post-count')` после `async()` или `asyncMethod()`.
Укажите имя фрагмента, у которого вызван метод `withLoader()`.

Список событий для `FormBuilder`:

- `JsEvent::FORM_SUBMIT` - submit формы,
- `JsEvent::FORM_RESET` - сброс значений формы по её имени,

> [!NOTE]
> Рецепт [При успешном запросе форма обновляет таблицу и сбрасывает значения](/docs/{{version}}/recipes/form-with-events).

> [!WARNING]
> Метод `async()` должен идти после метода `name()`!

<a name="calling-methods"></a>
### Вызов методов

Метод `asyncMethod()` позволяет указать имя метода в классе страницы или ресурса и вызвать его асинхронно
при отправке `FormBuilder` без необходимости создания дополнительных контроллеров.

```php
FormBuilder::make()
    ->asyncMethod('updateSomething')
```

Если метод возвращает файл для скачивания, вам необходимо добавить метод `download()`.

```php
FormBuilder::make()
    ->asyncMethod('zip')
    ->download()
```

Внутри метода доступен **DI**.

В целях безопасности будут доступны только методы, помеченные атрибутом `AsyncMethod`.

> [!WARNING]
> Атрибут `#[AsyncMethod]` разрешает HTTP-вызов метода, но не выполняет авторизацию ресурса, страницы или операции.
> Проверка прав внутри метода — ответственность разработчика: проверьте доступ к операции и выбранной записи до чтения или изменения данных.
> Включение `$withPolicy` не добавляет эти проверки в пользовательский метод автоматически.
> `canSee()` и скрытие кнопки не защищают URL метода от прямого вызова.

Примеры методов:

```php
// torchlight! {"summaryCollapsedIndicator": "namespaces"}
// [tl! collapse:1]
use MoonShine\Support\Attributes\AsyncMethod;

// С уведомлением
#[AsyncMethod]
public function updateSomething(CrudRequestContract $request, JsonResponse $response): JsonResponse
{
    // $request->getResource();
    // $request->getResource()->getItem();
    // $request->getPage();

    return $response->toast('My message', ToastType::SUCCESS);
}

// Редирект
#[AsyncMethod]
public function updateSomething(CrudRequestContract $request, JsonResponse $response): JsonResponse
{
    return $response->redirect('/');
}

// Редирект
#[AsyncMethod]
public function updateSomething(CrudRequestContract $request): RedirectResponse
{
    return back();
}

// Исключение
#[AsyncMethod]
public function updateSomething(CrudRequestContract $request): void
{
    throw new \Exception('My message');
}
```

<a name="reactive"></a>
### Реактивность

По умолчанию полям внутри формы доступна реактивность, но если форма находится вне ресурса,
тогда реактивность будет недоступна, так как форма не знает куда отправлять запросы.
В случае использования формы вне ресурсов вы можете указать реактивный URL самостоятельно.

```php
FormBuilder::make()
    ->reactiveUrl(
        fn(FormBuilder $form) => $form->getCore()->getRouter()->getEndpoints()->reactive($page, $resource, $extra)
    )
```

<a name="fields-values"></a>
### Значения полей

Если вы используете собственный controller обработчик, `asyncMethod` или обработчик ответа,
то с помощью `JsonResponse` у вас есть возможность заменить значения полей формы по селектору.

```php
public function formAction(): JsonResponse
{
    return JsonResponse::make()
        ->fieldsValues([
            '.title' => 'Hello',
        ]);
}

protected function components(): iterable
{
    return [
        FormBuilder::make()
            ->asyncMethod('formAction')
            ->fields([
                Text::make('Title')->class('title'),
            ]),
    ];
}
```

<a name="selectors"></a>
### Селекторы

Также вы можете заменить *HTML* области по селекторам через метод `asyncSelector`.

```php
public function formAction(): JsonResponse
{
  return JsonResponse::make()->html([
    '.some-class1' => time(),
    '.some-class2' => time(),
  ]);
}

protected function components(): iterable
{
    return [
        FormBuilder::make()
            ->asyncMethod('formAction')
            ->asyncSelector(['.some-class1','.some-class2'])
            ->fields([
                Div::make([])->class('some-class1'),
                Div::make([])->class('some-class2'),
            ]),
    ];
}
```

<a name="validation"></a>
## Валидация

<a name="displaying-validation-errors"></a>
### Отображение ошибок валидации

По умолчанию ошибки валидации отображаются в верхней части формы.

Метод `errorsAbove(bool $enable = true)` используется для управления отображением ошибок валидации в верхней части формы.
Он позволяет включить или отключить эту функцию.

```php
FormBuilder::make('/crud/update')
    ->errorsAbove(false)
```

<a name="disabling-toasts"></a>
### Отключение Toast с ошибками

Вы можете отключить уведомление (Toast) с ошибками валидации с помощью метода `withoutErrorToast()`.

```php
FormBuilder::make('/crud/update')
    ->withoutErrorToast()
```

<a name="precognitive"></a>
### Прекогнитивная валидация

Если необходимо сначала выполнить прекогнитивную валидацию, вам нужен метод `precognitive()`.

```php
FormBuilder::make('/crud/update')
    ->precognitive()
```

<a name="multiple-forms"></a>
### Несколько форм одновременно

Если у вас есть несколько форм на одной странице и они не в режиме "async", то вам также необходимо указать наименование для `errorBag` в `FormRequest` или в `Controller`.
Наименование `errorBag` должно совпадать с наименованием соответствующей формы.

[Подробнее о наименовании errorBag](https://laravel.com/docs/validation#named-error-bags).

```php
FormBuilder::make(route('multiple-forms.one'))
    ->name('formOne'),

FormBuilder::make(route('multiple-forms.two'))
    ->name('formTwo'),

FormBuilder::make(route('multiple-forms.three'))
    ->name('formThree')

class FormOneFormRequest extends FormRequest
{
    protected $errorBag = 'formOne';

    // ...
}

class FormTwoFormRequest extends FormRequest
{
    protected $errorBag = 'formTwo';

    // ...
}

class FormThreeFormRequest extends FormRequest
{
    protected $errorBag = 'formThree';

    // ...
}
```

<a name="apply"></a>
## Применение

Метод `apply()` в `FormBuilder` итерирует все поля формы и вызывает их методы `apply()`.

```php
apply(
    Closure $apply,
    ?Closure $default = null,
    ?Closure $before = null,
    ?Closure $after = null,
    bool $throw = false,
)
```
- `$apply` - функция обратного вызова,
- `$default` - применение для поля по умолчанию,
- `$before` - функция обратного вызова перед применением,
- `$after` - функция обратного вызова после применения,
- `$throw` - выбрасывать исключения.

### Примеры

Необходимо сохранить данные всех полей `FormBuilder` в контроллере:

```php
$form->apply(fn(Model $item) => $item->save());
```

Более сложный вариант, с указанием событий до и после сохранения:

```php
$form->apply(
    static fn(Model $item) => $item->save(),
    before: function (Model $item) {
        if (! $item->exists) {
            $item = $this->beforeCreating($this->getCaster()->cast($item));
        }

        if ($item->exists) {
            $item = $this->beforeUpdating($this->getCaster()->cast($item));
        }

        return $item;
    },
    after: function (Model $item) {
        $wasRecentlyCreated = $item->wasRecentlyCreated;

        $item->save();

        if ($wasRecentlyCreated) {
            $item = $this->afterCreated($this->getCaster()->cast($item));
        }

        if (! $wasRecentlyCreated) {
            $item = $this->afterUpdated($this->getCaster()->cast($item));
        }

        return $item;
    },
    throw: true
);
```

<a name="dispatch-events"></a>
## Отправка событий

Для отправки javascript событий можно использовать метод `dispatchEvent()`.

```php
dispatchEvent(array|string $events)
```

```php
FormBuilder::make()
    ->dispatchEvent(
        AlpineJs::event(JsEvent::OFF_CANVAS_TOGGLED, 'default')
    )
```

По умолчанию при вызове события с запросом будут отправлены все данные формы.
Если форма большая, то может потребоваться исключить набор полей.
Исключить можно через параметр `exclude`.

```php
->dispatchEvent(
    AlpineJs::event(JsEvent::OFF_CANVAS_TOGGLED, 'default'),
    exclude: ['text', 'description']
)
```

Также можно полностью исключить отправку данных через параметр `withoutPayload`.

```php
->dispatchEvent(
    AlpineJs::event(JsEvent::OFF_CANVAS_TOGGLED, 'default'),
    withoutPayload: true
)
```

<a name="submit-event"></a>
### Событие "Submit"

Для отправки формы можно вызвать событие *Submit*.

```php
AlpineJs::event(
    JsEvent::FORM_SUBMIT,
    'componentName'
)
```

#### Пример вызова события на странице формы

```php
protected function formButtons(): ListOf
{
    return parent::formButtons()
        ->add(
            ActionButton::make('Save')
                ->dispatchEvent(AlpineJs::event(JsEvent::FORM_SUBMIT, $this->uriKey()))
        );
}
```

> [!NOTE]
> Для получения дополнительной информации о js событиях обратитесь к разделу [Events](/docs/{{version}}/frontend/js#events).
