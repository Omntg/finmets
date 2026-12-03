# FinMets

**Borsa İstanbul için finansal analiz ve portföy takip platformu**

FinMets, bir hisseyi fiyat hareketi, finansal tablolar, sektör görünümü, makroekonomik koşullar ve KAP açıklamalarıyla birlikte incelemeyi sağlar. Analiz sonuçları, dayandıkları veri dönemi ve yayın zamanıyla birlikte sunulur.

[Ürün kapsamı](#ürün-kapsamı) · [Mimari](#mimari) · [Teknik skorun yayınlanması](#teknik-skorun-yayınlanması) · [Teknoloji yığını](#teknoloji-yığını)

## Ürün kapsamı

| Alan | Kullanıcının gördüğü çıktı |
| --- | --- |
| **Hisse keşfi** | BIST hisselerinde arama ve teknik tarama. Her hisse için ayrı analiz ve KAP görünümü. |
| **Teknik analiz** | Tamamlanmış fiyat verisinden hesaplanan 0–10 teknik skor ve skoru oluşturan bileşenler. |
| **Temel analiz** | Şirketin yayımlanmış finansal dönemine ait göstergeler ve kategori sonuçları. |
| **Makro ve sektör** | 13 makro gösterge ve 28 endeks. Endeksin teknik görünümü, üye şirketlerin temel sonuçları ve makro bağlam birlikte incelenebilir. |
| **KAP ve bildirimler** | Hisseyle ilişkili şirket açıklamaları ve tanımlı koşullar için uygulama içi bildirimler. |
| **İzleme listesi ve portföy** | Takip edilen hisseler, pozisyon değeri, portföy ağırlığı ve maliyet girildiğinde basit kâr veya zarar görünümü. |

## Mimari

Next.js web uygulaması, alanlara göre modüllere ayrılan bir FastAPI arka ucuyla çalışır. Veri toplama ve hesaplama, web isteklerinden bağımsız yürütülür. İki akışın buluştuğu yer PostgreSQL’deki yayımlanmış analiz sonuçlarıdır.

### Analiz sonuçları nasıl hazırlanıyor?

```mermaid
flowchart LR
    inputs["Piyasa ve finansal veriler"] --> jobs["Zamanlanmış analiz işleri"]
    jobs --> published[("Yayımlanmış sonuçlar")]
```

| Bileşen | Sorumluluk |
| --- | --- |
| **Analiz işleri** | Fiyat, finansal tablo ve makro verileri işleyerek teknik, temel, makro ve sektör sonuçlarını hazırlar. |
| **Ham veri depoları** | Teknik fiyat barları ve ham finansal tablolar, işleme katmanının kullandığı ayrı SQLite depolarında tutulur. |
| **Haber dinleyicisi** | KAP açıklamalarını alır, işler ve ilgili hisselerle ilişkilendirir. |
| **Yayın deposu** | PostgreSQL tamamlanan analizleri ve yayın geçmişini saklar. Redis, arka plan işlerinin koordinasyonunda kilit mekanizması sağlar. |

### Kullanıcı sonuçlara nasıl ulaşıyor?

```mermaid
flowchart LR
    browser["Next.js web uygulaması"] -->|"Analiz ve portföy istekleri"| api["FastAPI"]
    api -->|"Tamamlanmış yayınlar"| postgres[("PostgreSQL")]
    auth["Supabase Auth"] -->|"Oturum"| browser
```

FastAPI, kullanıcı erişimini denetler ve isteğe uygun analiz yayınını seçer. Next.js, API’nin döndürdüğü sonucu veri zamanı ve durumuyla gösterir. Portföy, izleme listesi ve bildirimler de aynı uygulama API’si üzerinden yönetilir. Kullanıcı oturumları Supabase Auth’a, analiz sonuçları ve uygulama kayıtları PostgreSQL’e aittir.

## Teknik skorun yayınlanması

Teknik analiz hattı, ham veriden ekranda görünen skora kadar şu adımları izler:

1. **Toplama.** Zamanlanmış iş yeni fiyat barlarını alır ve SQLite deposunu günceller.
2. **Hesaplama.** Sürümlü Python kuralları, uygun ve tamamlanmış barlardan teknik skoru ve bileşenlerini hesaplar.
3. **Yayımlama.** Tamamlanan sonuçlar PostgreSQL’e yazılır. Yeni bir günlük kapanış yayımlandığında önceki kapanış ve günlük geçmiş korunur.
4. **Gösterim.** Web arayüzü skoru, kaynak verinin zamanını ve veri durumunu birlikte gösterir.

Aynı izlenebilirlik yaklaşımı diğer alanlarda da kullanılır. Temel analiz şirketin finansal dönemini, makro analiz ise gösterge dönemini ve yayın zamanını korur.

## Teknoloji yığını

| Katman | Teknolojiler |
| --- | --- |
| Web | Next.js, React, TypeScript |
| API ve analiz | Python, FastAPI, Uvicorn |
| Veri erişimi ve şema | PostgreSQL, SQLite, SQLAlchemy, Alembic |
| Kimlik ve koordinasyon | Supabase Auth, Redis |
| Çalıştırma ve yönlendirme | Docker Compose, Nginx |

*FinMets’in kaynak kodundaki adı FinMetrics’tir. Bu depo ürün kapsamı ve mimari belgeleri için hazırlanmıştır.*
