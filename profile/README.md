<div align="center">

<img src="https://avatars.githubusercontent.com/u/372772637?s=240&v=4" width="108" alt="RelayOne">

# RelayOne VPN

**VPN для Android и Windows с автоматическим выбором сервера**

[![Сайт RelayOne](https://img.shields.io/badge/Сайт-RelayOne.org-6654D9?style=for-the-badge&logo=safari&logoColor=white&labelColor=30384E)](https://relayone.org/) [![Поддержка в Telegram](https://img.shields.io/badge/Поддержка-Telegram-117BB9?style=for-the-badge&logo=telegram&logoColor=white&labelColor=30384E)](https://t.me/relayone_support)

[![Скачать Android 0.33.0 (APK)](https://img.shields.io/badge/Android-0.33.0_APK-087D68?style=for-the-badge&logo=android&logoColor=white&labelColor=30384E)](https://github.com/RelayOne-DEV/.github/releases/latest/download/RelayOne.apk) [![Скачать EXE для Windows x64](https://img.shields.io/badge/Windows-0.2.11_EXE-1767CA?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0xIDFoMTB2MTBIMXptMTIgMGgxMHYxMEgxM3pNMSAxM2gxMHYxMEgxem0xMiAwaDEwdjEwSDEzeiIvPjwvc3ZnPg%3D%3D&labelColor=30384E)](https://github.com/RelayOne-DEV/.github/releases/download/windows-v0.2.11-alpha/RelayOne-Setup-x64.exe) ![iOS — скоро](https://img.shields.io/badge/iOS-Скоро-606A80?style=for-the-badge&logo=apple&logoColor=white&labelColor=30384E)

Android 10+ · Windows 10/11 x64 (альфа) · [Все версии](https://github.com/RelayOne-DEV/.github/releases)

[Войти в личный кабинет](https://relayone.org/account)

</div>

---

### Как обновить RelayOne

Если вы уже пользуетесь RelayOne для Android с версии 0.30.0 или для Windows с версии 0.2.9, откройте **Настройки → Проверить обновления**. Если доступна новая версия, RelayOne автоматически скачает файл с GitHub и проверит его.

- **Android** — нажмите «Установить» и подтвердите обновление в системном окне. При запросе разрешите RelayOne устанавливать обновления из этого источника.
- **Windows** — отключите VPN перед запуском скачанного установщика, затем подтвердите установку.

### Как открыть сайт в обход VPN

Откройте **Настройки → Маршрутизация по доменам**. Используйте имя сайта без `https://`, например `example.org`. По умолчанию правило действует и для поддоменов.

- **Android** — нажмите «Добавить», выберите «С поддоменами», «Точное совпадение» или маску. Нажмите «Добавить в список» и сохраните изменения.
- **Windows** — введите имя сайта в поле рядом с кнопкой «Добавить», затем нажмите её.

Чтобы убрать одно правило, удалите его в списке. Вернуть правило подписки можно во вкладке **«Удалённые»**. Если адрес входит ещё и в другую группу, она продолжит действовать.

Переподключите VPN, чтобы применить изменения. Они сохраняются на этом устройстве для всех локаций.

### Windows 0.2.11

1. [Скачайте RelayOne-Setup-x64.exe](https://github.com/RelayOne-DEV/.github/releases/download/windows-v0.2.11-alpha/RelayOne-Setup-x64.exe). Закройте предыдущую версию и запустите установщик.
2. Откройте **RelayOne VPN** через меню «Пуск». Войдите по почте или выберите **«Войти через Telegram»** и подтвердите вход в боте RelayOne. Вернитесь в приложение и выберите сервер.
3. Выберите режим и нажмите кнопку питания. Для **TUN** подтвердите запрос Windows на запуск Wintun. **Системный прокси** действует в программах, которые используют настройки прокси Windows. **Только прокси** оставляет системные настройки без изменений. Для этого режима укажите в нужной программе SOCKS5 на `127.0.0.1:21808`, логин и пароль из настроек RelayOne.

Крестик сворачивает клиент в трей и сохраняет подключение. Чтобы вернуть окно или завершить работу, нажмите правой кнопкой на значок RelayOne в трее.

**Настройки** открываются вверху после входа. Здесь доступны профиль, баланс, устройства, тарифы, подарки и рефералы. Прокрутите вниз, чтобы изменить оформление, язык или правила маршрутизации. Обход по доменам включён по умолчанию.

**Автозапуск** вверху окна открывает приложение при входе в Windows. По умолчанию он выключен. VPN включается отдельно.

> Альфа-версия без цифровой подписи. Работа туннеля на физическом ПК ещё не проверена. При смене сервера трафик может временно идти напрямую.

<details>
<summary>Посмотреть вход, серверы и настройки</summary>

Главный экран, вход и настройки версии 0.2.11 с демонстрационными данными. Снимки интерфейса сделаны на Mac.

![Вход в RelayOne для Windows](https://raw.githubusercontent.com/RelayOne-DEV/.github/main/profile/windows-login.png)
![Выбор локации и проверка задержки](https://raw.githubusercontent.com/RelayOne-DEV/.github/main/profile/windows-servers.png)

![Настройки RelayOne](https://raw.githubusercontent.com/RelayOne-DEV/.github/main/profile/windows-settings.png)

</details>

### iOS

Версия для iPhone в разработке. Ссылка на установку появится здесь.

### Android 0.33.0

Если после входа вы видите **«Лимит устройств»**, нажмите «Управление устройствами». Проверьте, какое устройство больше не используете, и подтвердите удаление этой записи. RelayOne попробует занять освободившееся место на этом телефоне. Если соединение прервётся, нажмите «Повторить».

В профиле откройте **«Для друзей»**, чтобы подарить подписку или пригласить друга. Выбор иконки приложения и вибрация теперь доступны прямо в настройках.

Войти можно по почте, через Telegram или по QR-коду. Если кабинет временно недоступен, ранее загруженные серверы остаются доступны до окончания подписки.

При открытии RelayOne проверяет версию в фоне. Проверить вручную можно в настройках, а до входа — через поддержку. При входе по ссылке для доступа к балансу и устройствам подтвердите аккаунт в Telegram. [Подробнее о выпуске](https://github.com/RelayOne-DEV/.github/releases/tag/v0.33.0)

1. [Скачайте RelayOne.apk](https://github.com/RelayOne-DEV/.github/releases/latest/download/RelayOne.apk) на телефон и откройте файл.
2. Если у вас стоит версия 0.30.0, 0.31.0, 0.31.1 или 0.32.0 с этой страницы, нажмите **«Обновить»**. При первой установке войдите в аккаунт RelayOne с активной подпиской.
3. Выберите локацию или оставьте автоподбор. Нажмите кнопку подключения и подтвердите запрос Android.

> При переходе с отладочной сборки с другой подписью сначала удалите её. Локальные настройки сбросятся, потребуется повторный вход.

### Возможности Android

| Раздел | Возможности |
|---|---|
| **Серверы** | Проверка пинга, поиск по названию или протоколу |
| **Приложения** | Выбор приложений, которые работают с VPN или без него |
| **Быстрый доступ** | Управление VPN из шторки Android |
| **Оформление** | Темы, иконки и вибрация при смене подключения |

**На базе Xray** · VLESS · REALITY · XHTTP · Hysteria2
