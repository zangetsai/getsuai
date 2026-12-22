# GetSuAi

**GetSuAi** — AI-агент для программирования в виде настольного приложения для Windows (x64) от **KitsuvoxLab**.

Сайт: [getsu.ai](https://getsu.ai) · Скачать: [GitHub Releases](https://github.com/zangetsai/getsuai/releases)

## Готовая сборка

[GetSuAi 0.1.0 для Windows x64](https://github.com/zangetsai/getsuai/releases/tag/getsuai-v0.1.0) —
[`GetSuAi-0.1.0-windows-x64-setup.exe`](https://github.com/zangetsai/getsuai/releases/download/getsuai-v0.1.0/GetSuAi-0.1.0-windows-x64-setup.exe)

Релизы помечаются тегами вида `getsuai-v<версия>` (`v*` в форке занят тегами апстрима).

## Что это

GetSuAi — это форк [OpenCode](https://github.com/anomalyco/opencode) (лицензия MIT), переработанный под бренд GetSuAi:
собственное имя, иконки, установщик и интерфейс. Проект **не связан** с OpenCode, Anomaly Innovations, Inc.
и не поддерживается ими. Исходный код OpenCode распространяется по лицензии MIT — см. [`LICENSE`](LICENSE).

## Установка (Windows)

1. Скачайте `GetSuAi-<версия>-windows-x64-setup.exe` со страницы [Releases](https://github.com/zangetsai/getsuai/releases).
2. Запустите установщик. Установка идёт в профиль пользователя (`%LOCALAPPDATA%\Programs\GetSuAi`), права администратора не нужны.
3. Установщик пока не подписан цифровой подписью, поэтому Windows SmartScreen может показать предупреждение — выберите «Подробнее» → «Выполнить в любом случае».

## Сборка из исходников

Windows-сборка запускается через GitHub Actions: workflow **GetSuAi Windows** (`.github/workflows/getsuai-windows.yml`)
или вручную:

```powershell
cd packages/desktop
$env:OPENCODE_RUNE_VERSION = "0.1.0"
$env:OPENCODE_RUNE_BUILD_CHANNEL = "stable"
$env:OPENCODE_RUNE_WINDOW_TITLE = "GetSuAi"
$env:OPENCODE_RUNE_BUNDLE_ID = "ai.getsuai.desktop"
$env:OPENCODE_RUNE_URL_SCHEME = "getsuai"
pwsh apps/installer/scripts/package.ps1 -Out ../../dist -Profile release-thin -Arch x64 -NoPgo
```

## Лицензия и товарные знаки

- Код распространяется по лицензии [MIT](LICENSE); уведомления о сторонних компонентах — в [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
- OpenCode и связанные с ним обозначения являются товарными знаками Anomaly Innovations, Inc. GetSuAi использует их только для указания происхождения кода.
- Название и логотип GetSuAi принадлежат KitsuvoxLab.
