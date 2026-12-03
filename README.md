<h1 align="center">FinMets</h1>
<p align="center"><strong>BIST araştırma, analiz ve portföy platformu</strong></p>

FinMets, bir hisseyi fiyat hareketi, finansal tablolar, sektör görünümü, makroekonomik koşullar ve KAP açıklamalarıyla birlikte incelemeyi sağlar. Analiz sonuçları, dayandıkları veri dönemi ve yayın zamanıyla birlikte sunulur.

[Ürün kapsamı](#ürün-kapsamı) · [Mimari](#mimari) · [Teknik skorun yayınlanması](#teknik-skorun-yayınlanması) · [Teknoloji yığını](#teknoloji-yığını)

| Hisse araştırması | Piyasa görünümü | Portföy takibi |
| :--- | :--- | :--- |
| Teknik skor, şirket finansalları ve KAP | 13 makro gösterge ve 28 endeks | İzleme listesi, pozisyonlar ve bildirimler |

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

### Bileşenler ve veri akışı

```mermaid
flowchart TB
    subgraph web["WEB VE KİMLİK"]
        direction LR
        auth["Supabase Auth"] -->|"Oturum"| ui["Next.js · Araştırma ve portföy"]
    end

    subgraph backend["FASTAPI ARKA UCU"]
        direction LR
        api["Uygulama API’si<br/>Erişim kontrolü ve yayın seçimi"]
        jobs["Zamanlanmış işler<br/>Teknik, temel, makro ve sektör"]
        news["Haber dinleyicisi<br/>KAP açıklamaları"]
    end

    subgraph stores["VERİ KATMANI"]
        direction LR
        pg[("PostgreSQL<br/>Analiz yayınları ve portföy")]
        raw[("SQLite<br/>Ham fiyat ve finansal tablolar")]
        redis[("Redis<br/>İş koordinasyonu")]
    end

    ui -->|"Analiz ve portföy isteği"| api
    api -->|"Yayın okuma ve portföy işlemleri"| pg
    jobs -->|"Analiz yayını"| pg
    jobs <-->|"Ham veri"| raw
    jobs --- redis
    news -->|"Hisseyle eşleşen açıklamalar"| pg

    classDef webNode fill:#dbeafe,stroke:#2563eb,color:#172554,stroke-width:1.5px
    classDef serviceNode fill:#ccfbf1,stroke:#0f766e,color:#134e4a,stroke-width:1.5px
    classDef dataNode fill:#ede9fe,stroke:#7c3aed,color:#2e1065,stroke-width:1.5px
    class auth,ui webNode
    class api,jobs,news serviceNode
    class pg,raw,redis dataNode
```

| Mimari karar | Projedeki karşılığı |
| --- | --- |
| **Tek arka uç, ayrı çalışma rolleri** | FastAPI istekleri yanıtlar. Zamanlanmış işler piyasa ve finansal verileri işler. Haber dinleyicisi KAP akışını ayrı yürütür. |
| **Ham veri ve analiz yayınları** | SQLite yeniden işlenebilir ham veriyi saklar. PostgreSQL, API’nin sunduğu tamamlanmış analizleri ve yayın geçmişini tutar. |
| **Kimlik ve uygulama erişimi** | Supabase Auth kullanıcı oturumunu yönetir. FastAPI, kullanıcının erişebileceği yayını belirler ve portföy işlemlerini yürütür. |

## Teknik skorun yayınlanması

Teknik skorun arka planda hazırlanması ve ekranda gösterilmesi iki farklı zamanda gerçekleşir.

```mermaid
sequenceDiagram
    participant J as Zamanlanmış iş
    participant S as SQLite
    participant P as PostgreSQL
    participant A as FastAPI
    participant W as Next.js

    rect rgba(20, 184, 166, 0.12)
        Note over J,P: Analiz ve yayın
        J->>S: Fiyat barlarını kaydet
        J->>S: Tamamlanmış barları oku
        J->>J: Sürüm bilgisiyle skoru hesapla
        J->>P: Yeni yayını ve kapanış geçmişini kaydet
    end

    rect rgba(59, 130, 246, 0.12)
        Note over P,W: Kullanıcı isteği
        W->>A: Hisse analizini iste
        A->>P: Erişime uygun tamamlanmış yayını seç
        P-->>A: Skor, veri zamanı ve durum
        A-->>W: Analiz sonucunu göster
    end
```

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
