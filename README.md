<h1 align="center">FinMets</h1>
<p align="center"><strong>BIST hisse araştırması ve portföy takibi</strong></p>
<p align="center">
  <a href="#ürün">Ürün</a> ·
  <a href="#sistem-mimarisi">Sistem mimarisi</a> ·
  <a href="#teknik-skorun-yayınlanması">Analiz akışı</a> ·
  <a href="#teknoloji-yığını">Teknoloji yığını</a>
</p>

Borsa İstanbul’da bir hisseyi değerlendirirken fiyat, şirket finansalları, sektör ve KAP verilerini birlikte incelemek gerekir. FinMets bu araştırmayı tek ekranda toplar. Kullanıcı, gördüğü analizin **hangi döneme ait olduğunu ve ne zaman yayımlandığını** da takip edebilir.

## Ürün

| Araştırma alanı | Uygulamada ne görülebilir? |
| :--- | :--- |
| **Hisse keşfi** | Hisse araması, teknik tarama ve her hisse için analiz sayfası |
| **Teknik analiz** | Tamamlanmış fiyat verisinden hesaplanan 0–10 skor, skor bileşenleri ve veri zamanı |
| **Temel analiz** | Yayımlanmış finansal dönemler için şirket göstergeleri ve kategori sonuçları |
| **Sektör ve makro görünüm** | 28 endeksin kendi teknik görünümü ve üye şirketlere dayanan temel görünümü. Makro bağlam için 13 ayrı gösterge. |
| **KAP ve bildirimler** | Hisseyle ilişkili KAP açıklamaları ve tanımlı koşullara göre uygulama içi bildirimler |
| **İzleme listesi ve portföy** | Takip edilen hisseler, pozisyon değeri, ağırlık ve maliyet girildiğinde basit kâr veya zarar görünümü |

## Sistem mimarisi

**Analiz üretimi ve kullanıcı trafiği bağımsız çalışır.** Zamanlanmış işler ve KAP dinleyicisi veriyi işler. Kullanıcı hisse sayfasını açtığında FastAPI, PostgreSQL’deki uygun tamamlanmış yayını okuyup Next.js arayüzüne döndürür.

```mermaid
%%{init: {"flowchart": {"curve": "linear", "nodeSpacing": 26, "rankSpacing": 34}}}%%
flowchart LR
    market["Fiyat · Finansal tablo · Makro"] --> jobs("Analiz işleri")
    kap["KAP açıklamaları"] --> news("Haber dinleyicisi")
    jobs --> db[("PostgreSQL")]
    news --> db
    db --> api("FastAPI")
    api --> web("Next.js")

    classDef source fill:#e2e8f0,stroke:#94a3b8,color:#0f172a
    classDef work fill:#ccfbf1,stroke:#0f766e,color:#134e4a
    classDef store fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef serve fill:#e0e7ff,stroke:#4f46e5,color:#1e1b4b
    class market,kap source
    class jobs,news work
    class db store
    class api,web serve
```

**Veri sınırı.** Ham fiyat barları ve finansal tablolar ayrı SQLite depolarında işlenir. PostgreSQL tamamlanan analizleri, yayın geçmişini ve portföy gibi uygulama kayıtlarını tutar. Redis, zamanlanmış işlerin çakışmasını önleyen kilitleri destekler.

**Çalışma sınırı.** Arka uç tek bir modüler kod tabanıdır. API, haber dinleyicisi ve zamanlanmış işler ayrı çalışma rolleri olarak başlatılır. Böylece toplama ve hesaplama işleri, web isteğinin yanıt süresinden ayrılır.

**Kimlik ve erişim.** Supabase Auth kullanıcı oturumunu sağlar. FastAPI, oturuma bağlı erişim kurallarını uygular ve ilgili yayın kapsamını seçer.

## Teknik skorun yayınlanması

```mermaid
%%{init: {"sequence": {"useMaxWidth": true, "actorMargin": 28, "messageMargin": 32, "mirrorActors": false}}}%%
sequenceDiagram
    participant J as Analiz işi
    participant R as SQLite
    participant P as PostgreSQL
    participant A as FastAPI
    participant W as Next.js

    Note over J,P: Piyasa verisi güncellendiğinde
    J->>R: Fiyat barlarını kaydet
    R-->>J: Tamamlanmış barları döndür
    J->>P: Skoru ve hesaplama sürümünü yayımla

    Note over P,W: Kullanıcı hisse ekranını açtığında
    W->>A: Hisse analizini iste
    A->>P: Erişime uygun yayını oku
    P-->>A: Skor, veri zamanı ve durumu
    A-->>W: Analiz sonucunu döndür
```

Yeni günlük kapanış yayımlandığında önceki kapanış sonucu ve günlük geçmiş korunur. Böylece ekrandaki skor, ait olduğu veri dönemi ve hesaplama sürümüyle takip edilebilir. Aynı yaklaşım, temel analizde finansal dönemi, makro analizde ise gösterge dönemi ile yayın zamanını görünür tutar.

## Teknoloji yığını

| Katman | Teknolojiler |
| :--- | :--- |
| Web ve sunum | Next.js, React, TypeScript |
| API ve analiz | Python, FastAPI, Uvicorn |
| Veri ve şema | PostgreSQL, SQLite, SQLAlchemy, Alembic |
| Kimlik ve koordinasyon | Supabase Auth, Redis |
| Çalıştırma ve yönlendirme | Docker Compose, Nginx |

*Bu portföy README’si, kaynak kodunda FinMetrics adıyla geçen FinMets uygulamasını tanıtır.*
