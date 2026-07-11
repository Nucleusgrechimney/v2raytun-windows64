[![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20Android%20TV%20%7C%20iOS%20%7C%20macOS%20%7C%20Windows%20%7C%20Linux-informational.svg)](https://github.com/LXST-CODE/v2RayTun/wiki/home)
[![Android](https://img.shields.io/badge/Android-7%2B-informational.svg)](https://developer.android.com/about/versions/nougatum)
[![iOS](https://img.shields.io/badge/iOS-16%2B-informational.svg)](https://go.dev/wiki/MinimumRequirements)
[![macOS](https://img.shields.io/badge/macOS-13%2B-informational.svg)](https://go.dev/wiki/MinimumRequirements)
[![Windows](https://img.shields.io/badge/Windows-10%2B-informational.svg)](https://docs.flutter.dev/reference/supported-platforms)
[![Architecture](https://img.shields.io/badge/Architecture-x64-informational.svg)](https://go.dev/wiki/MinimumRequirements)
[![Telegram](https://img.shields.io/badge/Telegram-Community-lightgray.svg)](https://t.me/v2raytun)

# v2RayTun — универсальный клиент для Xray Core

**v2RayTun** — мультиплатформенное приложение для **Xray Core**, созданное для удобного управления конфигурациями, профилями и параметрами сетевых подключений. Клиент поддерживает **Android**, **Android TV**, **iOS**, **macOS**, **Windows** и **Linux**, предоставляя единый интерфейс и одинаковый подход к работе на всех поддерживаемых устройствах.

Приложение позволяет добавлять конфигурации и подписки, организовывать профили, быстро менять активные подключения и настраивать параметры соединения. Благодаря общей логике интерфейса использование **v2RayTun** остаётся удобным как на мобильных устройствах, так и на настольных платформах.

> Репозиторий является официальным источником проекта **v2RayTun**. Здесь публикуются актуальные релизы, история изменений, документация, сведения о совместимости, поддерживаемых платформах и информация о дальнейшем развитии проекта.

---

## Download

Актуальные версии **v2RayTun**, установочные файлы и дополнительные материалы доступны через официальные источники проекта:

- [GitHub Releases](https://github.com/LXST-CODE/v2RayTun/releases)
- [Telegram Releases](https://t.me/v2raytun/3)

Также приложение распространяется через официальные магазины:

- [Google Play](https://play.google.com/store/apps/details?id=com.v2raytun.android)
- [App Store](https://apps.apple.com/us/app/v2raytun/id6476628951)

> [!NOTE]
> В настоящее время версия **v2RayTun** временно недоступна для российского региона **App Store**.

---

## Getting Started

> [!WARNING]
> **v2RayTun** является только клиентом для **Xray Core** и не включает собственные VPN-серверы, прокси, подписки или готовые конфигурации.

Для начала использования необходимо импортировать собственную конфигурацию или указать ссылку на подписку. После этого становятся доступны управление профилями, выбор активного соединения и изменение сетевых параметров.

---

## Platform Development

Разработка **v2RayTun** осуществляется отдельно для каждой поддерживаемой платформы с использованием технологий, соответствующих её архитектуре и требованиям. Такой подход позволяет сохранить стабильность работы и обеспечить максимально нативное взаимодействие с системой.

Так как каждая реализация развивается независимо, сроки появления отдельных функций могут отличаться между операционными системами.

| Platform | Implementation | Details |
|----------|----------------|---------|
| Android / Android TV | Kotlin | Общая основа проекта с адаптацией интерфейса и возможностей для Android TV |
| Windows / Linux | Flutter + Dart | Единая кодовая база с отдельной настройкой параметров сборки |
| iOS | Swift | Нативное приложение для устройств Apple |
| macOS (Apple Silicon) | Swift | Оптимизация для компьютеров с Apple Silicon |
| macOS (Intel) | Swift | Поддержка Mac с процессорами Intel |

---

## Roadmap

Планы развития **v2RayTun** доступны в разделе **Public Roadmap** на GitHub Projects.

В нём публикуется информация о:

- новых функциях;
- текущих задачах разработки;
- предстоящих изменениях;
- исправлении обнаруженных ошибок;
- целях будущих релизов;
- предложениях пользователей и процессе их реализации.

---

## Feedback & Issues

Для обратной связи, сообщений о проблемах и обсуждения новых возможностей используется раздел **GitHub Issues**.

С его помощью можно:

- сообщить о найденной ошибке;
- предложить улучшение;
- обсудить поддержку устройств;
- поделиться идеями по развитию проекта.

Перед созданием нового **Issue** рекомендуется проверить существующие обращения, чтобы избежать повторных сообщений.

---

## Repository Language

Основной язык репозитория — **English**.

Отдельные инструкции, руководства, обновления и дополнительные материалы могут также публиковаться на русском языке.