# FinMets

**Borsa İstanbul için analiz ve portföy takip platformu**

FinMets, hisse fiyatlarını, şirket finansallarını, makroekonomik göstergeleri ve KAP açıklamalarını tek bir web uygulamasında bir araya getirir. Analiz ekranlarında sonuçla birlikte verinin dönemi ve güncellik durumu görülebilir.

## Uygulamada neler var?

- **Hisse analizi** · BIST hisselerinde arama, teknik tarama, kapanış verisinden hesaplanan 0–10 teknik skor ve dönemsel finansal göstergeler.
- **Piyasa görünümü** · 13 makro gösterge ve 28 endeks üzerinden sektör analizi.
- **Takip ve portföy** · Hisseyle ilişkili KAP açıklamaları, bildirimler, izleme listesi ve portföy takibi.

## Mimari

```mermaid
flowchart LR
    A["Piyasa verileri"] --> B["Analiz işleri"]
    B --> C[("Yayımlanmış sonuçlar")]
    C --> D["FastAPI"]
    D --> E["Next.js"]
```

**Veri ve hesaplama.** Zamanlanmış işler, fiyat ve finansal verileri toplar. Ham kayıtlar SQLite’ta tutulur. Analiz motoru sürümlü kurallarla skorları ve göstergeleri hesaplar. KAP açıklamalarını ayrı bir haber dinleyicisi işler.

**Yayın.** Tamamlanan analizler veri dönemi ve hesaplama sürümüyle PostgreSQL’e yazılır. Örneğin teknik analizde günlük kapanış sonucu, önceki kapanış ve günlük geçmişle birlikte saklanır.

**Kullanıcıya sunum.** FastAPI, tamamlanan analizleri ve portföy bilgilerini Next.js arayüzüne sunar. Supabase Auth kullanıcı oturumunu, FastAPI ise uygulama içindeki erişim kurallarını yönetir.

## Teknoloji yığını

| Katman | Teknolojiler |
| --- | --- |
| Web | Next.js, React, TypeScript |
| API ve analiz | Python, FastAPI, SQLAlchemy |
| Veri ve kimlik | PostgreSQL, SQLite, Redis, Supabase Auth |
| Çalıştırma | Docker Compose, Nginx |

*Bu portföy deposu projenin ürün kapsamını ve mimarisini belgeler. Uygulama kaynak kodu ayrı bir depoda tutulur ve orada FinMetrics adıyla geçer.*
