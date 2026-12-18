# movo-bin

AUR-пакет [movo-bin](https://aur.archlinux.org/packages/movo-bin) — предсобранный
Wayland-клиент HDRezka, бинарник которого собирает **upstream** (`sachesi/movo`)
в своём GitHub Actions (archlinux:base-devel, с install-тестом `pacman -U`) и
прикладывает к каждому релизу как `movo-<ver>-1-x86_64.pkg.tar.zst`.

Локальная сборка не нужна: `PKGBUILD` просто распаковывает этот артефакт.

## CI/CD

`.github/workflows/aur.yml` каждые 30 минут опрашивает новые релизы upstream
(+ ручной запуск через `workflow_dispatch`). При новой версии:

1. поднимает `pkgver` в `PKGBUILD`, обновляет `sha256sums` (updpkgsums),
   генерирует `.SRCINFO`;
2. собирает и install-тестирует пакет (download + unpack + `pacman -U`);
3. коммитит обновлённый `PKGBUILD` и `.SRCINFO` обратно в этот репозиторий;
4. пушит их в AUR.

## Требуется (secrets)

В настройках репозитория (Settings → Secrets → Actions):

- `AUR_SSH_KEY` — приватный SSH-ключ, публичная часть которого добавлена в AUR-аккаунт
  для пуша `movo-bin`.

## Установка

```
yay -S movo-bin
```
