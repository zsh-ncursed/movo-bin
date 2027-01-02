# movo-bin

AUR-пакет [movo-bin](https://aur.archlinux.org/packages/movo-bin) — предсобранный
Wayland-клиент HDRezka. Бинарник собирает **этот репозиторий**: GitHub Actions
сам берёт исходники форка upstream с исправлениями (`zsh-ncursed/movo`,
содержащего все релизы `sachesi/movo` плюс фиксы, ещё не вышедшие наверх),
компилирует их, упаковывает в Arch-пакет, install-тестирует его (`pacman -U`)
и прикладывает к релизу этого репозитория как `movo-<ver>-1-x86_64.pkg.tar.zst`.

Локальная сборка на машине пользователя не нужна: `PKGBUILD` просто распаковывает
этот артефакт из релизов `zsh-ncursed/movo-bin`.

## CI/CD

`.github/workflows/aur.yml` каждые 30 минут опрашивает новые релизы
`zsh-ncursed/movo` (+ ручной запуск через `workflow_dispatch`). При новой
версии:

1. собирает `movo` из исходников `zsh-ncursed/movo` (`packaging/aur/PKGBUILD`,
   контейнер `archlinux:base-devel`) и install-тестирует пакет (`pacman -U`);
2. публикует готовый `movo-<ver>-1-x86_64.pkg.tar.zst` в релиз этого репозитория;
3. обновляет корневой `PKGBUILD` (wrapper: распаковка артефакта), заполняет
   `sha256sums`, генерирует `.SRCINFO`;
4. коммитит обновлённые `PKGBUILD` и `.SRCINFO` обратно в этот репозиторий;
5. пушит их в AUR-пакет `movo-bin`.

## Требуется (secrets)

В настройках репозитория (Settings → Secrets → Actions):

- `AUR_SSH_KEY` — приватный SSH-ключ, публичная часть которого добавлена в AUR-аккаунт
  для пуша `movo-bin`.

## Установка

```
yay -S movo-bin
```
