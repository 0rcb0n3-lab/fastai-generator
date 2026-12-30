# FastAI

## Репозиторий для бэкенд-разработчиков.

## Локальная установка

Пошаговые инструкции по развёртыванию и настройке окружения собраны
в документе [CONTRIBUTING.md](./CONTRIBUTING.md).

## Настройка переменных окружения

Скопируйте шаблон `example.env` в `.env` и впишите свои значения:

```shell
$ cp example.env .env
```

`.env` содержит секреты и уже внесён в `.gitignore`, поэтому в репозиторий не попадёт.
`example.env` — это шаблон без реальных ключей, его можно хранить в git.

Настройки читаются и проверяются через Pydantic Settings: необязательные параметры
могут отсутствовать, а некорректное значение прерывает запуск с `ValidationError`.

| Переменная | Обязательная | По умолчанию | Описание |
|---|---|---|---|
| `DEEPSEEK__API_KEY` | да | — | API-ключ DeepSeek |
| `DEEPSEEK__MAX_CONNECTIONS` | нет | `None` | Максимальное число соединений |
| `DEEPSEEK__TIMEOUT` | нет | `None` | Таймаут соединения, секунды |
| `DEEPSEEK__BASE_URL` | нет | `None` | Базовый URL API для совместимых провайдеров |
| `DEEPSEEK__MODEL` | нет | `deepseek-chat` | Имя модели |
| `UNSPLASH__API_KEY` | да | — | Access Key приложения Unsplash |
| `UNSPLASH__MAX_CONNECTIONS` | нет | `None` | Максимальное число соединений |
| `UNSPLASH__TIMEOUT` | нет | `None` | Таймаут соединения, секунды |
| `UNSPLASH__PROXY` | нет | `None` | HTTP-прокси для запросов к Unsplash |
| `DEBUG` | нет | `false` | Режим отладки |

### Где взять ключи

- **DeepSeek**: [платформа DeepSeek](https://platform.deepseek.com/api_keys).
- **Совместимый провайдер**: ключ можно получить в кабинете, например [VseGPT](https://vsegpt.ru/);
  для него дополнительно укажите `DEEPSEEK__BASE_URL` (например, `https://api.vsegpt.ru/v1`)
  и `DEEPSEEK__MODEL` (например, `deepseek/deepseek-chat`).
- **Unsplash**: [unsplash.com/developers](https://unsplash.com/developers) — зарегистрируйте
  приложение и скопируйте его `Access Key`.
