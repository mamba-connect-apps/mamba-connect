<p align="center"><img src="images/icon.png" width="96" alt=""></p>
<h1 align="center">Mamba Connect</h1>
<p align="center">Приложение для серверов Mamba: вход по ключу, подключение одной кнопкой.<br>
<a href="https://mamba-connect.app">mamba-connect.app</a> · <a href="#english">English</a></p>

## Скачать

| Устройство | Файл |
| --- | --- |
| **Windows** 10 и 11, 64 бита | [**Скачать .exe**](https://github.com/mamba-connect-apps/mamba-connect/releases/latest/download/mamba-connect-windows.exe) |
| **Android** 7 и новее | [**Скачать .apk**](https://github.com/mamba-connect-apps/mamba-connect/releases/latest/download/mamba-connect-android.apk) |
| **Android TV**, приставки и старые телефоны | [**Скачать .apk**](https://github.com/mamba-connect-apps/mamba-connect/releases/latest/download/mamba-connect-android-tv.apk) |
| **Linux**: Ubuntu, Debian, Mint | [**Скачать .deb**](https://github.com/mamba-connect-apps/mamba-connect/releases/latest/download/mamba-connect-linux.deb) |
| **Linux**: Fedora, Alma, Rocky | [**Скачать .rpm**](https://github.com/mamba-connect-apps/mamba-connect/releases/latest/download/mamba-connect-linux.rpm) |
| **Linux**: Arch, Manjaro | [**Скачать .pkg.tar.zst**](https://github.com/mamba-connect-apps/mamba-connect/releases/latest/download/mamba-connect-linux.pkg.tar.zst) |
| **iPhone**, **Mac**, **Apple TV** | Скоро |

Все версии — в разделе [Releases](https://github.com/mamba-connect-apps/mamba-connect/releases).

<p align="center"><img src="images/ru-01.jpg" width="240" alt="Главный экран"> &nbsp; <img src="images/ru-02.jpg" width="240" alt="Выбор локации"></p>

## Как установить

**Windows.** Запустите файл. Если появится синее окно «Система Windows защитила ваш компьютер», нажмите «Подробнее» → «Выполнить в любом случае»: у установщика пока нет цифровой подписи. Один раз Windows спросит разрешение на изменения.

**Android.** Откройте скачанный файл и разрешите установку из этого источника. Если на телефоне файл не ставится, возьмите тот, что для Android TV и старых телефонов.

**Linux.** В папке со скачанным файлом:

```sh
sudo apt install ./mamba-connect-linux.deb            # Ubuntu, Debian, Mint
sudo dnf install ./mamba-connect-linux.rpm            # Fedora, Alma, Rocky
sudo pacman -U ./mamba-connect-linux.pkg.tar.zst      # Arch, Manjaro
```

Затем откройте приложение и вставьте ключ из [бота в Telegram](https://t.me/mamba_vpn_bot). Подробнее — [инструкция на сайте](https://mamba-connect.app/docs/start).

## Проверить файл

Контрольные суммы SHA-256 лежат рядом с файлами каждой версии: [SHA256SUMS.txt](https://github.com/mamba-connect-apps/mamba-connect/releases/latest/download/SHA256SUMS.txt).

```powershell
Get-FileHash .\mamba-connect-windows.exe    # Windows
```

```sh
sha256sum mamba-connect-linux.deb           # Linux
```

Если сумма не совпала, не устанавливайте файл.

## Помощь

[Поддержка в Telegram](https://t.me/mambavpnsupport) · [Коды ошибок](https://mamba-connect.app/docs/errors) · [Конфиденциальность](https://mamba-connect.app/privacy)

Ключ доступа присылайте только в поддержку.

---

## English

Mamba Connect is the app for the Mamba servers: sign in with your key, connect with one button.

| Device | File |
| --- | --- |
| **Windows** 10 and 11, 64-bit | [**Download .exe**](https://github.com/mamba-connect-apps/mamba-connect/releases/latest/download/mamba-connect-windows.exe) |
| **Android** 7 or later | [**Download .apk**](https://github.com/mamba-connect-apps/mamba-connect/releases/latest/download/mamba-connect-android.apk) |
| **Android TV**, TV boxes and older phones | [**Download .apk**](https://github.com/mamba-connect-apps/mamba-connect/releases/latest/download/mamba-connect-android-tv.apk) |
| **Linux**: Ubuntu, Debian, Mint | [**Download .deb**](https://github.com/mamba-connect-apps/mamba-connect/releases/latest/download/mamba-connect-linux.deb) |
| **Linux**: Fedora, Alma, Rocky | [**Download .rpm**](https://github.com/mamba-connect-apps/mamba-connect/releases/latest/download/mamba-connect-linux.rpm) |
| **Linux**: Arch, Manjaro | [**Download .pkg.tar.zst**](https://github.com/mamba-connect-apps/mamba-connect/releases/latest/download/mamba-connect-linux.pkg.tar.zst) |
| **iPhone**, **Mac**, **Apple TV** | Coming soon |

**Windows** may show “Windows protected your PC”: choose “More info”, then “Run anyway”. The installer has no digital signature yet. On **Android**, allow installing from this source. For **Linux**, use the commands above.

[Guide](https://mamba-connect.app/en/docs/start) · [Support in Telegram](https://t.me/mambavpnsupport) · [Privacy](https://mamba-connect.app/en/privacy)

<sub>This repository holds the release files, not the source code. The app includes [Xray-core](https://github.com/XTLS/Xray-core) (MPL 2.0).</sub>
