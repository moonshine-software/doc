# Fragment

- [Основы](#basics)
- [Асинхронное взаимодействие](#async)
- [Индикатор загрузки](#loading-indicator)
- [Обновление при загрузке страницы](#update-on-load)
- [Автообновление](#auto-update)

---

<a name="basics"></a>
## Основы

`Fragment` позволяет обернуть определённую область страницы и обновлять только её при вызове событий.
Компонент использует для этого Laravel Blade директиву [`@fragment`](https://laravel.com/docs/blade#rendering-blade-fragments).

```php
make(iterable $components = [])
```

```php
// torchlight! {"summaryCollapsedIndicator": "namespaces"}
// [tl! collapse:2]
use MoonShine\Crud\Components\Fragment;
use MoonShine\UI\Fields\Text;

protected function components(): iterable
{
    return [
        Fragment::make([
            Text::make('Name', 'first_name')
        ])->name('fragment-name')
    ];
}
```

<a name="async"></a>
## Асинхронное взаимодействие

### Обновление через события

```php
Fragment::make($components)->name('fragment-name'),
```

Например, вызовем событие при успешной отправке формы:

```php
FormBuilder::make()
    ->async(events: AlpineJs::event(JsEvent::FRAGMENT_UPDATED, 'fragment-name'))
```

Вы также можете передать дополнительные параметры с запросом через массив:

```php
Fragment::make($components)
    ->name('fragment-name')
    ->updateWith(params: ['resourceItem' => request('resourceItem')]),
```

### Передача параметров

Метод `withSelectorsParams()` позволяет передавать значения полей с запросом, используя селекторы элементов.

```php
Fragment::make($components)
    ->withSelectorsParams([
        'start_date' => '#start_date',
        'end_date' => '#end_date'
    ])
    ->name('fragment-name'),
```

### Вызов событий

При успешном обновлении `Fragment` может также вызвать дополнительные события.
Рассмотрим пример обновления фрагментов поочередно при нажатии на кнопку:

```php
Fragment::make([
    FlexibleRender::make('<p> Step 1: ' . time() . '</p>')
])
    ->updateWith(
        events: [
            AlpineJs::event(JsEvent::FRAGMENT_UPDATED, 'fg-step-2'),
        ],
    )
    ->name('fg-step-1'),

Fragment::make([
    FlexibleRender::make('<p> Step 2: ' . time() . '</p>')
])
    ->name('fg-step-2'),

// ...

ActionButton::make('Start')
    ->dispatchEvent([AlpineJs::event(JsEvent::FRAGMENT_UPDATED, 'fg-step-1')]),
```

### Обработка ответа

> [!NOTE]
> Подробности в разделе [Js](/docs/{{version}}/frontend/js#response-calback)

```php
Fragment::make($components)
    ->updateWith(
        callback: AsyncCallback::with(afterResponse: 'afterResponseFunction')
    )
    ->name('fragment-name'),
```

### Параметры запроса URL

Вы можете включить параметры текущего URL запроса (например, `?param=value`) в запрос фрагмента.

Это позволит сохранить все параметры из URL строки текущего запроса при загрузке фрагмента.

```php
Fragment::make($components)
    ->name('fragment-name')
    ->withQueryParams(),
```

<a name="loading-indicator"></a>
## Индикатор загрузки

Метод `withLoader()` показывает индикатор загрузки поверх фрагмента на время обновления.
**MoonShine** устанавливает `aria-busy="true"`. Пока идёт обновление, элементы внутри фрагмента недоступны для мыши и клавиатуры.
Индикатор также работает с [`updateOnLoad()`](#update-on-load) и [`autoUpdate()`](#auto-update).

В этом примере кнопка **Refresh** обновляет количество публикаций без перезагрузки страницы.

```php
// torchlight! {"summaryCollapsedIndicator": "namespaces"}
// [tl! collapse:6]
use App\Models\Post;
use MoonShine\Crud\Components\Fragment;
use MoonShine\Support\AlpineJs;
use MoonShine\Support\Enums\JsEvent;
use MoonShine\UI\Components\ActionButton;
use MoonShine\UI\Components\Metrics\Wrapped\ValueMetric;

return [
    Fragment::make([
        ValueMetric::make('Posts')->value(Post::query()->count()),
    ])
        ->name('post-count')
        ->withLoader(),

    ActionButton::make('Refresh')
        ->dispatchEvent(AlpineJs::event(JsEvent::FRAGMENT_UPDATED, 'post-count')),
];
```

Пока фрагмент обновляется, кнопка игнорирует повторные нажатия.

### Блокировка фрагмента с начала асинхронного запроса

Если кнопка или форма сначала отправляет свой запрос, `withLoader()` покажет индикатор только при обновлении самого фрагмента.
Чтобы заблокировать фрагмент сразу при нажатии кнопки или отправке формы, передайте его имя в `withFragmentLoader()`.

Разместите кнопку синхронизации и форму создания публикации рядом с фрагментом `post-count` из предыдущего примера.
После успешного запроса событие `JsEvent::FRAGMENT_UPDATED` обновит счётчик. Индикатор останется видимым на время обоих запросов.

```php
// torchlight! {"summaryCollapsedIndicator": "namespaces"}
// [tl! collapse:6]
use MoonShine\Support\AlpineJs;
use MoonShine\Support\Enums\HttpMethod;
use MoonShine\Support\Enums\JsEvent;
use MoonShine\UI\Components\ActionButton;
use MoonShine\UI\Components\FormBuilder;
use MoonShine\UI\Fields\Text;

$events = [AlpineJs::event(JsEvent::FRAGMENT_UPDATED, 'post-count')];

return [
    ActionButton::make('Sync posts', '/posts/sync')
        ->async(method: HttpMethod::POST, events: $events)
        ->withFragmentLoader('post-count'),

    FormBuilder::make('/posts')
        ->fields([Text::make('Title', 'title')])
        ->async(events: $events)
        ->withFragmentLoader('post-count'),
];
```

Блокировка снимается после завершения всех запросов, в том числе при ошибке запроса или валидации формы.
Если один из ответов заменяет фрагмент целиком, пока другой запрос ещё выполняется, сохраните прежнее имя и вызовите `withLoader()` у нового фрагмента. Тогда блокировка сохранится.

> [!NOTE]
> Метод `withFragmentLoader()` сам по себе не обновляет содержимое.
> Для обновления вызовите событие `JsEvent::FRAGMENT_UPDATED` или верните HTML через `JsonResponse::make()->htmlData()`, указав CSS-селектор фрагмента.

<a name="update-on-load"></a>
## Обновление при загрузке страницы

Метод `updateOnLoad()` отправляет один асинхронный запрос для обновления фрагмента после события `DOMContentLoaded` страницы.
Он работает независимо от `autoUpdate()` и не включает периодическое обновление.

```php
updateOnLoad(Closure|bool $condition = true): static
```

Передайте `false`, чтобы отключить начальное обновление, или замыкание, которое получает текущий `Fragment` и возвращает `bool`.
Замыкание вычисляется при рендеринге компонента.

```php
// torchlight! {"summaryCollapsedIndicator": "namespaces"}
// [tl! collapse:2]
use MoonShine\Crud\Components\Fragment;
use MoonShine\UI\Components\Metrics\Wrapped\ValueMetric;

Fragment::make([
    ValueMetric::make('Metric')
        ->value(random_int(1, 1000)),
])
    ->name('fragment-metric')
    ->updateOnLoad(),
```

Чтобы включить начальное обновление по условию:

```php
// torchlight! {"summaryCollapsedIndicator": "namespaces"}
// [tl! collapse:1]
use MoonShine\Crud\Components\Fragment;

Fragment::make($components)
    ->name('fragment-metric')
    ->updateOnLoad(fn (Fragment $fragment): bool => $fragment->getName() === 'fragment-metric'),
```

Используйте `updateOnLoad()` вместе с `autoUpdate()`, чтобы обновить фрагмент один раз после загрузки страницы, а затем с заданным интервалом.
Последующие асинхронные ответы фрагмента не вызывают повторного начального обновления.

<a name="auto-update"></a>
## Автообновление

Метод `autoUpdate()` позволяет автоматически обновлять содержимое фрагмента с заданным интервалом.

```php
autoUpdate(int $ms)
```

- `$ms` — интервал обновления в миллисекундах (должен быть больше 0).

```php
// torchlight! {"summaryCollapsedIndicator": "namespaces"}
// [tl! collapse:2]
use MoonShine\Crud\Components\Fragment;
use MoonShine\UI\Components\Metrics\Wrapped\ValueMetric;

Fragment::make([
    ValueMetric::make('Metric')
        ->value(random_int(1, 1000))
        ->columnSpan(6),
])
    ->name('fragment-metric')
    ->withQueryParams()
    ->autoUpdate(5000),
```

В данном примере фрагмент с метрикой будет автоматически обновляться каждые 5 секунд.
