# MidForge
Quiet dialog up front, loud explosions under control. EQ, Mid/Side, compressor and limiter in Rust/WASM.
<div align="center">

<img src="docs/banner.svg" alt="MidForge — кузня звуку / sound forge" width="100%">

<br>

![Version](https://img.shields.io/badge/version-0.4.0-ff7a1a?style=flat-square)
![Rust](https://img.shields.io/badge/Rust-%2B%20WASM-ffb347?style=flat-square&logo=rust&logoColor=black)
![Manifest](https://img.shields.io/badge/Manifest-V3-29d8ff?style=flat-square)
![Browser](https://img.shields.io/badge/Brave-Chrome-46e08c?style=flat-square)
![UI](https://img.shields.io/badge/UI-UA%20%2F%20EN-a78bfa?style=flat-square)
![Telemetry](https://img.shields.io/badge/telemetry-none-46e08c?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-8b94a8?style=flat-square)
[![Stars](https://img.shields.io/github/stars/Gold-88/MidForge?style=flat-square&color=ffc233)](https://github.com/Gold-88/MidForge/stargazers)

**🇺🇦 [Українська](#ua) · 🇬🇧 [English](#en)**

**Тихі діалоги — вперед, гучні вибухи — під контроль.**
**Quiet dialog up front, loud explosions under control.**

</div>

---

## 📸 Скріншоти / Screenshots

<!-- Додай у папку docs/screenshots/ три файли:
     popup-uk.png  — попап українською, обробка увімкнена, активний пресет
     popup-en.png  — той самий попап після перемикання на EN
     support.png   — відкрита панель «Підтримати» (PayPal + Monobank) -->

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/popup-uk.png" width="270" alt="MidForge popup — Ukrainian UI"></td>
    <td align="center"><img src="docs/screenshots/popup-en.png" width="270" alt="MidForge popup — English UI"></td>
    <td align="center"><img src="docs/screenshots/support.png" width="270" alt="MidForge support sheet"></td>
  </tr>
  <tr>
    <td align="center"><sub>🇺🇦 Інтерфейс українською</sub></td>
    <td align="center"><sub>🇬🇧 English interface</sub></td>
    <td align="center"><sub>☕ Підтримати проєкт / Support</sub></td>
  </tr>
</table>

---

<a id="ua"></a>
## 🇺🇦 Українська

### Що це

**MidForge** — розширення для Brave та Chrome, яке вирівнює звук у браузері: підтягує тихий переклад і діалоги та м'яко приборкує музику й вибухи. Уся обробка — чесний DSP на **Rust**, скомпільований у **WebAssembly** і запущений в `AudioWorklet` у реальному часі.

Жодних хмар, жодної телеметрії, жодних мережевих запитів. Звук обробляється в пам'яті й одразу відтворюється.

### Можливості

- 🎚 **16 параметрів** у чотирьох секціях: Сцена, Еквалайзер, Динаміка, Вихід
- 🎬 **Mid/Side** — голос із центру вперед, музика з боків тихіше
- 🔊 **Компресор із підтяжкою тихого** — тихе вгору, піки м'яко вниз, плюс компенсація гучності
- 🛡 **Lookahead-лімітер (5 мс)** із захисним кліпом — без хрипу й перевантаження
- 🎛 **5 готових пресетів** + власні, що запам'ятовуються між сесіями
- 📊 **Живі індикатори** компресора, лімітера й вихідного рівня
- 🌐 **Інтерфейс українською та англійською** — перемикання одразу, без перезавантаження
- 🔒 Працює і на DRM-сайтах, де звичайні еквалайзери замовкають
- 📦 **Нуль залежностей** — ні npm, ні бандлера, ні wasm-bindgen

### Встановлення

1. Завантаж реліз або склонуй репозиторій і збери WASM (нижче).
2. Відкрий `brave://extensions` (або `chrome://extensions`).
3. Увімкни **«Режим розробника»**.
4. **«Завантажити розпаковане розширення»** → вибери папку `extension/`.

### Збірка з джерел

```bash
rustup target add wasm32-unknown-unknown
cargo build --release --target wasm32-unknown-unknown
```

Поклади результат у розширення:

```bash
# Linux / macOS
cp target/wasm32-unknown-unknown/release/brave_audio_tuner.wasm extension/audio_tuner.wasm
```

```powershell
# Windows (PowerShell)
Copy-Item target\wasm32-unknown-unknown\release\brave_audio_tuner.wasm extension\audio_tuner.wasm
```

### Користування

1. Відкрий вкладку з відео чи музикою (http/https).
2. Клікни іконку MidForge → **«Увімкнути»**.
3. Обери пресет або крути повзунки — зміни чути одразу.
4. Свої налаштування збережи як пресет (назва + 💾). Останній стан і вибраний профіль запам'ятовуються автоматично.
5. **«Пасстру»** — миттєве порівняння з оригіналом.

### Ланцюжок обробки

<img src="docs/chain.svg" alt="Ланцюжок обробки MidForge" width="100%">

На синтетичному тесті (тихий діалог 2.5 кГц + гучний вибух) різниця рівнів **33 дБ стискається до ~7 дБ**, стеля −1 дБ витримується жорстко, кліпінгу немає. Затримка ланцюжка ~10–25 мс — для кіно непомітна.

### Параметри

| Параметр | Діапазон | За замовчуванням |
|---|---|---|
| Зріз низів (HPF) | 20–250 Гц | 80 Гц |
| Центр / голос (Mid) | −12…+12 дБ | +2 дБ |
| Боки / музика (Side) | −24…+6 дБ | −2 дБ |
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

### Пресети

| Пресет | Для чого |
|---|---|
| **Діалоги + (базовий)** | Голос вперед, вибухи приборкані — універсальний старт |
| **Нічний режим** | Тихий перегляд уночі: сильне стиснення, боки притиснуті |
| **Кінозал (м'яко)** | М'яка динаміка, сцена майже недоторкана — для кіно |
| **Новини / подкаст** | Максимум розбірливості мови, гул і боки прибрані |
| **Нейтрально** | Майже без обробки: працює лише захисний лімітер |

### Під капотом

```
MidForge/
├── Cargo.toml
├── src/
│   ├── lib.rs                  # Тільки WASM-експорти
│   ├── params.rs               # Id параметрів, діапазони, дефолти
│   ├── dsp/
│   │   ├── biquad.rs           # HPF + peaking (RBJ)
│   │   ├── mid_side.rs         # Центр / боки
│   │   ├── compressor.rs       # Down/up-компресор, soft knee, makeup
│   │   └── limiter.rs          # Lookahead 5 мс + захисний кліп
│   └── chain/
│       └── processor.rs        # Збірка ланцюжка, буфери, метри
├── extension/
│   ├── manifest.json           # MV3 + CSP wasm-unsafe-eval
│   ├── background.js           # Capture, offscreen, збереження, іконка
│   ├── offscreen.html / .js    # Захоплення звуку + AudioContext
│   ├── audio_worklet.js        # Місток Web Audio ↔ WASM
│   ├── popup.html / .css / .js # Інтерфейс
│   ├── params.js / presets.js  # UI-дані параметрів і профілів
│   ├── config.js / i18n.js     # Посилання автора, мовний рушій
│   ├── locales/uk.js / en.js   # Словники інтерфейсу
│   └── _locales/uk|en/         # Назва й опис для браузера та стору
├── tools/make_icons.html       # Генератор іконок і промо для стору
└── docs/                       # Ассети, лістинг, скріншоти
```

**Інженерні рішення:**

- **`tabCapture` + offscreen замість `createMediaElementSource`.** На DRM-сайтах (Widevine/EME) `MediaElementSource` віддає в Web Audio тишу. `tabCapture` бере звук уже після розшифрування — працює всюди.
- **Без `wasm-bindgen`.** Експорт — чисті C-ABI функції: менший бінарник, нуль glue-коду в аудіопотоці.
- **WASM компілюється в offscreen**, а в worklet передається готовий `WebAssembly.Module` — синхронна інстанціація в аудіопотоці надійна.
- **`chrome.storage` недоступний в offscreen** — уся персистенція живе в сервіс-воркері й ходить повідомленнями.
- **Іконка малюється в рантаймі** через `OffscreenCanvas` — у пакеті немає бінарних ассетів.

### Приватність

MidForge не збирає, не зберігає на серверах і не передає третім сторонам жодних даних. Аудіо обробляється локально в пам'яті й не записується. У локальному сховищі браузера лишаються тільки налаштування, власні пресети та вибрана мова. Мережевих запитів розширення не виконує. Посилання на сайт автора та на підтримку відкриваються лише за явним натисканням.

### Плани

- [ ] Публікація в Chrome Web Store
- [ ] Автопресет на кожен сайт
- [ ] Гарячі клавіші для пасстру й пресетів
- [ ] Імпорт пресетів із JSON
- [ ] Даунмікс 5.1 з власною вагою центру

---

<a id="en"></a>
## 🇬🇧 English

### What it is

**MidForge** is a Brave / Chrome extension that levels the sound in your browser: it lifts quiet dubbing and dialogue while gently taming music and explosions. All processing is real DSP written in **Rust**, compiled to **WebAssembly** and running inside an `AudioWorklet` in real time.

No cloud, no telemetry, no network requests. Audio is processed in memory and played back immediately.

### Features

- 🎚 **16 parameters** across four sections: Stage, Equalizer, Dynamics, Output
- 🎬 **Mid/Side** — center voice forward, side music down
- 🔊 **Compressor with quiet lift** — quiet parts up, peaks softly down, plus makeup gain
- 🛡 **Lookahead limiter (5 ms)** with a safety clip — no clipping, no harshness
- 🎛 **5 built-in presets** plus your own, remembered between sessions
- 📊 **Live meters** for compressor, limiter and output level
- 🌐 **Ukrainian and English UI** — switched instantly, no reload
- 🔒 Works on DRM sites where ordinary equalizers fall silent
- 📦 **Zero dependencies** — no npm, no bundler, no wasm-bindgen

### Install

1. Download a release, or clone the repo and build the WASM (below).
2. Open `brave://extensions` (or `chrome://extensions`).
3. Enable **Developer mode**.
4. **Load unpacked** → select the `extension/` folder.

### Build from source

```bash
rustup target add wasm32-unknown-unknown
cargo build --release --target wasm32-unknown-unknown
```

Copy the artifact into the extension:

```bash
# Linux / macOS
cp target/wasm32-unknown-unknown/release/brave_audio_tuner.wasm extension/audio_tuner.wasm
```

```powershell
# Windows (PowerShell)
Copy-Item target\wasm32-unknown-unknown\release\brave_audio_tuner.wasm extension\audio_tuner.wasm
```

### Usage

1. Open a tab with video or music (http/https).
2. Click the MidForge icon → **Enable**.
3. Pick a preset or move the sliders — changes are audible immediately.
4. Save your own profile (name + 💾). The last state and the applied preset are remembered automatically.
5. **Bypass** gives an instant A/B against the original.

### Signal chain

<img src="docs/chain.svg" alt="MidForge signal chain" width="100%">

On a synthetic test (quiet 2.5 kHz dialogue plus a loud explosion) the level gap **shrinks from 33 dB to about 7 dB**, the −1 dB ceiling holds hard, and nothing clips. Chain latency is roughly 10–25 ms — imperceptible for movies.

### Parameters

| Parameter | Range | Default |
|---|---|---|
| Low cut (HPF) | 20–250 Hz | 80 Hz |
| Center / voice (Mid) | −12…+12 dB | +2 dB |
| Sides / music (Side) | −24…+6 dB | −2 dB |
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

### Presets

| Preset | What it is for |
|---|---|
| **Dialog + (default)** | Voice forward, explosions tamed — a solid starting point |
| **Night mode** | Quiet late-night watching: heavy compression, sides pushed down |
| **Cinema (gentle)** | Soft dynamics, the stage almost untouched — made for movies |
| **News / podcast** | Maximum speech clarity, rumble and sides cleaned away |
| **Neutral** | Almost no processing: only the safety limiter is working |

### Under the hood

```
MidForge/
├── Cargo.toml
├── src/
│   ├── lib.rs                  # WASM exports only
│   ├── params.rs               # Parameter ids, ranges, defaults
│   ├── dsp/
│   │   ├── biquad.rs           # HPF + peaking (RBJ)
│   │   ├── mid_side.rs         # Center / sides matrix
│   │   ├── compressor.rs       # Down/up compressor, soft knee, makeup
│   │   └── limiter.rs          # 5 ms lookahead + safety clip
│   └── chain/
│       └── processor.rs        # Chain assembly, buffers, meters
├── extension/
│   ├── manifest.json           # MV3 + CSP wasm-unsafe-eval
│   ├── background.js           # Capture, offscreen, persistence, icon
│   ├── offscreen.html / .js    # Tab audio capture + AudioContext
│   ├── audio_worklet.js        # Web Audio ↔ WASM bridge
│   ├── popup.html / .css / .js # Interface
│   ├── params.js / presets.js  # UI data for parameters and profiles
│   ├── config.js / i18n.js     # Author links, language engine
│   ├── locales/uk.js / en.js   # UI dictionaries
│   └── _locales/uk|en/         # Browser and store name/description
├── tools/make_icons.html       # Store icon and promo generator
└── docs/                       # Assets, listing, screenshots
```

**Engineering notes:**

- **`tabCapture` + offscreen instead of `createMediaElementSource`.** On DRM sites (Widevine/EME) a `MediaElementSource` feeds silence into Web Audio. `tabCapture` takes the audio after decryption, so it works everywhere.
- **No `wasm-bindgen`.** Exports are plain C-ABI functions: a smaller binary and zero glue code in the audio thread.
- **WASM is compiled in the offscreen document** and the ready `WebAssembly.Module` is transferred to the worklet — synchronous instantiation in the audio thread is reliable.
- **`chrome.storage` is unavailable in offscreen documents** — all persistence lives in the service worker and travels by messages.
- **The toolbar icon is drawn at runtime** with `OffscreenCanvas`, so the package carries no binary assets.

### Privacy

MidForge does not collect, store on servers, or share any personal data. Audio is processed locally in device memory and never recorded. Only settings, user presets and the interface language are kept in the browser's local storage. The extension makes no network requests. Author and support links open only on an explicit user click.

### Roadmap

- [ ] Chrome Web Store release
- [ ] Per-site automatic presets
- [ ] Hotkeys for bypass and presets
- [ ] Preset import from JSON
- [ ] 5.1 downmix with a custom center weight

---

<div align="center">

## ☕ Підтримати проєкт / Support the project

<img src="docs/icon.svg" width="72" alt="MidForge">

**MidForge безкоштовний, без реклами й трекерів.**
**MidForge is free, with no ads and no trackers.**

Якщо він зробив твоє кіно кращим — кава буде дуже доречі 😉
If it made your movies better — a coffee is always welcome 😉

[![PayPal](https://img.shields.io/badge/PayPal-Donate-29d8ff?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/donate?business=afinys%40yahoo.com&currency_code=USD&item_name=MidForge)

**💳 Monobank**

```
4441 1110 4765 4532
```

<br>

[![Codeberg](https://img.shields.io/badge/Codeberg-gold88-46e08c?style=flat-square&logo=codeberg&logoColor=white)](https://codeberg.org/gold88/)
[![GitHub](https://img.shields.io/badge/GitHub-Gold--88%2FMidForge-ffb347?style=flat-square&logo=github&logoColor=black)](https://github.com/Gold-88/MidForge)

<sub>Дякую за підтримку · Thanks for your support 🔥</sub>

<br>

<sub>License: MIT · Made with Rust, WebAssembly and a lot of coffee</sub>

</div>
