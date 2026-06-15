# AraloneClan — Web Sitesi & Kontrol Paneli

**Proje Adı:** AraloneClan Sunucu Yönetim Sistemi  
**Durum:** ✅ v3.1 Tamamlandı — Tüm bileşenler çalışır durumda  
**Son Test:** JS hata yok (Playwright onaylı — index, 404, maintenance tümü temiz)

---

## 🏗️ Proje Yapısı

```
index.html               → Ana site (T-Hook accordion, ürünler, bağlantı)
css/style.css            → Ana site stilleri (accordion, pw modal, haber kartları, üye istatistikleri)
js/main.js               → Ana site JS (toggleThookAcc, copyPanelSecret, koruma sistemi)
js/background.js         → Canvas animasyonlu arka plan
hesap/index.html         → Kullanıcı paneli (v3 profesyonel)
hesap/hesap.css          → Panel stilleri (v3 tam)
hesap/hesap.js           → Panel mantığı (v3 tam)
hesap/hata.html          → Hata sayfası
404.html                 → Koyu tema 404 hata sayfası (standalone)
maintenance.html         → Koyu tema bakım modu sayfası (standalone, geri sayım)
```

---

## 🔐 Admin Hesabı

| Alan | Değer |
|------|-------|
| Kullanıcı Adı | `xPantik` |
| Şifre | `335544` |
| Bakiye | 1.000.000 ₺ |
| Kredi | 1.000.000 |
| E-posta | xpantik@araloneclan.com |

---

## 🌐 Erişim URL'leri

| Sayfa | Yol |
|-------|-----|
| Ana Sayfa | `/index.html` |
| Kullanıcı Paneli | `/hesap/index.html` |
| Hata Sayfası | `/hesap/hata.html` |

---

## ✅ Tamamlanan Özellikler

### Ana Site (`index.html`)
- [x] T-Hook fiyatlandırma accordion (4 paket, ilki açık)
- [x] SATINAL butonları hesap paneline yönlendiriyor
- [x] Canvas animasyonlu arka plan

### Hesap Sistemi (`hesap/`)
- [x] **Kayıt** — Ad, soyad, kullanıcı adı, e-posta, şifre doğrulama
- [x] **Giriş** — Kullanıcı adı veya e-posta ile
- [x] **Admin hesabı** — xPantik/335544, 1M ₺, 1M kredi
- [x] localStorage tabanlı kalıcı veri

### Dashboard v3 (7 Sekme)

#### 📊 Dashboard
- [x] 6 istat kartı (Aktif Sunucu, Toplam, Bakiye, Oyuncu, RAM, CPU)
- [x] Sistem bilgisi paneli (uptime, ping, son giriş, CS/TS adresleri)
- [x] 6 hızlı işlem butonu
- [x] Sunucu özet listesi
- [x] Inline Bakiye Yükle (kart görsel + form + 10sn doğrulama sayacı)

#### 🖥️ Sunucularım
- [x] Sunucu kartları (IP, durum pill, RAM/CPU, kalan gün, oyuncu)
- [x] Başlat / Durdur / Restart / Yönet / Sil butonları
- [x] Filtre: Tümü / Çevrimiçi / Çevrimdışı

#### 🛒 Sunucu Satın Al
- [x] 5 Minecraft paketi (120/180/220/300/365₺, 12 aylık)
- [x] 9 CS 1.6 & TS3 ürünü (dönem seçimli modal)
- [x] Yetersiz bakiye koruması
- [x] MC satın alma modalı → sunucu oluşturma

#### ⚙️ Oyun Yönetim Paneli (8 Alt Sekme)
- [x] **Genel** — CPU/RAM/Disk progress bar, sunucu info grid, başlat/durdur/restart
- [x] **Yönetim** — Sunucu adı, MOTD, slot, gamemode, zorluk, versiyon + 6 toggle switch + admin/mod yönetimi
- [x] **Oyuncular** — Online liste (kick/ban), banlı liste (unban), whitelist yönetimi
- [x] **Plugin/Mod** — Liste, aktif/pasif toggle, sil, .jar yükle, arama
- [x] **Dosyalar** — Breadcrumb dosya gezgini, kod editörü (textarea), dosya/klasör oluştur
- [x] **Konsol** — Renkli terminal çıktısı, komut geçmişi (↑↓), list/stop/say/op/kick/ban/help
- [x] **Loglar** — 5 sekme (sunucu/oyuncu/admin/hata/komutlar)
- [x] **Yedek** — Manuel yedek, otomatik toggle, yedek listesi (geri yükle)

#### 🎫 Destek Talepleri
- [x] Ticket formu (başlık, kategori, açıklama)
- [x] Ticket listesi (durum pill: açık/beklemede/yanıtlandı/kapalı)
- [x] Ticket detay modalı + yanıt thread'i

#### 👤 Hesap Ayarları
- [x] Profil fotoğrafı (dosya yükle veya URL)
- [x] Kullanıcı adı stili (Normal/Rainbow/Fire/Neon/Gold/Pulse)
- [x] Hesap bilgileri düzenleme
- [x] Şifre değiştirme

#### 🔐 Güvenlik
- [x] IP giriş logları
- [x] Aktif oturumlar listesi
- [x] 2FA toggle (aktif/pasif)
- [x] Hesap geçici kilitleme

---

## 💾 Veri Modeli

### localStorage Keys

| Anahtar | Açıklama |
|---------|----------|
| `ac_users` | Kayıtlı kullanıcı dizisi |
| `ac_session` | Aktif oturum `{userId}` |
| `ac_admin_data` | Admin kullanıcı verisi |
| `aralone-theme` | Tema tercihi (dark/light) |

### Kullanıcı Objesi

```javascript
{
  id, firstName, lastName, username, email, password,
  balance, credits, avatar, avatarFrame, usernameStyle,
  registeredAt, isAdmin,
  mcServers: [{
    id, name, packageId, ip, port, version, status,
    maxPlayers, onlinePlayers, ramTotal, ramUsed, cpuUsed, disk,
    motd, gamemode, difficulty,
    whitelist, pvp, onlineMode, cmdBlocks, nether, spawnProtection,
    plugins: [{name, version, active}],
    bans: [{name, reason, at}],
    whitelist_players: [],
    admins: [{name, role}],
    startedAt, expiresAt, backups: [{at}], logs: []
  }],
  purchases: [{productId, productName, periodLabel, months, paidAmount, startedAt, expiresAt}],
  tickets: [{id, title, category, desc, status, createdAt, messages:[{from,text,at}]}],
  loginHistory: [{at, action, ip}],
  purchaseHistory: [{at, productName, amount}],
  settingsHistory: [{at, action}],
  ipLogs: [{at, ip, action}]
}
```

### MC Paketleri

| ID | Ad | RAM | Fiyat/Yıl |
|----|-----|-----|----------|
| mc-1 | Başlangıç | 1 GB | 120 ₺ |
| mc-2 | Standart | 2 GB | 180 ₺ |
| mc-3 | Profesyonel | 4 GB | 220 ₺ |
| mc-4 | İş Paketi | 6 GB | 300 ₺ |
| mc-5 | Kurumsal | 8 GB | 365 ₺ |

---

## 🧪 Test Durumu

- **Son Playwright testi:** ✅ Başarılı — Sıfır JS hatası
- **6 verbose mesaj:** Tarayıcı form/autocomplete tavsiyeleri (hata değil)
- **Tarayıcı uyumluluğu:** Modern Chrome/Firefox/Edge

---

## 🔧 Düzeltilen Hatalar

| Hata | Çözüm |
|------|-------|
| `hesap.js:787` — `|` operatörü (bitwise OR) ternary yerine kullanılmış | `?:` ile düzeltildi |
| `hesap.js:888` — `LOG_DATA.cmd` dizisinde bozuk string literal | Tırnak işaretleri düzeltildi |
| `hesap.css` v3 stilleri eksikti | Kapsamlı v3 CSS eklendi (~550 satır) |

---

## 📋 Önerilen Sonraki Adımlar

1. **Responsive test** — Mobil cihazlarda sidebar ve GM panel testi
2. **Frame sistemi entegrasyonu** — Oyun panelinde profil frame gösterimi
3. **Canlı tick** — `setInterval` ile CPU/RAM değerlerini simüle et
4. **Notification sistemi** — Destek talebi yanıtlandığında badge
5. **İndirme butonu** — Yedek dosyası simüle indir (Blob API)
