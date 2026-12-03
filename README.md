# FinMets · BIST Analiz ve Portföy Platformu

FinMets, Borsa İstanbul hisselerini, sektörleri ve makroekonomik göstergeleri takip etmek için geliştirilen bir finansal analiz platformudur. Projenin kaynak kodunda ürün adı **FinMetrics** olarak geçer.

## Projenin amacı

Fiyat hareketleri, şirket finansalları ve ekonomik göstergeler farklı kaynaklarda bulunur. FinMets bu verileri aynı arayüzde bir araya getirir. Hesaplanan skorların yanında veri zamanını ve kullanılan yöntemi görünür kılar.

## Uygulama neler sunuyor?

| Alan | Kullanıcının gördüğü çıktı |
| --- | --- |
| Hisse keşfi | BIST hisseleri arasında arama, teknik tarama ve hisse detayları |
| Teknik analiz | Tamamlanmış kapanış verisinden hesaplanan 0–10 skoru ve teknik bileşenler |
| Temel analiz | Şirket finansallarından hesaplanan göstergeler ve değerlendirme |
| Makro ve sektör analizi | Ekonomik göstergeler, sektör endeksleri, endeks üyeleri ve geçmiş analiz yayınları |
| Haber ve bildirimler | Hisseyle ilişkili KAP haberleri ve izlenen koşullar için bildirimler |
| Portföy | Pozisyon değeri, portföy ağırlığı ve maliyet bilgisi girildiğinde basit kâr/zarar görünümü |

## Mimari

```mermaid
flowchart LR
    A["Fiyat, finansal tablo, makro veri ve KAP"] --> B["Veri işleme ve analiz görevleri"]
    B --> C["PostgreSQL"]
    C --> D["FastAPI"]
    D --> E["Next.js web uygulaması"]
    F["Supabase Auth"] --> E
```

- **Veri ve analiz.** Arka plan görevleri kaynak verileri işler. Analiz motoru sürümlü kurallarla sonuç üretir. Sonuçlarla birlikte kaynak zamanı ve veri durumu gösterilir.
- **API ve depolama.** FastAPI analiz ve portföy verilerini sunar. PostgreSQL uygulama verilerini, analiz sonuçlarını ve geçmiş yayınları saklar.
- **Web uygulaması.** Next.js hisse, sektör, makro ve portföy ekranlarını bir araya getirir. Supabase Auth kullanıcı oturumlarını yönetir.

## Kullanılan teknolojiler

**Python · FastAPI · PostgreSQL · Next.js · TypeScript · Supabase Auth · Docker Compose**

Bu depo FinMets’in portföy tanıtımıdır. Uygulamanın kaynak kodu ayrı bir depoda tutulur.
