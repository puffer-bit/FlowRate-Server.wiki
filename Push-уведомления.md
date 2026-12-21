[English](Push-Notifications) · **Русский**

# Push-уведомления

Push-уведомления позволяют Android-клиенту получать сообщения и звонки, когда приложение закрыто. Они
выключены, пока вы не выберете один из двух способов доставки. Пользователи в режиме **Не беспокоить** push не получают.

| Способ | Когда подходит |
|---|---|
| **Ключ Firebase** | У вас есть свой проект Firebase. Сервер отправляет в Firebase напрямую. |
| **Ретранслятор** | Своего ключа нет. Кто-то, у кого ключ есть, держит ретранслятор, и ваш сервер отправляет через него. |

## Через установщик

```sh
sudo sh install.sh --fcm-key firebase-adminsdk.json        # ключ Firebase
sudo sh install.sh --push-relay https://relay.example.com  # ретранслятор
sudo sh install.sh --no-push                               # выключить
```

Это работает и при повторных запусках. Установщик копирует ключ в `secrets/` и правит `.env`.

Где взять ключ Firebase: Firebase console → Project settings → Service accounts → Generate new private key.

## Вручную

- **Firebase**: положите ключ в `secrets/firebase-adminsdk.json` (права `644`) и укажите
  `PUSH_SERVICE_ACCOUNT_FILE=firebase-adminsdk.json`.
- **Ретранслятор**: укажите `PUSH_RELAY_URL=https://relay.example.com`, а `PUSH_SERVICE_ACCOUNT_FILE`
  оставьте пустым.

Затем `docker compose up -d`. Если заданы оба, используется ключ. Очистите оба, чтобы выключить уведомления.

Файл ключа читается контейнером, поэтому на хост и в `secrets/` должны иметь доступ только доверенные пользователи.

## Через прокси

Каждый координатор может отправлять push через SOCKS5-прокси: см. [Прокси для исходящих запросов](Панель-управления#прокси-для-исходящих-запросов).

Ретранслятор тоже может ходить через прокси. Это задаётся в его конфигурации, раздел `Relay` (или переменные
окружения `Relay__Proxy` и `Relay__ProxyMode`):

```json
"Relay": {
  "Proxy": "socks5://user:password@127.0.0.1:1080",
  "ProxyMode": "Fallback"
}
```

`ProxyMode` — `Off`, `Fallback` (только если Google напрямую недоступен) или `Always`.
