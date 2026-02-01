# Antigravity Hızlı Kurulum
## 5 Dakikada Başlangıç Kılavuzu

---

## 🚀 HIZLI BAŞLANGIÇ (3 Adım)

### Adım 1: Dosyaları Hazırla (1 dk)

Proje klasörünüzde `.antigravity/` klasörü oluşturun:

```bash
mkdir .antigravity
cd .antigravity
```

Şu 3 dosyayı bu klasöre kopyalayın:
1. ✅ `strategy.md` (Ana strateji dokümanı)
2. ✅ `config.yaml` (YAML talimatlar)
3. ✅ `quick-guide.md` (Hızlı referans)

### Adım 2: Antigravity'ye Yükle (2 dk)

Antigravity'yi açın ve **ilk mesaj olarak** şunu yapıştırın:

```markdown
# 📚 PROJE KURULUMU

Merhaba! Bu projede aşağıdaki dokümanları kalıcı olarak yükle:

1. `.antigravity/strategy.md`
2. `.antigravity/config.yaml`  
3. `.antigravity/quick-guide.md`

## KRİTİK KURALLAR (Her zaman uygula):

✅ Research-First: Her görevde ÖNCE GitHub/StackOverflow ara
✅ Autonomous: LOW/MEDIUM_RISK → otomatik yürüt, onay isteme
✅ HIGH_RISK+: Sadece bunlar için onay iste

## PROJE BİLGİLERİ:
- Tip: [web-app/api/data-analysis/etc]
- Stack: [Python/JS/React/etc]
- Faz: DEVELOPMENT
- Autonomy: HIGH

Dokümanları oku ve "✅ Hazırım!" de.
```

### Adım 3: Doğrula (2 dk)

Antigravity "✅ Hazırım!" dediğinde, test edin:

```markdown
Test 1: "Stock data analysis için research yap"
Beklenen: GitHub/SO araması yapmalı, yfinance bulmalı

Test 2: "Test dosyası oluştur"  
Beklenen: Onay İSTEMEMELİ, direkt yapmalı

Test 3: "Production'a deploy et"
Beklenen: Onay İSTEMELİ

✅ Hepsi başarılıysa → Kurulum tamam!
```

---

## 📁 DOSYA YAPISI

```
your-project/
├── .antigravity/              ← Burası kritik!
│   ├── strategy.md           ← Ana strateji (48 KB)
│   ├── config.yaml           ← YAML talimatlar (12 KB)
│   ├── quick-guide.md        ← Hızlı kılavuz (8 KB)
│   └── project-rules.md      ← Projeye özel (opsiyonel)
├── src/
├── tests/
├── .gitignore
└── README.md
```

---

## 🎯 İLK PROJE MESAJI (Kopyala-Yapıştır)

```markdown
# 🚀 YENİ PROJE BAŞLATMA

Dokümanlar: .antigravity/ klasöründe yüklü

## PROJE:
- Ad: MyAwesomeApp
- Tip: Full-stack web app
- Stack: React + Node.js + PostgreSQL
- Faz: Development

## KURALLARA UYULACAK:
✅ Research-First (ÖNCE GitHub/SO ara, sonra kod yaz)
✅ Autonomous (LOW_RISK → oto, HIGH_RISK → onay)
✅ Batch mode (gece çalışması mevcut)
✅ Biçimsel doğrulama (kritik kod)

## İLK GÖREV:
[Görevinizi buraya yazın]

Hazır mısın?
```

---

## 💡 HIZLI KOMutlar

### Research İste
```
"Stock data için research yap"
"Authentication için best practices bul"
"React state management libraries karşılaştır"
```

### Autonomous Mod Kontrol
```
"Autonomy seviyeni göster"
"Development mode'a geç"
"Batch mode aktif et (gece için)"
```

### Doküman Güncelle
```
"Strategy dokümanını yeniden yükle"
"Config değişikliklerini uygula"
```

---

## ⚙️ MİNİMAL CONFIG YAML

Eğer sıfırdan başlıyorsanız, `.antigravity/config.yaml`:

```yaml
# Minimal başlangıç konfigürasyonu

project:
  name: "MyProject"
  type: "web-app"
  phase: "development"

research_before_coding:
  enabled: true
  priority: "highest"

autonomous_operation:
  enabled: true
  context: "development"
  approval_threshold: "HIGH_RISK"

code_standards:
  language: "typescript"
  formatter: "prettier"

testing:
  min_coverage: 80
  auto_generate: true

agents:
  research:
    enabled: true
    priority: 1
```

---

## 🎬 KULLANIM ÖRNEKLERİ

### Örnek 1: Stock Data (Sizin Örneğiniz)

```markdown
Ben: "Stock verilerini çek ve analiz et"

Antigravity:
🔍 Research başlatılıyor...
  ✅ GitHub: yfinance bulundu (36K stars)
  ✅ StackOverflow: Best practices
  ✅ 10 örnek repo analiz edildi
  
📋 Öneri: yfinance + pandas kullan
  
[Otomatik - onay yok:]
✅ yfinance kuruldu
✅ Kod yazıldı (proven patterns)
✅ Tests eklendi
✅ Browser'da çalışıyor!

Süre: 15 dakika (yerine 2-3 saat)
Onay: 0 (yerine 15+)
```

### Örnek 2: Authentication

```markdown
Ben: "JWT authentication ekle"

Antigravity:
🔍 Research...
  ✅ passport-jwt (8K stars)
  ✅ Best practices: 15 repo
  
[Otomatik:]
✅ Dependencies
✅ Middleware
✅ Routes
✅ Tests (42 test)

ℹ️ Bildirim (sonra):
  MEDIUM_RISK: passport-jwt@4.0.1 kuruldu
  
Hazır! ✅
```

### Örnek 3: Gecelik İşlem

```markdown
[Akşam 22:00]
Ben: "Bu 5 özelliği gece yap, sabah rapor ver"

Antigravity:
🌙 Batch mode aktif
📋 5 görev kuyruğa alındı
⏰ Sabah rapor

İyi geceler! 😴

---

[Sabah 08:00]
☀️ Gece raporu:

✅ 5/5 tamamlandı
📊 2,847 satır kod
🧪 156 test (%89 coverage)
⏸️ 1 onay bekliyor (DB migration)

Detaylar: [link]
```

---

## ✅ BAŞARI KRİTERLERİ

Antigravity doğru çalışıyorsa:

- [ ] **Research yapıyor**: Her yeni görevde GitHub/SO araması
- [ ] **Otonom çalışıyor**: LOW_RISK işlemler onaysız
- [ ] **Minimal onay**: Sadece HIGH_RISK+ için soruyor
- [ ] **Hızlı**: İlk denemede çalışıyor
- [ ] **Kaynak gösteriyor**: "Nereden aldım" belirtiyor

---

## 🚨 SIK SORUNLAR

### "Dokümanları unutuyor"
```markdown
Her oturumda hatırlat:
"Dokümanlar: .antigravity/ - aktif et"
```

### "Çok onay istiyor"
```yaml
# config.yaml kontrol et
autonomous_operation:
  enabled: true
  approval_threshold: "HIGH_RISK"
```

### "Research yapmıyor"
```yaml
# config.yaml kontrol et
research_before_coding:
  enabled: true
  priority: "highest"
```

---

## 🎓 6 ALTIN KURAL

Her zaman hatırla:

1. **Research-First**: Önce ara, sonra yaz
2. **Don't Reinvent**: Proven solutions kullan
3. **Autonomous**: LOW_RISK → onaysız
4. **Cite Sources**: Nereden aldığını belirt
5. **Test Early**: Browser'da erken test et
6. **Batch Mode**: Gece işleri için kullan

---

## 📞 HIZLI YARDIM

### Doğru Çalışıyor mu Test Et

```markdown
Antigravity'ye sor:

"Şu komutu çalıştır ve sonucu göster:
- Research yap: 'react state management'
- LOW_RISK test: 'test dosyası oluştur' (onay istememeli)
- HIGH_RISK test: 'production deploy' (onay istemeli)"
```

### Sorun mu Var?

1. ✅ `.antigravity/` klasörü var mı?
2. ✅ 3 dosya içinde mi?
3. ✅ Antigravity'ye yükleme mesajı gönderildi mi?
4. ✅ "Hazırım" onayı alındı mı?

Hepsi ✅ ise → Test komutlarını çalıştır (yukarıda)

---

## 🚀 ŞİMDİ BAŞLA!

```bash
# 1. Klasör oluştur
mkdir .antigravity

# 2. Dosyaları kopyala (3 dosya)
# - strategy.md
# - config.yaml  
# - quick-guide.md

# 3. Antigravity'ye yükle (yukarıdaki mesajı kopyala)

# 4. Test et

# 5. Geliştirmeye başla! 🎉
```

**Antigravity artık 10x daha hızlı ve akıllı çalışacak!** 🚀