# Spiral Tekrar Günlüğü

> Amaç: Eski konuları **elle** (notu ezberleyerek değil, lab'ı sıfırdan yeniden çözerek) tazelemek.
> Her tekrar sonrası kısa not: **ne hatırladım, ne unutmuştum, hangi incelik eksikti.**
> Unutma eğrisine karşı en iyi silah tekrar — ve tekrar verbal değil, hands-on olmalı.

## Tekrarlar

| # | Tarih | Konu | Yeniden çözülen lab | Durum | Not |
|---|-------|------|---------------------|-------|-----|
| 1 | 14.11.2026 | SSRF | Basic SSRF against the local server | 🔄 tazelendi | Dün SSRF'i unutmuştum (XSS ile karıştırdım). Re-solve ile geri geldi; payload nokta atışı (`stockApi=http://localhost/admin/delete?username=carlos`). Düzeltilen incelik: SSRF isteğini **ben değil SUNUCU** atar — ben sadece sunucunun gideceği URL'i ele geçiririm. "Postacı benim yerime içeride gezer." |

## Takip: hangi konu ne zaman tazelenmeli?

- **SSRF** → 14.11 tazelendi ✅ (dün tamamen unutmuştum — tekrar aralığını sık tut)
- **SQL Injection** → 01.12 **sözel recall** yapıldı (aşağıda) ✅; **hands-on re-solve hâlâ borç** — bir blind SQLi'yi evde sıfırdan çöz
- **XSS** → 16.11 tazelendi ✅ (payload vardı, impact/"neden tehlikeli" boşluğu kapatıldı); pusulada hâlâ puanlanmadı
- **Access Control / IDOR** → orta tazelik
| 2 | 15.11.2026 | Access Control (A01) | Unprotected admin functionality (AC #5) | 🔄 tazelendi | OWASP A01 gününde re-solve. GELİŞİM KANITI: 12.10'da robots.txt'i bilmiyordu, sormuştu; bugün /admin çalışmayınca **kendi başına** robots.txt'e gitti → /administrator-panel → carlos. Info Disclosure + Broken Access Control zincirini kendi kurdu. |
| 3 | 16.11.2026 | XSS (Cross-site scripting) | Reflected XSS into HTML context, nothing encoded (XSS #1) | 🔄 tazelendi | Payload hemen geldi (`<script>alert(1)</script>`) ama "neden tehlikeli?" boşluğu vardı → öğretildi. Kendi cümlesi: kod kurbanın tarayıcısında çalışır → cookie/oturum/sayfa verisi/yazılanlar çalınır. Precision: JS kayıtlı şifre deposunu okuyamaz ama cookie + yazılan veriyi alır. XSS = "CSRF'in güçlü versiyonu; token'ı bile okur". |

---

## Sözel Recall Oturumları (hafızadan, hands-on DEĞİL)

> Not: Bunlar **sözel** aktif geri çağırma — Claude sorar, Uğur notlara bakmadan cevaplar.
> Hands-on re-solve'un yerini TUTMAZ; onu tamamlar. Her konunun hands-on borcu ayrıca takip edilir.

| # | Tarih | Konu | Test edilen | Oturan | Boşluk / tazelenecek | Hands-on borç |
|---|-------|------|-------------|--------|----------------------|---------------|
| R1 | 01.12.2026 | SQL Injection | Kök mantık · UNION adım sırası · blind tanımı · conditional vs time · DBMS farkı · teknik seçimi | Kök mantık (girdi=kod, A03 bağı), blind tanımı, UNION adım mantığı, teknik seçimi (A→C ile düzeldi) | **sütun≠satır** (2 günde 2 kez — disk refleksi), Oracle `FROM dual` + DBMS lehçe (sürüm/concat), `OR 1=1` (tespit) vs `AND SUBSTRING` (çıkarım) ayrımı | Evde bir blind SQLi re-solve |

**R1 kazanımı — teknik-seçim tablosu oturdu:**
görünür çıktı → UNION · içerik/mesaj farkı → conditional responses (boolean) · hiç fark yok → time-based.
Seçim kuralı: *"Burada ne görebiliyorum?"* — alışkanlıkla değil senaryoyla.

**R1 gelişim kanıtı:** Site-3 senaryosunda (hiç gözlemlenebilir fark yok) UNION'a kaçmadı, doğru şekilde time-based dedi — başta ıskaladığı kavram oturdu.
