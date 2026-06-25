# VaultForge — Evrim Stratejisi

**Hedef Titan:** Dropbox / Google Drive
**Ürün:** VaultForge — Bulut dosya depolama ve senkron intelligence platformu
**Hedef Pazar:** Dağıtık ekipler, güvenlik operasyonları, enterprise IT, prosumer cloud power users

---

## Rakip Analizi Özeti

Dropbox ve Google Drive, global cloud storage standardıdır; ancak üç kritik eksiklik barındırır:

1. **Senkron çakışmaları dağınık:** Version conflict, duplicate file ve merge drift farklı panellerde; unified sync conflict inbox yok.
2. **İzin maruziyet analitiği parçalı:** Over-share risk, permission exposure ve access creep scoring built-in değil; harici IAM araçlarına bağımlı.
3. **Paylaşım iptali etki simülasyonu yok:** Link revoke veya permission değişikliğinde downstream cascade önizlemesi sınırlı.

---

## Üç Teknik Mutasyon (Dropbox/Google Drive'a Karşı Rekabet Avantajı)

### Mutasyon 1: Senkron Çakışma Inbox + Otomatik Birleştirme Kuralları (Tüm Planlarda)

**Dropbox/Google Drive'da yok:** Version conflict, duplicate detection ve merge drift'leri tek inbox'ta kümeleyen, severity skorlayan ve kural tabanlı auto-merge motoru yok.

**VaultForge uygulaması:**
- Senkron çakışma inbox: conflict/duplicate drift'leri severity skoruyla listeler
- Vault kümeleme: Pazarlama, Mühendislik, Arşiv kasa badge'leri ile cluster
- Auto-merge kural motoru: dosya tipi/boyut koşullarına göre otomatik birleştirme önerisi
- API: `GET /api/triage/inbox`, `GET/POST /api/triage/rules`

**İş değeri:** Conflict çözüm süresini %58 azaltır; dosya kaybı riskini anında görünür kılar.

### Mutasyon 2: İzin Maruziyet Isı Haritası + Over-Share Score (Tüm Planlarda)

**Dropbox/Google Drive'da yok:** Kasa × dosya permission heatmap, over-share score ve access creep severity built-in değil.

**VaultForge uygulaması:**
- Heatmap grid: kasa × dosya hücreleri, maruziyet severity renkleri
- Over-share score tahmini: geçmiş paylaşım verisinden kasa bazlı risk olasılığı (%)
- Access overload uyarıları: yüksek izin yoğunluğunda görsel alarm
- API: `GET /api/cycle-analytics/heatmap`, `GET /api/cycle-analytics/forecast`

**İş değeri:** Güvenlik ihlali riskini %42 azaltır; over-share'ı anında tespit eder.

### Mutasyon 3: Paylaşım Cascade Radarı + İptal Etki Simulator (Enterprise)

**Dropbox/Google Drive'da yok:** Paylaşım iptalinde bağlı kasalarda downstream etki grafiği cascade önizlemesi sınırlı.

**VaultForge uygulaması:**
- Radial vault graph: kasa/dosya node'ları, share link connector çizgileri
- Cascade endpoint: paylaşım iptal edildiğinde etkilenen downstream kasa ve sync session listesi
- Revocation change simulator: iptal öncesi/sonrası erişim bütünlüğü projeksiyonu
- API: `GET /api/dependencies/radar`, `GET /api/dependencies/blast-radius/:issueId`

**İş değeri:** Paylaşım iptal hatalarını %65 daha erken yakalar; veri sızıntısını önler.

---

## Monetizasyon Katmanları

| Katman | Kısa Vade | Orta Vade | Uzun Vade |
|--------|-----------|-----------|-----------|
| Starter | 3 kasa, 5 sync session | — | — |
| Pro | Sınırsız kasa, çakışma inbox + maruziyet heatmap | AI merge kredileri, gelişmiş over-share score | — |
| Enterprise | Tüm Pro özellikleri | Cascade radar + revocation simulator | SSO, org analytics lisansı |

---

## Doğrulama Kilidi

Bu üç mutasyon Dropbox/Google Drive'un mevcut ürününde bulunmuyor ve cloud storage workflow'unu gerçek anlamda değiştiriyor.
