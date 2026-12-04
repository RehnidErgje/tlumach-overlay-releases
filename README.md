# tlumach-overlay releases

This repository holds only the releases of tlumach-overlay, a screen translator overlay
(English to Ukrainian) for Wuthering Waves and Zenless Zone Zero.

Download the zip from Releases, unpack it into a folder you can write to and run
`ovl-app.exe`. The app downloads its translation data and later versions by itself; each can
be turned off in the settings.

## Що потрібно

- **Windows 10 (версія 2004 або новіша) або Windows 11.**
- **Англійський мовний пакет Windows.** Програма розпізнає англійський текст гри засобами Windows, і для цього потрібен англійський пакет. У багатьох він уже є. Якщо немає, додайте: Параметри → Час і мова → Мова та регіон → Додати мову → English.
  Щоб перевірити, чи він є, скопіюйте команду нижче в PowerShell. Якщо у відповіді є `en-US` або інша `en-...`, усе гаразд.

  ```powershell
  [Windows.Media.Ocr.OcrEngine, Windows.Foundation, ContentType = WindowsRuntime] > $null; [Windows.Media.Ocr.OcrEngine]::AvailableRecognizerLanguages | % LanguageTag
  ```
- **Гра з англійським текстом**, у вікні, яке зараз активне.

## Встановлення

Розпакуйте zip у звичайну папку, наприклад `D:\Games\tlumach-overlay`, але не в `Program Files`: програма зберігає поруч із собою налаштування й дані. Запустіть `ovl-app.exe`. Файл `overlay-follower.exe` має лежати поруч із ним.

## Оновлення

Програма сама завантажує у фоні нові переклади й нові версії. Нова версія ставиться, коли програма закривається або запускається, ніколи посеред гри. Кожне можна вимкнути окремо: Налаштування → «Загальне» → «Оновлення» → «Оновлювати переклади» / «Оновлювати програму». Пункт «Перевірити оновлення» в меню трею перевіряє одразу.

## Знайшли баг?

Пишіть у Discord: https://discord.gg/NGDRRxewhd

---

## Requirements

- **Windows 10 (version 2004 or later) or Windows 11.**
- **The Windows English language pack.** The app recognises the game's English text with Windows' own tools, and they need the English pack. Many PCs already have it. If yours does not, add it: Settings → Time & language → Language & region → Add a language → English.
  To check whether you have it, copy the command below into PowerShell. If the answer has `en-US` or another `en-...`, you are fine.

  ```powershell
  [Windows.Media.Ocr.OcrEngine, Windows.Foundation, ContentType = WindowsRuntime] > $null; [Windows.Media.Ocr.OcrEngine]::AvailableRecognizerLanguages | % LanguageTag
  ```
- **The game with English text**, in the active window.

## Install

Unpack the zip into a normal folder, for example `D:\Games\tlumach-overlay`, not `Program Files`: the app keeps its settings and data next to itself. Run `ovl-app.exe`. Keep `overlay-follower.exe` next to it.

## Updates

The app downloads new translations and new versions in the background. A new version goes in when the app closes or starts, never in the middle of a game. Each can be turned off on its own: Settings → «Загальне» (general) → «Оновлення» → «Оновлювати переклади» (translations) / «Оновлювати програму» (the app). The tray menu's «Перевірити оновлення» checks at once.

## Found a bug?

Write to us on Discord: https://discord.gg/NGDRRxewhd
