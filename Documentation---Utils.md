# Utils

[decorators](https://github.com/robot-lab/judyst-main-web-service/wiki/Documentation---Utils#decorators)

[functions](https://github.com/robot-lab/judyst-main-web-service/wiki/Documentation---Utils#functions)

[exceptions](https://github.com/robot-lab/judyst-main-web-service/wiki/Documentation---Utils#exceptions)

## Decorators

[redirect_if_authorize](https://github.com/robot-lab/judyst-main-web-service/wiki/Documentation---Utils#redirect_if_authorize)

### redirect_if_authorize

#### Описание

**Декоратор** описывающий следующее поведение:
* если пользователь зарегистрирован и пытается перейти по данной ссылке, то переадресация на главную страницу
* если пользователь не авторизован, то выполнение функции.

**parameters:**
* `func` - метод класса который необходимо декорировать, принимающий такие поля как `self` и `request`

**result:**
* `redirect('\')`, в случае если пользователь авторизирован
* `result`  функции, если же нет

## Functions

[get_token](https://github.com/robot-lab/judyst-main-web-service/wiki/Documentation---Utils#get_token)

[validate](https://github.com/robot-lab/judyst-main-web-service/wiki/Documentation---Utils#validate)

### get_token

#### Описание

**функция** для генерации token'a

**parameters**
* username - уникальный логин пользователя
* password - пароль пользователя

**result** 
* token - уникальный объект для индентификации пользователя

### validate

#### Описание

**функция** для валидации json объектов

**parameters**
* data - json пакет для валидации
* fields - обязательные поля

**result** 
* False - если все верно
* True - если же поле отсутствует

## Exceptions

[ErrorResponse](https://github.com/robot-lab/judyst-main-web-service/wiki/Documentation---Utils#errorresponse)

### ErrorResponse

#### Описание

**класс** описывающий пакеты ошибок

**methods**
* `__init__()` - метод инициализации класса - создает `response`
* `not_valid()` - возвращает `response` с ошибкой 400 и определенным json пакетом