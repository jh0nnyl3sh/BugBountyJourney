# Access Control Lab #9: URL-based access control can be circumvented

- **Seviye:** Practitioner
- **Sınıf:** Access Control — front-end/back-end tutarsızlığı
- **Yöntem:** Körleme + Burp Repeater (X-Original-URL header bypass)
- **Araç:** Burp Repeater

---

## Zafiyet

Uygulama **iki katmanlı**: front-end (gateway/proxy) ve back-end (uygulama sunucusu). Erişim
kontrolü **front-end'de, istek satırındaki yola** bakılarak yapılıyor. Ama back-end,
**`X-Original-URL`** header'ına bakarak "asıl istenen yolu" belirliyor. İki katman **farklı
bilgiye** bakıyor → kontrol atlanabiliyor.

## Çözüm

1. `GET /admin` → front-end istek satırını görür → **403 (blocked).**
2. Bypass:
   ```
   GET / HTTP/1.1
   Host: <lab>
   X-Original-URL: /admin
   ```
   - Front-end istek satırındaki **`/`**'ı görür → zararsız → **geçirir** (header'a erişim kontrolü için bakmaz).
   - Back-end **`X-Original-URL: /admin`**'i görür → admin panelini **servis eder** → **200.**
3. Carlos'u silmek:
   ```
   GET /?username=carlos HTTP/1.1
   X-Original-URL: /admin/delete
   ```
   - Front-end `/`'ı görür (geçer), query `?username=carlos` taşınır.
   - Back-end `/admin/delete`'i çalıştırır → carlos silinir → **çözüldü.**

## Kök neden (asıl mantık) 🔑

> Güvenlik kontrolünü **YAPAN katman** (front-end: istek satırına baktı, izin verdi) ile işi
> **GERÇEKLEŞTİREN katman** (back-end: `X-Original-URL`'e baktı, /admin'i açtı) **farklı kaynağa**
> baktı. Access control, kararı veren ile eylemi yapan **aynı bilgiye** bakmadığı için atlandı.

## Analoji
Kapıdaki güvenliğe form doldurursun: "Nereye?" → "lobi" (geçersin). Cebindeki ayrı bir notta
"admin odası" yazar; içerideki görevli o notu okur ve seni oraya götürür. İki görevli **farklı
kâğıt** okur, birbirini kontrol etmez.

## Zincir bağı

- **BL #4 (dün):** kural kayıtta var, e-posta değiştirmede yok → tutarsız kontrol.
- **AC #9 (bu):** kontrol front-end'de var, back-end'de yok → aynı aile: **tutarsızlık.**
- Genel ilke: Bir güvenlik kararı **birden fazla katman/akış** içeriyorsa, hepsi **aynı güvenilir
  bilgiye** bakmalı; biri farklı bakarsa saldırgan oradan girer.
- Saha değeri: `X-Original-URL` / `X-Rewrite-URL` header'ları gerçek hedeflerde 403/401 atlatmada
  denenen klasik tekniklerdir.

## Remediation (defender)

1. **Erişim kontrolünü back-end'de uygula** — asıl yönlendirme/servis kararının verildiği yerde.
   Sadece front-end'e (gateway/WAF) güvenme.
2. **`X-Original-URL` / `X-Rewrite-URL` gibi header'ları edge'de temizle/strip et** — istemciden
   gelen bu header'lara asla güvenme.
3. **Tek güvenilir kaynak:** erişim kararı ile servis kararı **aynı** URL bilgisine dayanmalı.

## Köşe taşı

> Erişim kontrolü, kararı veren katman ile eylemi yapan katmanın **aynı bilgiye** bakmasını
> gerektirir. Front-end istek satırına, back-end bir header'a bakıyorsa, kontrol sahtedir —
> saldırgan iki katmana iki farklı şey söyler.
