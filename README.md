# CinemaCore (Forge 1.20.1, Windows)

## Сборка на GitHub
1. Зарегистрируйся на github.com, нажми New repository и создай репозиторий.
2. Нажми "uploading an existing file" и перетащи ВСЁ содержимое этой папки (вместе с .github). Commit changes.
3. Если .github не загрузилась: Add file -> Create new file, имя .github/workflows/build.yml, вставь текст файла.
4. Открой вкладку Actions, дождись зелёной галочки (если запуска нет: build -> Run workflow).
5. Открой запуск, внизу в Artifacts скачай cinemacore-mod. Внутри готовый .jar.

## Своё видео
Положи MP4 (H.264 + AAC) в src/main/resources/assets/cinemacore/videos/ (имя латиницей, без пробелов).
Через сайт GitHub можно загружать файлы до 25 МБ. Без своего видео соберётся тестовый intro.mp4.

## Установка
Один и тот же .jar в папку mods на сервер и каждому игроку.

## Команды (нужны права оператора)
/cinema list
/cinema play intro  [игроки]
/cinema stop  [игроки]

Пропуск по ESC: config/cinemacore-common.toml, allowSkip = true (на сервере).
