# kenk-video-tools

Набор PowerShell-скриптов для обработки видео и создания слайд-шоу с помощью ffmpeg.

## Скрипты

### `reels-download-title.ps1`
Скачивает Instagram Reels через **yt-dlp** и накладывает на видео водяной знак с @handle автора.

- Для вертикальных видео — размытый фон (как в `vertical-blur-bg.ps1`) + @handle в нижнем левом углу
- Для горизонтальных — пэддинг до заданного разрешения + @handle
- Автоматически определяет ориентацию и rotation-теги (iPhone)
- Опционально склеивает все обработанные видео в один файл (`-ConcatOutput`, `-SkipConcat`)

**Зависимости:** yt-dlp, ffmpeg, ffprobe (в PATH)

```
.\reels-download-title.ps1 -UrlsFile 'D:\urls.txt' [-OutDir D:\out] [-Width 1920] [-Height 1080] [-FontFile '...\arialbd.ttf'] [-ConcatOutput compiled.mp4] [-SkipConcat]
```

---

### `slideshow.ps1`
Создаёт видео-слайдшоу из набора фотографий с эффектом **Ken Burns** (зум/панорамирование) и переходами **xfade**.

- Поддерживает: jpg, jpeg, png, webp, bmp, **heic** (автоконвертация во временный JPG)
- Случайный порядок (или `-Ordered`)
- Случайный выбор из 4 типов Ken Burns (наезд, отъезд, панорама влево/вправо)
- Авто-размытие фона, если соотношение сторон фото сильно отличается от целевого
- Настраиваемая длительность, переходы, разрешение, fps, seed

**Зависимости:** ffmpeg, ffprobe (в PATH)

```
.\slideshow.ps1 -Photos D:\папка\с\фото [-Out slideshow.mp4] [-Duration 4] [-Transition 1] [-Width 1920] [-Height 1080] [-Seed 42] [-Ordered]
```

---

### `vertical-blur-bg.ps1`
Преобразует вертикальные (портретные) видео в горизонтальный формат, добавляя размытый фон по бокам.

- Автоопределение ориентации (включая iPhone rotation metadata — Display Matrix / tag rotate)
- Горизонтальные видео пропускаются
- Пропускает уже обработанные файлы (по суффиксу)
- Копирует аудиодорожку без пережатия

**Зависимости:** ffmpeg, ffprobe (в PATH)

```
.\vertical-blur-bg.ps1 -Path 'D:\видео' [-Width 1920] [-Height 1080] [-BlurSigma 20] [-Suffix '-blurbg']
```

## Общие требования

- Windows PowerShell 5.1+
- ffmpeg / ffprobe (установка: `winget install ffmpeg`)
- Для `reels-download-title.ps1` дополнительно: yt-dlp
