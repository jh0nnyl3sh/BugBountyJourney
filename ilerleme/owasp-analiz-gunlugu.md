# OWASP Top 10 — Analiz Günlüğü

> Haftada bir (Pazar) bir OWASP kategorisini masaya yatırıyoruz: ne olduğu, alt türleri,
> PortSwigger konularıyla haritası, remediation çerçevesi — sonra o aileye uygun lab(lar).
> Amaç: 200 tekniği ezberlemek yerine 10 **aile** öğrenmek; her yeni zafiyet bir aileye otursun.

---

## #1 — A01: Broken Access Control — 15.11.2026

**Çocuğa anlatır gibi:** Otel oda anahtarları. Access control = "bu anahtar sadece bu kapıyı açsın".
Broken = anahtarların karışması (seninki başkasının/müdürün odasını açıyor), ya da kapıda kilit
yerine sadece "girmeyin" tabelası (gizlilik ≠ güvenlik).

**Üç ayak:** Authentication (kimsin? → A07) · **Authorization (ne yapabilirsin? → A01 bu)** ·
Enforcement (kuralların zorlanması).

**Alt türler:**
- **IDOR:** `?id=123` → `?id=124`, başkasının verisi.
- **Vertical priv esc:** normal kullanıcı → admin işlevi.
- **Horizontal priv esc:** kullanıcı A → kullanıcı B'nin hesabı.
- **Missing function-level access control / forced browsing:** `/admin`'i elle yaz, korunmuyorsa girer.
- **Parameter-based:** `role=user`→`admin`, `isAdmin=false`→`true`.

**Neden #1:** Her uygulamada "kim neye erişir" mantığı var ve kolay kırılır; impact yüksek
(veri, admin, hesap ele geçirme); bulması **düşünmekle** olur (araçla değil) → Uğur'un keyif aldığı iş.

**PortSwigger haritası:** Access Control / IDOR sınıfı = A01. (8 lab + bugün re-solve.)

**Remediation çerçevesi:**
1. Deny by default.
2. Server-side enforce (butonu gizlemek yetmez; endpoint yetkiyi kontrol etmeli).
3. Object ownership kontrolü (bu kayıt gerçekten bu kullanıcının mı?).
4. Role/yetkiyi istekten alma; oturumdan türet.
5. Güvenlik ≠ gizlilik (`/admin`'i saklamak koruma değil).

**Pekiştirme lab'ı:** AC #5 *Unprotected admin functionality* re-solve — `robots.txt` (Info
Disclosure) → `/administrator-panel` → access control yok → carlos silindi. **İki OWASP ailesi
zincirlendi:** Info Disclosure kapıyı buldurdu, Broken Access Control içeri soktu.

**Günün dersi:** Gerçek saldırı tek zafiyet değil, **zincirdir.** Recon (sızıntı) → erişim (yetki açığı) → impact.

---

## #2 — A03: Injection — 29.11.2026

**Çocuğa anlatır gibi:** Lokantada garson. Garsona "menüden 3 numara" dersin (veri), o mutfağa
iletir. Ama garson o kadar saf ki, "3 numara, bir de kasayı aç" dersen — ikisini de talimat
sanıp mutfağa iletir. Injection = sistemin, **girdinin veri mi yoksa komut mu** olduğunu ayırt
edememesi. Girdi, bir **yorumlayıcıya** (interpreter) komut diye sızar.

**Tek cümlelik tanım:** *Doğrulanmamış girdi, bir interpreter tarafından **kod/komut** olarak
yorumlanıyor.* Değişen tek şey **sink** (girdinin düştüğü yorumlayıcı):

| Sink (yorumlayıcı) | Zafiyet |
|--------------------|---------|
| SQL sorgusu | SQL Injection |
| HTML/JS (tarayıcı) | XSS (OWASP 2021'de artık A03'ün parçası) |
| İşletim sistemi shell | OS Command Injection |
| Template engine | **SSTI** (bugünkü lab) |
| XML parser | XXE |
| LDAP / NoSQL / ORM | LDAP / NoSQL injection |

**Önemli (OWASP 2021 değişikliği):** **XSS artık ayrı kategori değil, A03 Injection'ın içinde.**
Mantıken doğru: XSS de "girdi, veri sanılırken kod (JS) olarak çalışıyor" — sadece sink tarayıcı.

**Neden Top 10'da (eskiden #1, şimdi #3):** her uygulama girdi alır ve bir interpreter'a geçirir;
yanlış yapmak kolay, impact ağır (veri sızıntısı → RCE). Parameterized query kültürü yaygınlaştıkça
sıralaması düştü ama hâlâ çok yaygın.

**PortSwigger haritası:** SQL Injection (11) · XSS (11) · OS Command Injection (1) · SSTI (1) —
hepsi A03. Yani şu ana dek çözdüğüm lab'ların büyük kısmı bu aileden.

**Remediation çerçevesi — tek birleştirici ilke: KODU VERİDEN AYIR.**
1. **Parameterization / prepared statements** (SQLi): girdi asla sorgu *stringine* yapışmaz,
   ayrı parametre olarak gider.
2. **Context-aware output encoding** (XSS): girdi hangi bağlamda basılıyorsa (HTML/attr/JS) ona
   göre kaçışla.
3. **Şablona girdiyi string değil değişken olarak geçir** (SSTI) + logicless template / sandbox.
4. **Shell'i es geç** (Command Injection): kabuk yerine parametreli API çağır (`execve` argüman
   dizisi, kabuk string'i değil).
5. **Allow-list doğrulama** her yerde bir katman — ama tek başına yeterli değil (defans-in-depth).

**Pekiştirme lab'ı:** SSTI #1 *Basic server-side template injection* (YENİ injection türü).
Injection noktası görünür `productId` değil, **stokta olmayan ürünün mesaj parametresiydi** →
fingerprint `<%= 7*7 %>`=49 (ERB/Ruby) → `<%= system("rm morale.txt") %>` = **RCE.**

**Günün dersi:** "200 teknik" yok, **tek fikir** var: *girdi ile kod birbirine karışırsa her şey
patlar.* SQLi, XSS, Command Injection, SSTI — hepsi aynı cümlenin farklı sink'leri. Savunma da tek:
**kodu veriden ayır.** Bir aileyi anlayınca, yeni bir türü (SSTI) ilk kez görüp çözdüm — çerçeve işe yaradı.
