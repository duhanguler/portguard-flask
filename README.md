# PortGuard

Belirlenen IP ve portların erişilebilirliğini periyodik olarak kontrol eden, sonuçları SQLite veritabanına kaydeden ve kapalı portlarda Telegram bildirimi gönderen Flask uygulaması.

## Özellikler

- 10 saniye aralıklarla TCP port kontrolü
- SQLite tabanlı kullanıcı girişi ve durum kaydı (`logs.db`)
- Chart.js ile uptime grafiği
- Kapalı port tespitinde Telegram bot bildirimi
- Docker ve Docker Compose desteği

## Kurulum

1. Repoyu klonlayın ve bağımlılıkları kurun:

```bash
git clone https://github.com/duhanguler/portguard-flask.git
cd portguard-flask
pip install -r requirements.txt
```

2. İzlenecek hedefleri `config.json` dosyasında tanımlayın:

```json
[
  {
    "ip": "8.8.8.8",
    "ports": [53, 443]
  },
  {
    "ip": "1.1.1.1",
    "ports": [80, 443]
  }
]
```

3. Telegram bildirimleri için `app.py` içindeki `TELEGRAM_BOT_TOKEN` ve `TELEGRAM_CHAT_ID` değerlerini kendi bot bilgilerinizle güncelleyin.

4. Uygulamayı başlatın:

```bash
python app.py
```

## Docker ile Çalıştırma

```bash
docker compose -f Docker-compose.yml up --build -d
```

Uygulama `http://localhost:5000` adresinde açılır.

## Varsayılan Giriş Bilgileri

- Kullanıcı adı: `admin`
- Şifre: `admin`

## Lisans

[MIT](LICENSE)
