---
video: https://youtu.be/bcFOkXuPSRk?si=YksYKURpk1koywfT&t=1113
---

# Запросы

- [Запросы](#query)
- [Получение записи](#receiving-a-record)
- [Eager load](#eager-load)
- [Поиск](#search)
- [Сортировка](#sorting)

---

<a name="query"></a>
## Запросы

Часто необходимо изменить запросы, которые загружают списки ресурса (таблицу на индексной странице и другие списки записей).
Вы можете легко переопределить `QueryBuilder` в ресурсе.

```php
// torchlight! {"summaryCollapsedIndicator": "namespaces"}
// [tl! collapse:2]
use Illuminate\Contracts\Database\Eloquent\Builder;
use MoonShine\Laravel\Resources\ModelResource;

class PostResource extends ModelResource
{
    // ...

    protected function modifyQueryBuilder(Builder $builder): Builder
    {
        return $builder->where('active', true);
    }
}
```

> [!NOTE]
> Если вам необходимо полностью переопределить `Builder`, то вы можете переопределить метод ресурса `newQuery()`.

> [!WARNING]
> `modifyQueryBuilder()` не применяется при загрузке одной записи: на детальной странице, странице формы и в запросах обновления и удаления.
> Для них используется [`modifyItemQueryBuilder()`](#receiving-a-record).
> Если условие ограничивает, к каким записям у пользователя есть доступ, примените его в обоих методах (или используйте глобальный scope или policy),
> иначе скрытую запись всё равно можно открыть, изменить или удалить по её id.

```php
// torchlight! {"summaryCollapsedIndicator": "namespaces"}
// [tl! collapse:2]
use Illuminate\Contracts\Database\Eloquent\Builder;
use MoonShine\Laravel\Resources\ModelResource;

class PostResource extends ModelResource
{
    // ...

    protected function modifyQueryBuilder(Builder $builder): Builder
    {
        return $this->onlyActive($builder);
    }

    protected function modifyItemQueryBuilder(Builder $builder): Builder
    {
        return $this->onlyActive($builder);
    }

    private function onlyActive(Builder $builder): Builder
    {
        return $builder->where('active', true);
    }
}
```

<a name="receiving-a-record"></a>
## Получение записи

Метод `modifyItemQueryBuilder()` используется, если вам нужно модифицировать запрос для получения записи из базы данных.

```php
// torchlight! {"summaryCollapsedIndicator": "namespaces"}
// [tl! collapse:2]
use Illuminate\Contracts\Database\Eloquent\Builder;
use MoonShine\Laravel\Resources\ModelResource;

class PostResource extends ModelResource
{
    // ...

    protected function modifyItemQueryBuilder(Builder $builder): Builder
    {
        return $builder->withTrashed();
    }
}
```

> [!NOTE]
> Если вам необходимо полностью переопределить `Builder` для получения записи, то вы можете переопределить метод ресурса `findItem()`.

<a name="eager-load"></a>
## Eager load

```php
// torchlight! {"summaryCollapsedIndicator": "namespaces"}
// [tl! collapse:1]
use MoonShine\Laravel\Resources\ModelResource;

class PostResource extends ModelResource
{
    protected array $with = ['user', 'categories'];

    // ...
}
```

<a name="search"></a>
## Поиск

Метод `searchQuery()` позволяет переопределить запрос при поиске записей.

```php
// torchlight! {"summaryCollapsedIndicator": "namespaces"}
// [tl! collapse:1]
use MoonShine\Laravel\Resources\ModelResource;

class PostResource extends ModelResource
{
    // ...

    protected function searchQuery(string $terms): void
    {
        $this->newQuery()->where(function (Builder $builder) use ($terms): void {
            // Your logic
        });
    }
}
```

Если вы хотите только расширить запрос, то необходимо вызвать родительский метод.

```php
// torchlight! {"summaryCollapsedIndicator": "namespaces"}
// [tl! collapse:1]
use MoonShine\Laravel\Resources\ModelResource;

class PostResource extends ModelResource
{
    // ...

    protected function searchQuery(string $terms): void
    {
        parent::searchQuery($terms);

        $this->newQuery()->where(function (Builder $builder) use ($terms): void {
            // Your logic
        });
    }
}
```

Также вы можете полностью переопределить логику, включая и полнотекстовый поиск.

```php
protected function resolveSearch(string $terms, ?iterable $fullTextColumns = null): static
{
  // Your logic

  return $this;
}
```

<a name="sorting"></a>
## Сортировка

Переопределив метод `resolveOrder()`, вы можете настроить сортировку записей.

```php
// torchlight! {"summaryCollapsedIndicator": "namespaces"}
// [tl! collapse:1]
use MoonShine\Laravel\Resources\ModelResource;

class PostResource extends ModelResource
{
    // ...

    protected function resolveOrder(string $column, string $direction, ?Closure $callback): static
    {
        if ($callback instanceof Closure) {
            $callback($this->newQuery(), $column, $direction);
        } else {
            $this->newQuery()->orderBy($column, $direction);
        }

        return $this;
    }
}
```
