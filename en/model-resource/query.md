---
video: https://youtu.be/5o8qSf94Bf0?si=9dLj_SiXA1-w6hFo&t=1113
---

# Queries

- [Queries](#query)
- [Receiving a Record](#receiving-a-record)
- [Eager Load](#eager-load)
- [Search](#search)
- [Sorting](#sorting)

---

<a name="query"></a>
## Queries

It is often necessary to modify the queries that load the resource's lists (the index page table and other lists of records).
You can easily override the `QueryBuilder` in the resource.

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
> If you need to completely override the `Builder`, you can override the resource method `newQuery()`.

> [!WARNING]
> `modifyQueryBuilder()` does not apply when a single record is loaded: on the detail and form pages and in update and delete requests.
> Those use [`modifyItemQueryBuilder()`](#receiving-a-record).
> If the condition restricts which records a user may access, apply it in both methods (or use a global scope or a policy),
> otherwise a hidden record can still be opened, changed or deleted by its id.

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
## Receiving a Record

The `modifyItemQueryBuilder()` method is used if you need to modify the query for retrieving a record from the database.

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
> If you need to completely override the `Builder` for retrieving a record, you can override the resource method `findItem()`.

<a name="eager-load"></a>
## Eager Load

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
## Search

The `searchQuery()` method allows you to override the query when searching for records.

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

If you only want to expand the query, you need to call the parent method.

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

You can also completely override the logic, including full-text search.

```php
protected function resolveSearch(string $terms, ?iterable $fullTextColumns = null): static
{
  // Your logic

  return $this;
}
```

<a name="sorting"></a>
## Sorting

By overriding the `resolveOrder()` method, you can customize the sorting of records.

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
