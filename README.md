# 🌊 HYDRA - Akıllı Su Yönetim Sistemi

## Backend & Frontend Entegrasyon Kılavuzu

### 🚀 Hızlı Başlangıç

#### 1. Backend Sunucusunu Başlat
```bash
cd backend1
npm start
```

Sunucu şu adreste çalışacak: **http://localhost:5000**

#### 2. Frontend'i Aç
Tarayıcınızda şu adresi açın:
```
http://localhost:5000/index.html
```

veya doğrudan:
```
http://localhost:5000
```

### ✅ Entegre Edilen Özellikler

#### 1. **Demo Talep Formu**
- ✅ Frontend form → Backend API bağlantısı
- ✅ `POST /api/demo/request` endpoint'i
- ✅ MongoDB'ye otomatik kayıt
- ✅ Başarı/Hata mesajları
- ✅ Loading state (spinner)

**Test:**
- `#demo-request` bölümüne git
- Formu doldur
- "Demo İste" butonuna tıkla
- Veritabanına kaydedilecek! 🎉

#### 2. **AI Forecast Chart (Aylık Tüketim)**
- ✅ Backend'den gerçek veri çekme
- ✅ `GET /api/consumption/monthly` endpoint'i
- ✅ Chart.js ile görselleştirme
- ✅ Fallback: Backend yoksa varsayılan veri

**API Response:**
```json
{
  "success": true,
  "data": {
    "labels": ["Oca 2025", "Şub 2025", ...],
    "datasets": [
      { "label": "Gerçek Tüketim", "data": [450, 520, ...] },
      { "label": "AI Tahmini", "data": [460, 530, ...] }
    ]
  }
}
```

#### 3. **Dashboard (Canlı Veri)**
- ✅ Gerçek zamanlı dashboard verileri
- ✅ `GET /api/consumption/dashboard` endpoint'i
- ✅ Her 5 saniyede otomatik güncelleme
- ✅ Toplam cihaz, tüketim, sızıntı sayıları

**Dashboard Endpoint:**
```
GET http://localhost:5000/api/consumption/dashboard
```

### 📡 Aktif API Endpoint'leri

| Endpoint | Method | Açıklama |
|----------|--------|----------|
| `/` | GET | Ana sayfa (index.html) |
| `/api/health` | GET | Sunucu sağlık kontrolü |
| `/api/demo/request` | POST | Demo talebi kaydet |
| `/api/demo/requests` | GET | Tüm talepleri listele |
| `/api/consumption/monthly` | GET | Aylık tüketim + AI tahmin |
| `/api/consumption/dashboard` | GET | Dashboard özet veriler |
| `/api/water-data/process` | POST | IoT sensör verisi kaydet |
| `/api/water-data/stats/:deviceId` | GET | Cihaz istatistikleri |

### 🧪 Test Senaryoları

#### Test 1: Demo Form
1. http://localhost:5000/index.html açın
2. Sayfayı aşağı kaydırın → "Demo İste" bölümü
3. Formu doldurun
4. "Demo İste" butonuna tıklayın
5. **Sonuç:** Veritabanına kaydedildi! ✅

#### Test 2: AI Chart
1. Sayfa yüklendiğinde otomatik olarak grafik yüklenir
2. Backend'den veri çekilir
3. **Kontrol:** Console'da "✅ AI Forecast verisi backend'den yüklendi" mesajı görünür

#### Test 3: Dashboard
1. Canlı Veri bölümüne bakın
2. Her 5 saniyede değerler güncellenir
3. **Kontrol:** Console'da "✅ Dashboard verisi güncellendi" mesajı

### 🗄️ Veritabanı Kurulumu

#### MongoDB Bağlantısı
`.env` dosyasını düzenleyin:

```env
# Lokal MongoDB
MONGODB_URI=mongodb://localhost:27017/hydra

# veya MongoDB Atlas (Cloud)
MONGODB_ATLAS_URI=mongodb+srv://username:password@cluster.mongodb.net/hydra
```

#### Test Verisi Oluştur
```bash
cd backend1
npm run test:water-flow
```

Bu komut:
- ✅ Test kullanıcısı oluşturur
- ✅ Test cihazı oluşturur
- ✅ Normal tüketim verisi ekler
- ✅ Sızıntı testi yapar
- ✅ Gece saati sızıntı testi yapar

### 📦 Klasör Yapısı

```
Deneme_Projem/
├── index.html              ← Frontend (Ana Sayfa)
├── backend1/
│   ├── server.js           ← Express Server
│   ├── .env                ← Ortam Değişkenleri
│   ├── package.json
│   ├── models/
│   │   ├── User.js
│   │   ├── Device.js
│   │   ├── Usage.js
│   │   └── DemoRequest.js
│   ├── routes/
│   │   ├── demoRoutes.js
│   │   ├── consumptionRoutes.js
│   │   └── waterFlowRoutes.js
│   ├── controllers/
│   │   ├── consumptionController.js
│   │   └── waterFlowController.js
│   ├── middleware/
│   │   ├── errorHandler.js
│   │   └── authMiddleware.js
│   └── scripts/
│       └── testWaterFlow.js
```

### 🔧 Sorun Giderme

#### Problem 1: "CORS Error"
**Çözüm:** Server.js'de CORS ayarları zaten yapılandırıldı. Eğer hala sorun varsa:
```javascript
// server.js içinde
app.use(cors({ origin: '*' })); // Geliştirme için
```

#### Problem 2: "Cannot GET /api/..."
**Çözüm:** Sunucu çalışıyor mu kontrol edin:
```bash
curl http://localhost:5000/api/health
```

#### Problem 3: "MongoDB connection failed"
**Çözüm:** 
1. MongoDB kurulu mu? → [MongoDB Compass](https://www.mongodb.com/products/compass) indir
2. `.env` dosyasındaki MONGODB_URI doğru mu?

#### Problem 4: "Chart görünmüyor"
**Çözüm:** 
1. Console'u açın (F12)
2. Hata mesajlarını kontrol edin
3. Backend çalışıyor mu: http://localhost:5000/api/consumption/monthly

### 🎨 Özelleştirme

#### API Base URL Değiştirme
`index.html` içinde tüm `fetch()` çağrılarında:
```javascript
// Varsayılan
fetch('http://localhost:5000/api/...')

// Production için
fetch('https://api.hydrapremium.com/api/...')
```

#### Chart Görünümünü Özelleştirme
`index.html` → `initAIForecastChart` fonksiyonu:
```javascript
borderColor: '#fbbf24',  // Renk değiştir
tension: 0.38,           // Eğri yumuşaklığı
borderWidth: 3,          // Çizgi kalınlığı
```

### 📊 Performans

- ⚡ Dashboard: 5 saniyede bir güncelleme
- ⚡ Chart: Sayfa yüklendiğinde 1 kez
- ⚡ Demo Form: Anlık kayıt (async)

### 🔐 Güvenlik

- ✅ Helmet.js - HTTP başlık güvenliği
- ✅ Rate Limiting - DDoS koruması (100 req/15dk)
- ✅ CORS - Origin kontrolü
- ✅ Input validation - Mongoose şema doğrulama
- ✅ Error handling - Merkezi hata yönetimi

### 📞 Destek

Sorun mu yaşıyorsunuz? Console'u (F12) açın ve hata mesajlarını kontrol edin.

**Backend Logları:**
```bash
cd backend1
npm start
# Terminal'de logları göreceksiniz
```

---

**🎉 Tebrikler!** Backend ve Frontend tamamen entegre edildi. Artık tam işlevsel bir IoT su yönetim sisteminiz var!
