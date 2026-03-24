# Wave — macOS App

## Быстрый старт

### 1. Установи зависимости
```bash
npm install
```

### 2. Запусти для теста
```bash
npm start
```

### 3. Собери .dmg для установки
```bash
npm run build-dmg
```
Готовый файл появится в папке `dist/Wave-1.0.0.dmg`

---

## Иконка приложения

Положи файл `icon.png` (1024×1024 px) в эту папку рядом с `main.js`.

Чтобы сконвертировать в `.icns` для macOS:
```bash
# Создай папку iconset
mkdir icon.iconset

# Сгенерируй все нужные размеры из icon.png
sips -z 16 16     icon.png --out icon.iconset/icon_16x16.png
sips -z 32 32     icon.png --out icon.iconset/icon_16x16@2x.png
sips -z 32 32     icon.png --out icon.iconset/icon_32x32.png
sips -z 64 64     icon.png --out icon.iconset/icon_32x32@2x.png
sips -z 128 128   icon.png --out icon.iconset/icon_128x128.png
sips -z 256 256   icon.png --out icon.iconset/icon_128x128@2x.png
sips -z 256 256   icon.png --out icon.iconset/icon_256x256.png
sips -z 512 512   icon.png --out icon.iconset/icon_256x256@2x.png
sips -z 512 512   icon.png --out icon.iconset/icon_512x512.png
sips -z 1024 1024 icon.png --out icon.iconset/icon_512x512@2x.png

# Конвертируй в .icns
iconutil -c icns icon.iconset
```

---

## Требования
- macOS 10.15+
- Node.js 18+
- Интернет (приложение загружает wavemus1c.fun)
