# Antigravity Doküman Yükleme ve Yapılandırma Kılavuzu
## Tüm Yazılım Projelerinde Kullanılmak Üzere

---

## 📚 YÜKLENECEK DOKÜMANLAR

### 1. Ana Strateji Dokümanı
**Dosya**: `Google Antigravity - Gelişmiş Yetenekler ve Otonom Yazılım Geliştirme Stratejisi.md`

**İçerik**:
- Teknik mimari
- Biçimsel doğrulama (Vericoding)
- RISE (Recursive IntroSpEction)
- Gödel Agent (öz-gelişim)
- IACT (dinamik ajan ağacı)
- OLRA döngüsü
- Research-first yaklaşımı
- Otonom çalışma sistemi
- Güvenlik katmanları
- Sürekli öğrenme

### 2. YAML Talimat Dosyası
**Dosya**: `antigravity-config.yaml`

**İçerik**:
- Research-before-coding konfigürasyonu
- Autonomous operation ayarları
- Agent orchestration kuralları
- Prompt şablonları
- Guardrails ve güvenlik
- Meta konfigürasyon
- Örnek workflow'lar

### 3. Hızlı Başlangıç Kılavuzu
**Dosya**: `Research-First-Autonomous-Quick-Guide.md`

**İçerik**:
- Temel prensipler
- Gerçek dünya örnekleri
- Sorun giderme
- Kontrol listeleri

### 4. Teknik Rapor (İsteğe Bağlı)
**Dosya**: `Antigravity Yazılım Geliştirme Otonomlaştırma Stratejileri.pdf`

**İçerik**:
- Akademik/teknik detaylar
- Araştırma bulguları
- Metrikler ve kanıtlar

---

## 🎯 YÜKLEME YÖNTEMLERİ

### Yöntem 1: Proje Başlangıcında Bağlam Oluşturma (ÖNERİLEN)

#### Adım 1: Dokümanları Hazırla

Proje klasöründe bir `.antigravity` klasörü oluştur:

```
your-project/
├── .antigravity/
│   ├── strategy.md                    # Ana strateji
│   ├── config.yaml                    # YAML talimatlar
│   ├── quick-guide.md                 # Hızlı kılavuz
│   └── project-specific-rules.md      # Projeye özel kurallar (opsiyonel)
├── src/
├── tests/
└── README.md
```

#### Adım 2: Antigravity'ye İlk Talimat

Antigravity'yi açtığınızda **ilk mesaj olarak** şunu yazın:

```markdown
# Proje Başlangıç Talimatları

Merhaba! Bu proje için aşağıdaki dokümanları oku ve KALICI OLARAK HAFIZADA TUT.
Bu talimatlar tüm proje boyunca geçerli olacak.

## Yüklenecek Dokümanlar:

1. `.antigravity/strategy.md` - Ana geliştirme stratejisi
2. `.antigravity/config.yaml` - Sistem konfigürasyonu ve talimatlar
3. `.antigravity/quick-guide.md` - Hızlı referans kılavuzu

## Kritik Talimatlar:

### DAIMA UYGULA:
- ✅ Her görev başında RESEARCH yap (GitHub/StackOverflow/Package registries)
- ✅ Mevcut çözümleri bul, adapte et, yeniden icat etme
- ✅ Risk seviyesine göre otonom çalış (LOW_RISK → otomatik yürüt)
- ✅ Sadece HIGH_RISK+ işlemler için onay iste
- ✅ Browser'da erken ve sık test et
- ✅ Biçimsel doğrulama kullan (kritik kod için)

### ASLA YAPMA:
- ❌ Araştırma yapmadan direkt kod yazma
- ❌ Her küçük işlem için onay isteme
- ❌ Proven solutions varken sıfırdan yazma
- ❌ Kaynak belirtmeden kod kopyalama

## Proje Bağlamı:

Proje Türü: [WEB_APP / API / DATA_ANALYSIS / vb.]
Tech Stack: [Python, JavaScript, React, vb.]
Faz: [DEVELOPMENT / STAGING / PRODUCTION]

Autonomy Level: HIGH (development phase)
Approval Threshold: HIGH_RISK only

## Dokümanları oku ve "Dokümanlar yüklendi, kurallara uyacağım" diye onay ver.
```

#### Adım 3: Antigravity Onayı

Antigravity dokümanları okuyup şöyle bir yanıt vermeli:

```
✅ Dokümanlar başarıyla yüklendi ve kalıcı hafızaya alındı.

📋 Yüklenen Dokümanlar:
- Strategy.md (48 KB) - Ana geliştirme stratejisi
- Config.yaml (12 KB) - Sistem konfigürasyonu  
- Quick-guide.md (8 KB) - Hızlı referans

🎯 Aktif Kurallar:
- Research-First: ENABLED
- Autonomy Level: HIGH
- Approval Threshold: HIGH_RISK+
- Context: DEVELOPMENT

✅ Tüm kurallara uyacağım. Hazırım!
```

---

### Yöntem 2: Knowledge Base Özelliğini Kullanma

Antigravity'nin "Knowledge Base" özelliği varsa:

#### Adım 1: Knowledge Base'e Ekle

```
Settings → Knowledge Base → Add Documents

Ekle:
- strategy.md
- config.yaml  
- quick-guide.md

Tag: "core-rules", "always-apply", "project-wide"
```

#### Adım 2: Auto-Apply Ayarı

```yaml
Knowledge Base Settings:
  Auto-apply to all conversations: TRUE
  Priority: HIGHEST
  Override other rules: FALSE
```

---

### Yöntem 3: Her Oturum Başında Hatırlatma

Eğer Antigravity dokümanları unutuyorsa, her oturum başında:

```markdown
# Kısa Hatırlatma

Dokümanları hatırla:
- .antigravity/strategy.md
- .antigravity/config.yaml

Özellikle:
1. Research-first (ÖNCE GitHub/SO ara)
2. Autonomous operation (LOW/MEDIUM_RISK → oto)
3. Batch mode mevcut (gecelik çalışma)
```

---

## 🔧 PROJE-SPESİFİK KURALLAR

Her proje için `.antigravity/project-specific-rules.md` oluştur:

```markdown
# [Proje Adı] - Özel Kurallar

## Proje Detayları
- **Tip**: Web Application
- **Stack**: React + Node.js + PostgreSQL
- **Aşama**: Development

## Özel Kısıtlamalar
- PostgreSQL 14+ kullan (15 değil)
- ESLint Airbnb config zorunlu
- Test coverage min %85
- API response time < 200ms

## Kullanılması Gereken Kütüphaneler
- State management: Zustand (Redux değil)
- HTTP client: Axios
- UI components: Material-UI v5
- Testing: Jest + React Testing Library

## Kullanılmaması Gerekenler
- ❌ Class components (sadece functional)
- ❌ moment.js (date-fns kullan)
- ❌ lodash (native JS tercih et)

## API Standartları
- RESTful endpoints
- JWT authentication
- Rate limiting: 100 req/min
- Error format: RFC 7807

## Dosya Yapısı
```
src/
├── components/     # React components
├── hooks/         # Custom hooks
├── services/      # API services
├── utils/         # Utilities
└── tests/         # Test files
```

## Git Workflow
- Branch naming: feature/xxx, bugfix/xxx
- Commit format: Conventional Commits
- PR requires: 2 approvals + CI pass

## Deployment
- Staging: Auto deploy on main
- Production: Manual approval required
```

---

## 📝 YAML KONFİGÜRASYON ÖRNEĞİ

`.antigravity/config.yaml`:

```yaml
# Bu dosya TÜM geliştirme sürecinde geçerlidir
# Güncellendiğinde Antigravity'e bildirin

project:
  name: "MyAwesomeApp"
  type: "full-stack-web"
  phase: "development"
  
# RESEARCH - Her zaman ilk adım
research_before_coding:
  enabled: true
  priority: "highest"
  sources:
    - github
    - stackoverflow
    - npm
    - official_docs
  min_quality:
    github_stars: 50
    so_votes: 10
    npm_downloads: 10000

# AUTONOMY - Akıllı onay yönetimi  
autonomous_operation:
  enabled: true
  context: "development"
  approval_threshold: "HIGH_RISK"
  batch_mode_available: true

# CODE STANDARDS
code_standards:
  language: "typescript"
  style_guide: "airbnb"
  formatter: "prettier"
  linter: "eslint"
  
# TESTING
testing:
  framework: "jest"
  min_coverage: 85
  types: ["unit", "integration", "e2e"]
  run_on: ["commit", "pre-push"]

# SECURITY
security:
  scan_on_commit: true
  dependency_check: true
  secrets_detection: true
  
# AGENT CONFIGURATION
agents:
  research:
    enabled: true
    priority: 1
    run_before: ["architect", "code_generator"]
  
  code_generator:
    enabled: true
    use_research_findings: true
    
  testing:
    enabled: true
    auto_generate: true
    
# GUARDRAILS
guardrails:
  prompt_level: true
  model_level: true
  action_level: true
  infrastructure_level: true
  
# LEARNING
continuous_learning:
  enabled: true
  store_patterns: true
  cross_project_sharing: true
```

---

## 🎬 KULLANIM SENARYOLARI

### Senaryo 1: Yeni Proje Başlatma

```markdown
Ben: "Yeni bir e-ticaret projesi başlatıyoruz"

[Dokümanları yükle - Yöntem 1]

Antigravity:
✅ Dokümanlar yüklendi
🔍 Research başlatılıyor...
  - E-commerce frameworks (Shopify, Medusa, Saleor)
  - Payment integration patterns
  - Shopping cart best practices
📋 Research tamamlandı

Öneri:
- Backend: Medusa.js (modern, TypeScript, 12K stars)
- Frontend: Next.js + Tailwind
- Payment: Stripe (proven integration patterns)
- Cart: Redis-based session

Devam edeyim mi?

Ben: "Evet, devam et"

Antigravity:
[Otomatik, onay istemeden:]
✅ Proje yapısı oluşturuldu
✅ Dependencies kuruldu
✅ Config dosyaları hazırlandı
✅ Test setup tamamlandı
✅ Git initialized

[Onay ister:]
🔒 HIGH_RISK: Production database oluşturayım mı?
```

---

### Senaryo 2: Mevcut Projede Yeni Özellik

```markdown
Ben: "Kullanıcı profil fotoğrafı yükleme özelliği ekle"

Antigravity:
[Otomatik research:]
🔍 GitHub'da benzer implementasyonlar aranıyor...
  - multer + sharp pattern (500+ repos)
  - S3 upload strategies
  - Image optimization best practices
  
📋 Research sonucu:
- Library: multer + sharp + aws-sdk
- Pattern: Multer → Sharp resize → S3 upload
- Caching: CloudFront
- 15+ working example bulundu

[Otomatik implementasyon:]
✅ Dependencies eklendi (LOW_RISK → oto)
✅ Upload middleware yazıldı
✅ Image processing service oluşturuldu
✅ S3 integration yapıldı
✅ Tests eklendi (35 test case)
✅ API documentation güncellendi

[Bildirim - sonradan:]
ℹ️ MEDIUM_RISK işlem tamamlandı:
   - multer@1.4.5-lts.1 kuruldu
   - sharp@0.33.0 eklendi
   - 4 config değişikliği yapıldı

✅ Özellik hazır! Staging'de test edebilirsiniz.
```

---

### Senaryo 3: Gecelik Batch İşlemi

```markdown
Ben: "Bu 5 özellik üzerinde gece boyunca çalış, sabah rapor ver"

Antigravity:
🌙 Batch Mode aktif
⚙️ Autonomy: MAXIMUM
📋 Görevler: 5
⏰ Çalışma: 22:00 - 06:00

Sadece CRITICAL işlemler için duracağım.
Sabah detaylı rapor alacaksınız.

İyi geceler! 😴

---

[Ertesi sabah, 08:00]

Antigravity:
☀️ Günaydın! Gece raporu:

✅ TAMAMLANAN (5/5):
1. User authentication refactor
   - JWT → OAuth2 migration
   - 45 test added, all pass
   - Documentation updated
   
2. Search functionality
   - ElasticSearch integration
   - Proven patterns from 8 GitHub repos
   - Performance: 50ms avg response
   
3. Email notifications
   - SendGrid integration
   - Template system
   - Queue system (Bull)
   
4. Admin dashboard
   - Charts (Recharts)
   - Real-time updates (Socket.io)
   - 92% test coverage
   
5. API rate limiting
   - Redis-based limiter
   - Tiered limits
   - Monitoring integrated

📊 İstatistikler:
- Toplam kod: 2,847 satır
- Testler: 156 (coverage %89)
- Dependencies: 12 eklendi
- Commits: 15
- Research: 23 repo incelendi

⏸️ ONAY BEKLEYENLER (1):
- Production database migration (CRITICAL)
  Detaylar: [link]

🎯 Hazır:
- Tüm özellikler staging'de deploy
- Test sonuçları: %100 pass
- No security issues
- Performance benchmarks OK

Onayınızla production'a deploy edebilirim!
```

---

## 🔄 DOKÜMAN GÜNCELLEMELERI

### Doküman Değiştiğinde

```markdown
Ben: "Strategy dokümanını güncelledim, yeniden yükle"

Antigravity:
🔄 Doküman güncelleniyor...
📋 .antigravity/strategy.md yeniden okunuyor...

Değişiklikler:
- Research timeout: 5dk → 3dk
- Autonomy threshold: HIGH_RISK → MEDIUM_RISK (daha otonom)
- Yeni ajan: PerformanceAgent eklendi

✅ Güncellemeler uygulandı
🎯 Yeni kurallara göre çalışıyorum
```

---

## 📋 KONTROL LİSTESİ

Dokümanlar doğru yüklenmiş mi?

```
□ .antigravity/ klasörü oluşturuldu
□ strategy.md dosyası mevcut
□ config.yaml dosyası mevcut
□ quick-guide.md dosyası mevcut
□ project-specific-rules.md oluşturuldu (varsa)

Antigravity'de test et:
□ "Research yap: stock data analysis" → GitHub/SO araması yapıyor mu?
□ "Test dosyası ekle" → Onay istemiyor mu? (LOW_RISK)
□ "Production'a deploy et" → Onay istiyor mu? (HIGH_RISK)
□ "Batch mode" aktif edilebiliyor mu?

Davranışlar doğru mu:
□ Her yeni özellik için otomatik research yapıyor
□ LOW_RISK işlemleri otomatik yapıyor
□ HIGH_RISK işlemler için onay istiyor
□ Research bulgularını cite ediyor
□ Browser'da test ediyor
```

---

## 🚨 SORUN GİDERME

### "Dokümanları unutuyor"

**Çözüm 1**: Her oturumda hatırlat
```
"Hatırla: .antigravity/ dokümanları aktif"
```

**Çözüm 2**: Knowledge Base kullan (kalıcı)

**Çözüm 3**: Her mesajda referans ver
```
"Strategy.md'ye göre, önce research yap"
```

### "Hala çok onay istiyor"

**Kontrol et**:
```yaml
autonomous_operation:
  enabled: true  # ✅ TRUE olmalı
  approval_threshold: "HIGH_RISK"  # ✅ Doğru seviye
  context: "development"  # ✅ Context doğru
```

**Test et**:
```
"Test dosyası oluştur" → Onay istememeli
"Production deploy" → Onay istemeli
```

### "Research yapmıyor"

**Kontrol et**:
```yaml
research_before_coding:
  enabled: true  # ✅ TRUE olmalı
  priority: "highest"  # ✅ En yüksek

agent_types:
  - name: "research"
    priority: 1  # ✅ İlk sırada
```

---

## 💡 EN İYİ PRATİKLER

### 1. Dokümanları Versiyon Kontrolünde Tut

```bash
git add .antigravity/
git commit -m "Add Antigravity configuration"
```

### 2. Takım ile Paylaş

```markdown
# README.md'ye ekle

## Antigravity Kullanımı

Bu proje Antigravity ile geliştirilmektedir.

Başlamak için:
1. Antigravity'yi aç
2. Bu komutu çalıştır:
   "Load configurations from .antigravity/"
3. Dokümanları onayla
4. Geliştirmeye başla!

Kurallar: `.antigravity/strategy.md`
```

### 3. Periyodik Güncelleme

```
Aylık olarak:
- Research bulgularını review et
- Başarılı pattern'leri dokümana ekle
- Anti-pattern'leri güncelle
- Metrik ve hedefleri ayarla
```

### 4. Proje Şablonu Oluştur

```
project-template/
├── .antigravity/
│   ├── strategy.md
│   ├── config.yaml
│   └── quick-guide.md
├── .gitignore
└── README.md

Her yeni proje bu template'ten başlasın!
```

---

## 🎯 ÖZET

### Yükleme Adımları (Hızlı)

1. **Klasör oluştur**: `.antigravity/`
2. **Dokümanları kopyala**: `strategy.md`, `config.yaml`, `quick-guide.md`
3. **Antigravity'ye yükle**: "Load from .antigravity/, apply to all sessions"
4. **Doğrula**: "Research yap" komutuyla test et
5. **Başla**: Artık akıllı ve otonom çalışıyor!

### Temel Mesaj

```markdown
Her proje başında Antigravity'ye:

"Merhaba! .antigravity/ klasöründeki tüm dokümanları oku.
Bu kurallar proje boyunca geçerli.
Research-first + autonomous operation modunda çalış.
Hazır olunca 'Dokümanlar yüklendi' de."
```

**Antigravity artık akıllı, otonom ve tutarlı çalışacak!** 🚀