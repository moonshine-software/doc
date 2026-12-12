# Fragment

- [Basics](#basics)
- [Asynchronous Interaction](#async)
- [Loading Indicator](#loading-indicator)
- [Update on Page Load](#update-on-load)
- [Auto-update](#auto-update)

---

<a name="basics"></a>
## Basics

`Fragment` allows you to wrap a specific area of your page and update only that area by triggering events.
The component uses [`@fragment`](https://laravel.com/docs/blade#rendering-blade-fragments) Laravel Blade directive for this.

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
## Asynchronous Interaction

### Update via Events

```php
Fragment::make($components)->name('fragment-name'),
```

For example, let's trigger an event upon successful form submission:

```php
FormBuilder::make()
    ->async(events: AlpineJs::event(JsEvent::FRAGMENT_UPDATED, 'fragment-name'))
```

You can also pass additional parameters with the request via an array:

```php
Fragment::make($components)
    ->name('fragment-name')
    ->updateWith(params: ['resourceItem' => request('resourceItem')]),
```

### Passing Parameters

The method `withSelectorsParams()` allows you to pass field values with the request using element selectors.

```php
Fragment::make($components)
    ->withSelectorsParams([
        'start_date' => '#start_date',
        'end_date' => '#end_date'
    ])
    ->name('fragment-name'),
```

### Triggering Events

Upon successful update, `Fragment` can also trigger additional events.
Consider an example of updating fragments sequentially when clicking a button:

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

### Response Handling

> [!NOTE]
> Details in the [Js](/docs/{{version}}/frontend/js#response-calback) section

```php
Fragment::make($components)
    ->updateWith(
        callback: AsyncCallback::with(afterResponse: 'afterResponseFunction')
    )
    ->name('fragment-name'),
```

### URL Query Parameters

You can include parameters of the current URL request (e.g., `?param=value`) in the fragment request:

This will preserve all parameters from the current request URL when loading the fragment.

```php
Fragment::make($components)
    ->name('fragment-name')
    ->withQueryParams(),
```

<a name="loading-indicator"></a>
## Loading Indicator

Use `withLoader()` to show a spinner over the fragment while it updates.
**MoonShine** sets `aria-busy="true"` and blocks mouse and keyboard interaction with the content.
This also works with [`updateOnLoad()`](#update-on-load) and [`autoUpdate()`](#auto-update).

For example, the **Refresh** button updates the post count without reloading the page.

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

The button ignores repeated clicks until the fragment request finishes.

### Locking a fragment before an asynchronous request

If a button or form sends its own request first, `withLoader()` only shows the spinner when the fragment starts updating.
To lock the fragment as soon as the user clicks the button or submits the form, pass the same fragment name to `withFragmentLoader()`.

Place the sync button and the form for creating a post alongside the `post-count` fragment above.
After a successful request, `JsEvent::FRAGMENT_UPDATED` refreshes the count. The spinner stays visible through both requests.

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

The fragment unlocks when all requests finish, even if a request fails or the form returns validation errors.
If a response replaces the entire fragment while another request is pending, keep the same name and call `withLoader()` on the new fragment to preserve the lock.

> [!NOTE]
> `withFragmentLoader()` does not update the content on its own.
> To update the content, trigger `JsEvent::FRAGMENT_UPDATED` or return HTML using `JsonResponse::make()->htmlData()` with the fragment's CSS selector.

<a name="update-on-load"></a>
## Update on Page Load

The `updateOnLoad()` method sends a single asynchronous request to update the fragment after the page's `DOMContentLoaded` event.
It works independently of `autoUpdate()` and does not enable periodic updates.

```php
updateOnLoad(Closure|bool $condition = true): static
```

Pass `false` to disable the initial update, or a closure that receives the current `Fragment` and returns `bool`.
The closure is evaluated when the component is rendered.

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

To enable the initial update conditionally:

```php
// torchlight! {"summaryCollapsedIndicator": "namespaces"}
// [tl! collapse:1]
use MoonShine\Crud\Components\Fragment;

Fragment::make($components)
    ->name('fragment-metric')
    ->updateOnLoad(fn (Fragment $fragment): bool => $fragment->getName() === 'fragment-metric'),
```

Combine `updateOnLoad()` with `autoUpdate()` to update the fragment once after the page loads and then at the specified interval.
Subsequent asynchronous fragment responses do not trigger another initial update.

<a name="auto-update"></a>
## Auto-update

The `autoUpdate()` method allows you to automatically update the fragment content at a specified interval.

```php
autoUpdate(int $ms)
```

- `$ms` — update interval in milliseconds (must be greater than 0).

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

In this example, the fragment with the metric will automatically update every 5 seconds.
