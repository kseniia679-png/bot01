# bot01

## Hoststack

Luo Hoststackissa background worker ja aseta käynnistyskomennoksi:

```sh
python projekti/app.py
```

Lisää ympäristömuuttuja `BOT_TOKEN` Telegram-botin tokenilla. Riippuvuudet
asennetaan juuren `requirements.txt`-tiedostosta. `Procfile` sisältää saman
workerin käynnistyskomennon alustoille, jotka tunnistavat Procfile-määrityksen.