<h1 align="center">FinMets</h1>
<p align="center"><strong>BIST hisse araştırması · Piyasa analizi · Portföy yönetimi</strong></p>
<p align="center">
  <a href="#ürün">Ürün</a> ·
  <a href="#analiz-ve-yapay-zekâ">Analiz ve yapay zekâ</a> ·
  <a href="#sistem-mimarisi">Sistem mimarisi</a> ·
  <a href="#üyelik-ve-bildirimler">Üyelik ve bildirimler</a>
</p>

FinMets, Borsa İstanbul’da bir hisseyi fiyat hareketi, şirket finansalları, sektör görünümü, makroekonomik koşullar ve KAP açıklamalarıyla birlikte değerlendirmek için tasarlanan bir araştırma platformudur. Kullanıcı web veya mobil uygulamada hisse keşfinden portföy takibine geçebilir ve takip ettiği verinin hangi döneme ait olduğunu görebilir.

## Ürün

| Kullanıcı ne yapmak istiyor? | FinMets’teki karşılığı |
| :--- | :--- |
| **Bir hisse bulmak ve incelemek** | BIST hisse evreninde arama, filtreleme ve sıralama. Hisse detayında özet, teknik analiz, temel analiz ve ilgili KAP açıklamaları. |
| **Hisseyi piyasayla birlikte değerlendirmek** | 25 sektör endeksi ile XU100, XTUMY ve XKTUM için raporlar. Endeksin teknik görünümü, üye şirketlerin temel görünümü ve 13 göstergeli makro bağlam birlikte sunulur. |
| **Bir açıklamayı ve piyasa hareketini okumak** | KAP açıklamaları ilgili hisselerle eşleştirilir. Genel piyasa, sektör ve makro haberleri ayrı kapsamda sunulur. Uygun KAP açıklamalarında tamamlanmış bir 15 dakikalık fiyat gözlemi görülebilir. |
| **Portföyü ve izleme listesini yönetmek** | **Portföyüm** alanında adet ve maliyet bilgisiyle pozisyonlar, sahiplik içermeyen takip listesi ve mevcut pozisyonlara ilişkin günlük gelişmeler. |
| **Sonuçların dayanağını görmek** | Analiz ekranında kaynak verinin dönemi ve yayın zamanı. Eksik, gecikmiş ve kullanılamayan veriler ilgili gösterge üzerinde belirtilir. |

**Web.** Next.js uygulaması araştırma ve portföy ekranlarının yanı sıra ürün, metodoloji, destek ve yayın sayfalarını sunar.

**Mobil.** Android ve iOS uygulamaları ortak bir Flutter kod tabanıyla çalışır. Hesap, analiz, portföy ve bildirimler web ile aynı FastAPI arka ucundan beslenir.

## Analiz ve yapay zekâ

FinMets’in analiz motoru, sonuçları sürümlü finansal kurallarla hesaplar. Teknik analiz tamamlanmış fiyat verilerinden **0–10** arası skor üretir. Temel analiz yayımlanmış finansal dönemleri değerlendirir. Makro analiz 13 göstergeyi bir araya getirir. Sektör raporu endeksin teknik sonucunu, üye şirketlerin temel özetini ve makro bağlamı birlikte kullanır.

| Yorum türü | Nasıl sunulur? |
| :--- | :--- |
| **Hisse yorumu** | Kullanıcı teknik veya temel analiz bağlamında açıklama istediğinde, ilgili sonuçlarla ilişkilendirilmiş bir yorum görür. |
| **Piyasa ve haber yorumu** | Makro, sektör ve haber yorumları ilgili yayın veya olay güncellendiğinde arka planda hazırlanır. Aynı piyasa yorumu ilgili kullanıcılar için ortak yayımlanır. |
| **Portföy analizi** | Kullanıcı pozisyonları üzerinden analiz istediğinde portföye özel bir değerlendirme hazırlanır. İzleme listesi, portföy pozisyonlarından ayrı tutulur. |

Yapay zekâ katmanı hesaplanmış sonuçları ve doğrulanmış bağlamı açıklar. Skor, kaynak zamanı ve veri durumu hesaplama katmanından gelir ve yorum hazırlanırken ekranda okunabilir kalır.

## Sistem mimarisi

FinMets, **modüler bir FastAPI arka ucu** etrafında kuruludur. Aynı kod tabanı web ve mobil API’yi, zamanlanmış veri işlerini ve KAP dinleyicisini destekler. Her rol kendi sürecinde çalışır. Analiz sonuçları PostgreSQL’e yayımlanır ve web ile mobil istemciler aynı API’den erişir.

```mermaid
%%{init: {"flowchart": {"curve": "linear", "nodeSpacing": 24, "rankSpacing": 34}}}%%
flowchart LR
    feeds["Fiyat · Finansal tablo · Makro"] --> jobs("Zamanlanmış işler")
    kap["KAP açıklamaları"] --> listener("KAP dinleyicisi")
    jobs --> db[("PostgreSQL")]
    listener --> db
    db --> api("FastAPI")
    api --> web("Next.js web")
    api --> mobile("Flutter mobil")

    classDef source fill:#e2e8f0,stroke:#94a3b8,color:#0f172a
    classDef work fill:#ccfbf1,stroke:#0f766e,color:#134e4a
    classDef store fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef app fill:#e0e7ff,stroke:#4f46e5,color:#1e1b4b
    class feeds,kap source
    class jobs,listener work
    class db store
    class api,web,mobile app
```

| Katman | Sorumluluk |
| :--- | :--- |
| **Veri toplama ve hesaplama** | Zamanlanan görevler verileri toplar, ham fiyat barlarını ve finansal tabloları ayrı SQLite depolarında işler. Sürümlü finansal modüller hesaplamayı yürütür. |
| **Yayın ve uygulama verisi** | PostgreSQL tamamlanan analizleri, yayın geçmişini, portföy kayıtlarını ve bildirimleri saklar. Redis önbellek, iş kilitleri ve kısa ömürlü koordinasyon durumları için kullanılır. |
| **API ve erişim** | FastAPI, Supabase Auth oturumunu doğrular. Kullanıcı sahipliği, üyelik hakları ve hangi analizin gösterileceği sunucuda belirlenir. |
| **Yapay zekâ çalıştırma** | Ayrı bir yapay zekâ işçisi model çağrılarını yürütür. İş girdileri ve sonuçları, yetkilendirilmiş iç API’den geçer. Bağlam hazırlama, çıktı doğrulama ve yayın kararı uygulama arka ucundadır. İşçi veritabanına doğrudan bağlanmadan çalışır. |
| **Çalıştırma** | Cloudflare dış trafiği karşılar. Nginx, web ve API isteklerini Docker Compose ile tanımlanan uygulama rollerine yönlendirir. Zamanlanmış işler systemd zamanlayıcılarıyla gerektiğinde başlatılır. |

### Hesaplama ve yorum ne zaman çalışır?

| Olay | Çalışan akış |
| :--- | :--- |
| Piyasa veya finansal veri güncellenir | Zamanlanmış işler yeni veriyi işler. Uygun analiz tamamlandığında arka uç yeni yayını kaydeder. |
| Kullanıcı analiz sayfasını açar | FastAPI, kullanıcı erişimine ve üyeliğine uygun tamamlanmış yayını seçer. |
| Makro, sektör veya haber bağlamı güncellenir | Yeni makro yayını makro yorumu tetikler. Sektör yorumu, makro yayın değiştiğinde veya teknik günlük kapanışta hazırlanır. Haber yorumu ilgili olay akışına bağlıdır. |
| Kullanıcı hisse açıklaması veya portföy değerlendirmesi ister | Teknik ve temel açıklamalar kullanıcı isteğiyle sunulur. Portföy değerlendirmesi açık istekle, mevcut pozisyonlar üzerinden hazırlanır. |

### Bir teknik analiz kullanıcıya nasıl ulaşıyor?

```mermaid
%%{init: {"sequence": {"actorMargin": 24, "messageMargin": 30, "mirrorActors": false}}}%%
sequenceDiagram
    participant J as Analiz işi
    participant S as SQLite
    participant P as PostgreSQL
    participant A as FastAPI
    participant U as Web veya mobil

    Note over J,P: Veriyi işle ve analizi yayımla
    J->>S: Fiyat barlarını güncelle
    S-->>J: Tamamlanmış barlar
    J->>P: Skor, veri dönemi ve hesaplama sürümü

    Note over P,U: Kullanıcı hisseyi açtığında
    U->>A: Hisse analizini iste
    A->>P: Üyeliğe uygun yayını oku
    P-->>A: Skor ve veri durumu
    A-->>U: Analiz görünümünü besle
```

Yeni bir günlük kapanış yayımlandığında önceki kapanış ve günlük geçmiş korunur. Hesaplama sürümü, her analizin hangi kurallarla üretildiğini izlemeyi sağlar.

## Üyelik ve bildirimler

**Free ve FinMets Pro** aynı analiz alanlarını, filtreleri, sıralamayı ve geçmiş görünümünü kullanır. Planlar, hangi tamamlanmış yayının erişilebilir olduğunu ve kullanım kotalarını belirler. Mobil satın alma ve geri yükleme App Store veya Google Play üzerinden RevenueCat ile yürütülür. Web, hesap üzerindeki üyelik durumunu ortak API’den gösterir.

**Bildirimler**, KAP açıklamaları ve teknik skor eşikleri gibi koşullarla ilişkilendirilir. Uygulama içi bildirim geçmişi PostgreSQL’de tutulur. Mobil push bildirimleri Firebase Cloud Messaging üzerinden gönderilir.

## Teknoloji yığını

| Katman | Teknolojiler |
| :--- | :--- |
| Web ve mobil | Next.js, React, TypeScript · Flutter, Dart |
| API ve veri işleme | Python, FastAPI, Uvicorn, SQLAlchemy, Alembic |
| Veri ve koordinasyon | PostgreSQL, SQLite, Redis |
| Kimlik, üyelik ve bildirim | Supabase Auth, RevenueCat, Firebase Cloud Messaging |
| Dağıtım mimarisi | Cloudflare, Nginx, Docker Compose, systemd |
