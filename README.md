# lg-home-lite-releases
LG Home Lite · Пакеты обновлений для webOS



Тестируем возможность запуска системных компонентов Android через ссылки.

## ⚙️ Системные настройки

1. [Общие настройки](intent://settings/#Intent;action=android.settings.SETTINGS;end)
2. [Настройки приложений](intent://settings/#Intent;action=android.settings.APPLICATION_SETTINGS;end)
3. [Все приложения](intent://settings/#Intent;action=android.settings.MANAGE_ALL_APPLICATIONS_SETTINGS;end)
4. [Хранилище](intent://settings/#Intent;action=android.settings.STORAGE_SETTINGS;end)
5. [Настройки разработчика](intent://settings/#Intent;action=android.settings.DEVELOPMENT_SETTINGS;end)

## 📁 Файловая система

6. [Открыть документ](intent://open/#Intent;action=android.intent.action.OPEN_DOCUMENT;type=*%2F*;end)
7. [Выбрать файл](intent://open/#Intent;action=android.intent.action.GET_CONTENT;type=*%2F*;end)
8. [Выбрать APK](intent://open/#Intent;action=android.intent.action.OPEN_DOCUMENT;type=application%2Fvnd.android.package-archive;end)
9. [Загрузки](intent://downloads/#Intent;action=android.intent.action.VIEW_DOWNLOADS;end)

## 📡 Дополнительно

10. [Беспроводные настройки](intent://settings/#Intent;action=android.settings.WIRELESS_SETTINGS;end)
11. [Управление приложениями](intent://settings/#Intent;action=android.settings.MANAGE_APPLICATIONS_SETTINGS;end)

---

Результат тестирования:
- [ ] Ссылка открылась
- [ ] Ничего не произошло
- [ ] Ошибка
- [ ] Открылось другое приложение


https://xdascatx.github.io/lg-home-lite-releases/

https://xdascatx.github.io/lg-home-lite-releases/?v=12345

https://raw.githack.com/XDASCATX/lg-home-lite-releases/main/index.html

intent://settings/#Intent;scheme=android-app;action=android.settings.SETTINGS;end

location.href='app-settings:'
