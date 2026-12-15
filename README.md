<div align="center">

<img src="docs/banner.svg" alt="MidForge — кузня звуку / sound forge" width="100%">

<br>

![Version](https://img.shields.io/badge/version-0.4.2-ff7a1a?style=flat-square)
![Brave/Chrome](https://img.shields.io/badge/Brave-Chrome-46e08c?style=flat-square)
![UI](https://img.shields.io/badge/UI-UA%20%2F%20EN-a78bfa?style=flat-square)
![Telemetry](https://img.shields.io/badge/telemetry-none-46e08c?style=flat-square)
![Price](https://img.shields.io/badge/price-free-ffc233?style=flat-square)
![Stars](https://img.shields.io/github/stars/Gold-88/MidForge?style=flat-square&color=ffc233)

🇺🇦 [Українська](#ua) · 🇬🇧 [English](#en)

**Тихі діалоги — вперед, гучні вибухи — під контроль.**<br>
*Quiet dialog up front, loud explosions under control.*

</div>

## 📸 Скріншоти / Screenshots

<!-- Поклади у папку docs/screenshot/ три файли:
     popup-uk.png  — попап українською, обробка увімкнена, активний пресет
     popup-en.png  — той самий попап після перемикання на EN
     support.png   — відкрита панель «Підтримати» (BTC + Monobank) -->

<table>
  <tr>
    <td align="center"><img src="docs/screenshot/popup-uk.png" width="270" alt="MidForge popup — Ukrainian UI"></td>
    <td align="center"><img src="docs/screenshot/popup-en.png" width="270" alt="MidForge popup — English UI"></td>
    <td align="center"><img src="docs/screenshot/support.png" width="270" alt="MidForge support sheet"></td>
  </tr>
  <tr>
    <td align="center"><sub>🇺🇦 Інтерфейс українською</sub></td>
    <td align="center"><sub>🇬🇧 English interface</sub></td>
    <td align="center"><sub>☕ Підтримати проєкт / Support</sub></td>
  </tr>
</table>

<a id="ua"></a>

## 🇺🇦 Українська

### Що це

MidForge — розширення для Brave та Chrome, яке вирівнює звук у браузері: підтягує тихий переклад і діалоги та м'яко приборкує музику й вибухи. Дивишся кіно вночі — і більше не смикаєш гучність що дві хвилини.

Уся обробка відбувається локально на твоєму пристрої, у реальному часі. Жодних хмар, жодної телеметрії, жодних мережевих запитів — звук нікуди не надсилається й не записується.

**Безкоштовно. Без реклами. Без підписок.**

### Можливості

- 🎬 **Голос вперед** — діалог із центру стає чіткішим, музика з боків тихіша
- 🔊 **Тихе вгору, гучне вниз** — переклад чути, вибухи не б'ють по вухах
- 🛡 **Захист від перевантаження** — жодного хрипу навіть на гучних сценах
- 🎚 **16 повзунків** у чотирьох секціях: Сцена, Еквалайзер, Динаміка, Вихід
- 🎛 **5 готових пресетів** + власні, що запам'ятовуються між сесіями
- 📊 **Живі індикатори** компресора, лімітера й вихідного рівня
- 🌐 **Українська та англійська** — перемикання одразу, без перезавантаження
- 🔒 **Працює і на сайтах із захищеним відео**, де звичайні еквалайзери замовкають
- ⚡ **Затримка ~10–25 мс** — губи не відстають від голосу

### Встановлення

1. Завантаж `MidForge.zip` зі сторінки [Releases](https://github.com/Gold-88/MidForge/releases).
2. Розпакуй у постійну папку (наприклад `E:\MidForge`) — браузер працюватиме прямо з неї, тому не видаляй її.
3. Відкрий `brave://extensions` або `chrome://extensions`.
4. Увімкни «Режим розробника».
5. Натисни «Завантажити розпаковане розширення» й вибери розпаковану папку.
6. Закріпи іконку MidForge на панелі (пазл 🧩 → 📌).

Розширення поширюється готовим пакунком — збирати нічого не потрібно. Скоро — у Chrome Web Store, тоді встановлення буде в один клік.

### Користування

1. Відкрий вкладку з відео чи музикою.
2. Клікни іконку MidForge → «Увімкнути».
3. Обери пресет або крути повзунки — зміни чути одразу.
4. Свої налаштування збережи як пресет (назва + 💾). Останній стан і вибраний профіль запам'ятовуються автоматично.
5. «Пасстру» — миттєве порівняння з оригіналом.

### Як обробляється звук

<img src="docs/chain.svg" alt="Ланцюжок обробки MidForge" width="100%">

Гул прибирається, голос із центру виходить вперед, смуга розбірливості підсвічується, тихе підтягується вгору, піки м'яко стискаються, а лімітер тримає стелю. На тестовому сигналі різниця між тихим діалогом і вибухом зменшується з 33 дБ до ~7 дБ — без кліпінгу й хрипу.

### Пресети

| Пресет | Для чого |
| --- | --- |
| Діалоги + (базовий) | Голос вперед, вибухи приборкані — універсальний старт |
| Нічний режим | Тихий перегляд уночі: сильне стиснення, боки притиснуті |
| Кінозал (м'яко) | М'яка динаміка, сцена майже недоторкана — для кіно |
| Новини / подкаст | Максимум розбірливості мови, гул і боки прибрані |
| Нейтрально | Майже без обробки: працює лише захисний лімітер |

### Параметри

| Параметр | Діапазон | За замовчуванням |
| --- | --- | --- |
| Зріз низів (HPF) | 20–250 Гц | 80 Гц |
| Центр / голос | −12…+12 дБ | +2 дБ |
| Боки / музика | −24…+6 дБ | −2 дБ |
| Частота голосу | 800–6000 Гц | 2800 Гц |
| Розбірливість | −6…+12 дБ | +3 дБ |
| Ширина смуги (Q) | 0.5–4 | 1.1 |
| Поріг компресора | −60…0 дБ | −34 дБ |
| Стиснення піків | 1–12 :1 | 3 :1 |
| Підтяжка тихого | 1–4 :1 | 1.5 :1 |
| Атака | 0.5–80 мс | 8 мс |
| Відновлення | 20–800 мс | 180 мс |
| Компенсація гучності | 0–24 дБ | +5 дБ |
| Загальна гучність | −12…+12 дБ | 0 дБ |
| Стеля лімітера | −12…0 дБ | −1 дБ |
| Відновлення лімітера | 10–300 мс | 60 мс |
| Пасстру | увімк / вимк | вимк |

### Приватність

MidForge не збирає, не зберігає на серверах і не передає третім сторонам жодних даних. Аудіо обробляється локально в пам'яті й не записується. У локальному сховищі браузера лишаються тільки твої налаштування, пресети та вибрана мова — їх можна видалити разом із розширенням. Мережевих запитів розширення не виконує. Посилання на сайт автора та на підтримку відкриваються лише за явним натисканням.

### Що далі

- [ ] Публікація в Chrome Web Store
- [ ] Автопресет на кожен сайт
- [ ] Гарячі клавіші для пасстру й пресетів
- [ ] Обмін пресетами між друзями

<a id="en"></a>

## 🇬🇧 English

### What it is

MidForge is a Brave / Chrome extension that levels the sound in your browser: it lifts quiet dubbing and dialogue while gently taming music and explosions. Watch a movie at night without touching the volume knob every two minutes.

Everything is processed locally on your device, in real time. No cloud, no telemetry, no network requests — your audio is never uploaded or recorded.

**Free. No ads. No subscriptions.**

### Features

- 🎬 **Voice forward** — center dialogue gets clearer, side music gets quieter
- 🔊 **Quiet up, loud down** — dubbing stays audible, explosions stop punching your ears
- 🛡 **Overload protection** — no clipping or harshness even in loud scenes
- 🎚 **16 sliders** in four sections: Stage, Equalizer, Dynamics, Output
- 🎛 **5 built-in presets** plus your own, remembered between sessions
- 📊 **Live meters** for compressor, limiter and output level
- 🌐 **Ukrainian and English** — switched instantly, no reload
- 🔒 **Works on sites with protected video** where ordinary equalizers fall silent
- ⚡ **About 10–25 ms of latency** — lips stay in sync

### Install

1. Download `MidForge.zip` from the [Releases](https://github.com/Gold-88/MidForge/releases) page.
2. Unpack it into a permanent folder (for example `E:\MidForge`) — the browser runs it from there, so keep the folder.
3. Open `brave://extensions` or `chrome://extensions`.
4. Enable Developer mode.
5. Click Load unpacked and select the unpacked folder.
6. Pin the MidForge icon to the toolbar (puzzle 🧩 → 📌).

The extension ships as a ready-made package — nothing to build. Coming to the Chrome Web Store soon, then it will be a one-click install.

### Usage

1. Open a tab with video or music.
2. Click the MidForge icon → Enable.
3. Pick a preset or move the sliders — changes are audible immediately.
4. Save your own profile (name + 💾). The last state and the applied preset are remembered automatically.
5. Bypass gives an instant A/B against the original.

### How the sound is processed

<img src="docs/chain.svg" alt="MidForge signal chain" width="100%">

Rumble is removed, the center voice steps forward, the intelligibility band is lifted, quiet parts are pulled up, peaks are softly squeezed, and the limiter holds the ceiling. On a test signal the gap between quiet dialogue and an explosion shrinks from 33 dB to about 7 dB — with no clipping and no harshness.

### Presets

| Preset | What it is for |
| --- | --- |
| Dialog + (default) | Voice forward, explosions tamed — a solid starting point |
| Night mode | Quiet late-night watching: heavy compression, sides pushed down |
| Cinema (gentle) | Soft dynamics, the stage almost untouched — made for movies |
| News / podcast | Maximum speech clarity, rumble and sides cleaned away |
| Neutral | Almost no processing: only the safety limiter is working |

### Parameters

| Parameter | Range | Default |
| --- | --- | --- |
| Low cut (HPF) | 20–250 Hz | 80 Hz |
| Center / voice | −12…+12 dB | +2 dB |
| Sides / music | −24…+6 dB | −2 dB |
| Voice frequency | 800–6000 Hz | 2800 Hz |
| Intelligibility | −6…+12 dB | +3 dB |
| Band width (Q) | 0.5–4 | 1.1 |
| Compressor threshold | −60…0 dB | −34 dB |
| Peak squeeze | 1–12 :1 | 3 :1 |
| Quiet lift | 1–4 :1 | 1.5 :1 |
| Attack | 0.5–80 ms | 8 ms |
| Release | 20–800 ms | 180 ms |
| Makeup gain | 0–24 dB | +5 dB |
| Overall volume | −12…+12 dB | 0 dB |
| Limiter ceiling | −12…0 dB | −1 dB |
| Limiter release | 10–300 ms | 60 ms |
| Bypass | on / off | off |

### Privacy

MidForge does not collect, store on servers, or share any personal data. Audio is processed locally in device memory and never recorded. Only your settings, presets and interface language are kept in the browser's local storage — they disappear when you remove the extension. The extension makes no network requests. Author and support links open only on an explicit user click.

### What's next

- [ ] Chrome Web Store release
- [ ] Per-site automatic presets
- [ ] Hotkeys for bypass and presets
- [ ] Sharing presets with friends

---

<div align="center">

### ☕ Підтримати проєкт / Support the project

<img src="docs/icon.svg" width="72" alt="MidForge">

**MidForge нічого не коштує і нічого не продає.**<br>
*MidForge costs nothing and sells nothing.*

Це просто безкоштовна річ, зроблена для себе й для людей. Якщо вона зробила твоє кіно кращим — кава буде дуже доречі 😉<br>
It is simply a free thing made for myself and for people. If it made your movies better — a coffee is always welcome 😉

<table>
  <tr>
    <td align="center"><b>₿ Bitcoin (BTC)</b></td>
    <td align="center"><b>💳 Monobank</b></td>
  </tr>
  <tr>
    <td align="center"><img src="extension/btc.png" width="180" alt="Bitcoin QR"></td>
    <td align="center"><a href="https://send.monobank.ua/jar/31JuRGNfjW"><img src="extension/qr-code_banka.png" width="180" alt="Monobank jar QR"></a></td>
  </tr>
  <tr>
    <td align="center"><code>3NoUjHyCrVTspf5VNjb3vPMC8N9tJ1A9zY</code></td>
    <td align="center">
      <a href="https://send.monobank.ua/jar/31JuRGNfjW">Відкрити банку / Open the jar ↗</a><br>
      <code>4874 1000 3677 5800</code>
    </td>
  </tr>
</table>

[![GitHub](https://img.shields.io/badge/GitHub-Gold--88%2FMidForge-ffb347?style=flat-square&logo=github&logoColor=black)](https://github.com/Gold-88/MidForge)

<sub>Дякую за підтримку · Thanks for your support 🔥</sub>

<br>

<sub>© 2026 Gold-88 · Безкоштовно / Free</sub>

</div>
