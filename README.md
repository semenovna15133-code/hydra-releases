# Hydra VPN — релизы

Здесь публикуются установочные файлы **Hydra VPN** для Android, Windows, Linux и роутеров OpenWrt. Проще всего скачать с сайта **https://hydra-vpn.pro** — он сам предложит файл для вашего устройства. Исходный код хранится отдельно.

Серверы: Финляндия, Германия, Нидерланды. Приложение само выбирает рабочий сервер и способ подключения (AmneziaWG, AIVPN) и переходит на другой, если один недоступен.

## Какой файл скачать

| Файл | Для каких телефонов |
|---|---|
| `hydra-client-X.Y.Z-arm64.apk` | почти все современные телефоны — **берите этот** |
| `hydra-client-X.Y.Z-arm32.apk` | старые телефоны (если arm64 не устанавливается) |
| `hydra-client-X.Y.Z-x86_64.apk` | эмуляторы и редкие планшеты |

### Windows и Linux (релизы `linux-v…`)

| Файл | Для чего |
|---|---|
| `hydra-vpn-setup_X.Y.Z_amd64.exe` | Windows 7–11, 64 бит — **берите этот** |
| `hydra-vpn-setup_X.Y.Z_386.exe` | Windows 7–11, 32 бит |
| `hydra-vpn_X.Y.Z_amd64.deb` | Ubuntu, Debian, Mint: `sudo apt install ./hydra-vpn_*.deb` |
| `hydra-vpn_X.Y.Z_arm64.deb` | Linux на ARM (Raspberry Pi и др.) |

Рядом с каждым файлом лежит файл `.sha256` — контрольная сумма для проверки целостности.

### Роутеры OpenWrt (релизы `openwrt-v…`)

Hydra VPN ставится прямо на роутер с OpenWrt и пускает через VPN только заблокированные в России
ресурсы (YouTube, Instagram, X, Discord и др.) и те, что вы добавили сами. Остальной трафик идёт
напрямую через провайдера. Управление — в LuCI: **VPN → Hydra VPN**.

| Файл | Для каких роутеров |
|---|---|
| `hydra-openwrt-X.Y.Z-mipsel_24kc.tar.gz` | большинство роутеров на MT7621 — **берите этот, если сомневаетесь** |
| `hydra-openwrt-X.Y.Z-mips_24kc.tar.gz` | MIPS big-endian |
| `hydra-openwrt-X.Y.Z-arm_cortex-a7.tar.gz` | ARMv7 |
| `hydra-openwrt-X.Y.Z-aarch64_generic.tar.gz` | ARM64 |
| `hydra-openwrt-X.Y.Z-x86_64.tar.gz` | OpenWrt на x86_64 |

Узнайте архитектуру: `cat /etc/openwrt_release | grep DISTRIB_ARCH`. Установка (по SSH на роутере):

```
mkdir -p /tmp/hydra-openwrt
tar -xzf hydra-openwrt-X.Y.Z-<архитектура>.tar.gz -C /tmp/hydra-openwrt
cd /tmp/hydra-openwrt && sh install.sh
```

Роутер перезагружать не нужно. Подробная инструкция: https://hydra-vpn.pro/vpn-dlya-openwrt

## Обновления

Приложение само проверяет новые версии здесь (Настройки → «Проверить обновления») и предлагает установить.

## Предупреждение Play Защиты

Приложение распространяется не через Google Play, и Play Защита пока его «не знает». При установке она может:

- **предложить проверить приложение** («Отправить приложение на проверку?» / «Проверить приложение») — **соглашайтесь**: проверка занимает несколько секунд и помогает Google быстрее признать Hydra VPN безопасным для всех;
- **предупредить о неизвестном приложении** — нажмите «Подробнее» → «Всё равно установить».

Hydra VPN не читает SMS, уведомления и экран, не использует специальные возможности (accessibility) — только VPN и сеть.
