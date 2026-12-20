# Тестирование

## Создание ресурса с тестовым файлом

Добавив флаг `--test` к команде `moonshine:resource`, вы можете сгенерировать тестовый файл вместе с базовым набором тестов:

```shell
php artisan moonshine:resource PostResource --test
```

Помимо создания ресурса, вышеуказанная команда сгенерирует следующий тестовый файл `tests/Feature/PostResourceTest.php`.
Если вы предпочитаете `Pest`, вы можете указать опцию `--pest`:

```shell
php artisan moonshine:resource PostResource --pest
```

Пример теста на успешный ответ от главной страницы ресурса:

```php
public function test_index_page_successful(): void
{
    $response = $this->get(
        $this->getResource()->getIndexPageUrl()
    )->assertSuccessful();
}
```

## Настройка аутентифицированного пользователя

Хотя тестирование ресурсов **MoonShine** ничем не отличается от стандартного тестирования вашего приложения, и настройка аутентифицированного пользователя для запроса не должна вызывать затруднений, мы всё же приведем пример:

```php
protected function setUp(): void
{
    parent::setUp();

    $user = MoonshineUser::factory()->create();

    $this->be($user, 'moonshine');
}
```

## Ошибки валидации

Формы создания и редактирования ресурса сохраняют ошибки валидации в [именованный error bag](https://laravel.com/docs/validation#named-error-bags), имя которого совпадает с URI-ключом ресурса.
Так ошибки разных форм на одной странице не смешиваются, поэтому проверки без имени bag их не найдут:

```php
public function test_title_is_required(): void
{
    $resource = $this->getResource();

    $this->post($resource->getRoute('crud.store'), ['title' => ''])
        ->assertSessionHasErrors(['title'], errorBag: $resource->getUriKey());
}
```

JSON-запросы получают ошибки в обычном для Laravel ответе `422`, имя bag не нужно:

```php
public function test_title_is_required_in_json_requests(): void
{
    $this->postJson($this->getResource()->getRoute('crud.store'), ['title' => ''])
        ->assertUnprocessable()
        ->assertJsonValidationErrors(['title']);
}
```
