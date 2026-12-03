# FinMets · BIST Analiz ve Portföy Platformu

FinMets, Borsa İstanbul hisselerini şirket finansalları, sektör görünümü, makroekonomik göstergeler ve KAP açıklamalarıyla birlikte incelemek için geliştirilen bir web uygulamasıdır. Proje kaynak kodunda **FinMetrics** adıyla geçer.

Platformun amacı, farklı zamanlarda yayımlanan finansal verileri tek bir araştırma akışında birleştirmektir. Kullanıcı bir hisseyi taramada bulabilir, analiz sonucunu ve dayandığı veri dönemini inceleyebilir, ardından hisseyi izleme listesine veya portföyüne ekleyebilir.

[Ürün kapsamı](#ürün-kapsamı) · [Sistem mimarisi](#sistem-mimarisi) · [Yayın akışı](#teknik-analiz-yayın-akışı) · [Teknoloji yığını](#teknoloji-yığını)

## Ürün kapsamı

| Alan | Kullanıcıya sunulan çıktı |
| --- | --- |
| **Hisse keşfi ve teknik analiz** | BIST hisselerinde arama ve tarama. Tamamlanmış kapanış verisi üzerinden 0–10 teknik skor ve bileşenleri. |
| **Temel analiz** | Yayımlanmış finansal dönemden türetilen göstergeler ve kategori sonuçları. Eksik göstergeler veri durumuyla birlikte gösterilir. |
| **Makro ve sektör** | 13 göstergeli makro görünüm. 28 endekste teknik görünüm, üye şirketlerin temel analizi ve makro bağlam. |
| **KAP haberleri ve bildirimler** | Hisseyle ilişkili açıklamalar ve tanımlı koşullar için uygulama içi bildirimler. |
| **İzleme listesi ve portföy** | Takip edilen hisseler, pozisyon değeri, portföy ağırlığı ve maliyet girildiğinde basit kâr veya zarar bilgisi. |

## Sistem mimarisi

Uygulama, alanlara göre modüllere ayrılan tek bir FastAPI arka ucuna sahiptir. Web istekleri, zamanlanmış işler ve haber dinleyicisi ayrı çalışma rolleri olarak ele alınır. Bu ayrım, analiz hesaplamalarının sonuçları okuyan web isteklerinden bağımsız yürütülmesini sağlar.

```mermaid
flowchart TB
    subgraph Providers["Veri ve kimlik kaynakları"]
        Market["Piyasa ve finansal veriler"]
        Macro["Makroekonomik göstergeler"]
        Disclosures["KAP açıklamaları"]
        Auth["Supabase Auth"]
    end

    subgraph Backend["FinMets arka uç rolleri"]
        Jobs["Zamanlanmış işler<br/>Veri toplama, analiz, yayın"]
        News["Haber dinleyicisi<br/>Açıklama işleme"]
        API["FastAPI<br/>Analiz, portföy ve yetki kontrolleri"]
    end

    subgraph Data["Depolama ve koordinasyon"]
        Raw[("SQLite<br/>Ham fiyat ve finansal veri")]
        App[("PostgreSQL<br/>Yayımlanmış sonuçlar ve uygulama verisi")]
        Redis[("Redis<br/>Önbellek ve iş kilitleri")]
    end

    Web["Next.js<br/>Hisse, makro, sektör ve portföy"]

    Market --> Jobs
    Macro --> Jobs
    Disclosures --> News
    Jobs <--> Raw
    Jobs -->|"Tamamlanmış analizler"| App
    News -->|"İşlenen açıklamalar"| App
    Jobs --- Redis
    Auth -->|"Kullanıcı oturumu"| Web
    Web <-->|"Yetkilendirilmiş API istekleri"| API
    API <--> App

    classDef interface fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef service fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef storage fill:#fef3c7,stroke:#b45309,color:#451a03
    class Web,Auth interface
    class Jobs,News,API service
    class Raw,App,Redis storage
```

| Mimari karar | Uygulamadaki karşılığı |
| --- | --- |
| **Ham veri ve yayın ayrımı** | Yeniden alınabilir ham fiyat veya finansal veri SQLite’ta işlenir. Kullanıcıya sunulan analiz yayınları ve uygulama verileri PostgreSQL’de tutulur. |
| **Hesaplama ve okuma ayrımı** | Zamanlanmış işler analizleri hazırlar. FastAPI, kullanıcı isteğinde ilgili tamamlanmış yayını seçer. |
| **Kimlik ve uygulama verisi ayrımı** | Supabase Auth kimlik doğrulamayı yürütür. Portföy verileri, analizler ve erişim kuralları uygulamanın arka ucunda yönetilir. |

## Teknik analiz yayın akışı

Teknik analiz hattı, fiyat verisinin ekranda görülen skora nasıl dönüştüğünü gösterir.

1. **Veriyi al ve kaydet.** Zamanlanmış iş, piyasa barlarını alır ve ham veri deposunu günceller.
2. **Hesapla.** Sürümlü Python hesaplama kuralları, uygun tamamlanmış barları kullanarak teknik skoru ve hesaplama bağlamını üretir.
3. **Yayımla.** Tamamlanan sonuçlar PostgreSQL’e yazılır. Günlük kapanış yayını güncellenirken önceki kapanış sonucu ve günlük geçmiş korunur.
4. **Sun.** FastAPI ilgili yayını seçer. Web ekranı skoru, kaynak verinin zamanını ve veri durumunu birlikte gösterir.

Bu akışta hesaplama kuralının sürümü ve veri dönemi sonuçla birlikte izlenebilir. Şirket finansalları ve makro göstergeler de kendi yayın dönemleriyle değerlendirilir.

## Teknoloji yığını

| Katman | Teknolojiler |
| --- | --- |
| Web | Next.js, React, TypeScript |
| API ve arka plan işleri | Python, FastAPI, Uvicorn |
| Veri ve şema yönetimi | PostgreSQL, SQLite, SQLAlchemy, Alembic |
| Kimlik ve koordinasyon | Supabase Auth, Redis |
| Çalıştırma ve yönlendirme | Docker Compose, Nginx |

Bu depo FinMets’in portföy tanıtımıdır. Uygulama kaynak kodu ayrı bir depoda tutulur.
