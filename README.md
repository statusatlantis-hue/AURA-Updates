# AURA Updates

Публичный канал обновлений Android-приложения AURA.

## Канал обновлений

После настройки публикации GitHub Actions здесь будут размещаться:

- `latest.json` — метаданные последней стабильной версии;
- APK последнего релиза — в Releases.

Формат `latest.json`:

```json
{
  "versionName": "0.5.1",
  "versionCode": 49,
  "apkUrl": "https://github.com/statusatlantis-hue/AURA-Updates/releases/download/v0.5.1/AURA-0.5.1.apk",
  "sha256": "<64-character-lowercase-sha256>"
}
```

Пока публикация не настроена, приложение не должно считать этот пример действующим обновлением.
