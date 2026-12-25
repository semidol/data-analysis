# draw.io из командной строки

Машина: Ubuntu 24.04, arm64, без прав root. draw.io системно не установлен: всё распаковано в домашний каталог, а экспорт идёт через обертку `drawio`, которая сама поднимает виртуальный дисплей Xvfb.

## Что установлено и где

| Путь | Что это |
|---|---|
| `~/.local/opt/drawio/root/opt/drawio/drawio` | draw.io desktop 31.4.5 (arm64), распакованный из `.deb` |
| `~/.local/opt/drawio/libs/debs/` | скачанные `.deb` недостающих библиотек (GTK 3, Mesa, Xvfb и др.) |
| `~/.local/opt/drawio/libs/root/` | те же пакеты, распакованные через `dpkg -x` |
| `~/.local/opt/drawio/libs/root/usr/bin/Xvfb.local` | копия Xvfb с путем к `xkbcomp`, пропатченным с `/usr/bin` на `/tmp/xkb` |
| `/tmp/xkb/xkbcomp` | ссылка на распакованный `xkbcomp`; обертка пересоздает ее при каждом запуске |
| `~/.local/bin/drawio` | обертка; эталонная копия — `tools/drawio/drawio` в этом репозитории |

Обертка задает `LD_LIBRARY_PATH` и `GSETTINGS_SCHEMA_DIR` на распакованные библиотеки, запускает `Xvfb.local :99`, если он еще не работает, и ждет появления сокета `/tmp/.X11-unix/X99`. Затем она запускает draw.io с `--no-sandbox --disable-gpu` и отфильтровывает шум в stderr (сообщения о dbus и SSL).

## Экспорт в PNG

```bash
cd thesis/NIR2
drawio -x -f png -s 2 -o report/images/26-network-local.png diagrams/26-network-local.drawio
```

- `-s 2` — масштаб 2, для печати на A4 этого достаточно; используем его для всех схем.
- Первый запуск после перезагрузки занимает на пару секунд дольше: поднимается Xvfb.
- Для многостраничного файла страница выбирается ключом `-p <номер>` (нумерация с 1).

Соглашения `thesis/NIR2`:

- исходники — `diagrams/<имя>.drawio`;
- картинки — `report/images/<имя>.png`, имя совпадает с исходником;
- изменения, внесенные в чужую или ранее одобренную схему, — в `diagrams/<имя>.md`;
- координаты существующих элементов не трогаем, после правки XML обязательно перевыгружаем PNG и смотрим результат.

## Установка с нуля

Команды восстановлены по фактическому состоянию. Версии пакетов — Ubuntu 24.04 (noble) на момент установки; `apt download` скачает актуальные.

1. draw.io desktop:

```bash
BASE=~/.local/opt/drawio
mkdir -p "$BASE/libs/debs" "$BASE/libs/root" ~/.local/bin
cd /tmp
curl -LO https://github.com/jgraph/drawio-desktop/releases/download/v31.4.5/drawio-arm64-31.4.5.deb
dpkg -x drawio-arm64-31.4.5.deb "$BASE/root"
```

2. Недостающие библиотеки (без root: `apt download` + `dpkg -x`):

```bash
cd "$BASE/libs/debs"
apt download \
  gsettings-desktop-schemas libasound2t64 libatk-bridge2.0-0t64 libatk1.0-0t64 libatspi2.0-0t64 \
  libcairo-gobject2 libcairo2 libcolord2 libcups2t64 libdatrie1 libdrm-amdgpu1 libdrm2 libelf1t64 \
  libepoxy0 libfontenc1 libgbm1 libgdk-pixbuf-2.0-0 libgl1-mesa-dri libgl1 libglib2.0-bin libglvnd0 \
  libglx-mesa0 libglx0 libgtk-3-0t64 libgtk-3-common libllvm20 libpango-1.0-0 libpangocairo-1.0-0 \
  libpangoft2-1.0-0 libpixman-1-0 libsensors5 libthai0 libwayland-client0 libwayland-cursor0 \
  libwayland-egl1 libxcb-dri2-0 libxcb-dri3-0 libxcb-glx0 libxcb-present0 libxcb-randr0 libxcb-sync1 \
  libxcb-xfixes0 libxcomposite1 libxcursor1 libxdamage1 libxfixes3 libxfont2 libxi6 libxinerama1 \
  libxkbcommon0 libxkbfile1 libxrandr2 libxshmfence1 libxxf86vm1 libz3-4 mesa-libgallium \
  x11-xkb-utils xkb-data xvfb
for deb in *.deb; do dpkg -x "$deb" "$BASE/libs/root"; done

LIBS="$BASE/libs/root"
LD_LIBRARY_PATH="$LIBS/usr/lib/aarch64-linux-gnu" \
  "$LIBS/usr/bin/glib-compile-schemas" "$LIBS/usr/share/glib-2.0/schemas"
```

Если draw.io при запуске сообщает `error while loading shared libraries: libXXX.so`, найти пакет можно командой `apt-file search libXXX.so` (или на packages.ubuntu.com) и докачать его так же.

3. Патч Xvfb. Xvfb вызывает компилятор раскладки `xkbcomp` по жестко прошитому пути `/usr/bin`, а системного `xkbcomp` нет. Строка заменяется на `/tmp/xkb` той же длины (8 байт), поэтому бинарник не ломается:

```bash
cd "$LIBS/usr/bin"
cp Xvfb Xvfb.local
sed -i 's|/usr/bin|/tmp/xkb|' Xvfb.local
strings Xvfb.local | grep -x /tmp/xkb   # проверка: строка заменена
cmp -l Xvfb Xvfb.local | wc -l          # должно отличаться не более 8 байт
```

Ссылку `/tmp/xkb/xkbcomp` создавать вручную не нужно: это делает обертка.

4. Обертка:

```bash
cp tools/drawio/drawio ~/.local/bin/drawio
chmod +x ~/.local/bin/drawio
```

`~/.local/bin` должен быть в `PATH`.

5. Проверка:

```bash
drawio -x -f png -s 2 -o /tmp/test.png thesis/NIR2/diagrams/26-network-local.drawio
file /tmp/test.png   # PNG image data, 3642 x 1508
```

## Типичные проблемы

| Симптом | Причина и решение |
|---|---|
| `drawio: Xvfb did not start on :99` | Дисплей `:99` занят чужим процессом или остался «висячий» `/tmp/.X99-lock`. Проверить `pgrep -a Xvfb`, удалить lock-файл, повторить |
| В stderr Xvfb «Could not invoke xkbcomp», у draw.io ошибки клавиатуры | Нет ссылки `/tmp/xkb/xkbcomp` (очищен `/tmp`). Обертка восстанавливает ее сама; при ручном запуске Xvfb — `mkdir -p /tmp/xkb && ln -sf $LIBS/usr/bin/xkbcomp /tmp/xkb/xkbcomp` |
| `error while loading shared libraries` | Не хватает библиотеки, см. шаг 2 |
| Ошибки GSettings / «No schemas installed» | Не скомпилированы схемы: выполнить `glib-compile-schemas` из шага 2 |
| Сообщения про dbus, `ssl_client_socket`, GPU | Безвредный шум Electron без графической сессии; обертка их фильтрует, на результат не влияют |
| Команда отработала, а PNG старый или не создан | Проверить путь после `-o` и что файл `.drawio` не сжат с ошибкой; открыть результат и сравнить с исходником |
| Кириллица отображается квадратами | Нет шрифтов в системе; draw.io использует системные шрифты (сейчас установлены и работают) |
