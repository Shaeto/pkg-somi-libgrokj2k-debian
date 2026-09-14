# Grok JPEG-2000 Codec

Правила для построения deb пакета Grok JPEG-2000 Codec [Grok Image Compression](https://github.com/GrokImageCompression/grok)

⚠️**Обратите внимание:** Это специализированная сборка предназначенная для использования в составе проекта СОМИ.

## Инструкция по сборке

```bash
git clone https://git@git.sourcecraft.dev/evgeny-sabelskiy/pkg-somi-libgrokj2k-debian.git
cd pkg-somi-libgrokj2k-debian
make deb
```

сборка пакета бинарные файлы в котором подписаны утилитой bsign (Astra Linux)

```bash
git clone https://git@git.sourcecraft.dev/evgeny-sabelskiy/pkg-somi-libgrokj2k-debian.git
cd pkg-somi-libgrokj2k-debian
make deb DH_BSIGN_KEYID=08E9ECFC334FED3DCA67E85AA888E8D1CAA3E532 DH_BSIGN_PASS_FILE=~/.secret/codesign_key.psw
```

## Лицензирование / Licensing

* **Оригинальный код Grok:** Распространяется на условиях **GNU AGPLv3**.

Используя данную сборку, вы соглашаетесь с условиями лицензии.
Текст GNU AGPLv3 доступен по ссылке https://www.gnu.org/licenses/licenses.html#AGPL
