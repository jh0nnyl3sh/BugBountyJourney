# SSTI Lab #1 — Basic server-side template injection

**Platform:** PortSwigger Web Security Academy
**Zafiyet sınıfı:** Server-Side Template Injection (SSTI)
**Seviye:** `Practitioner`
**Sonuç:** Template engine (ERB/Ruby) üzerinden **RCE** → `morale.txt` silindi → lab çözüldü.

---

## 🧒 Çocuğa anlatır gibi

Bir matbaada hazır davetiye şablonu var: *"Sayın ___, düğünümüze bekleriz."* Boşluğa ismi
yazıyorsun, matbaa basıyor. Ama bu matbaacı o kadar saf ki, boşluğa isim yerine
**"ismi yaz, bir de kasayı aç"** dersen — kasayı da açıyor. Çünkü boşluğa yazılanın
*bilgi mi yoksa talimat mı* olduğunu ayırt edemiyor.

Template engine tam olarak bu matbaacı. Sunucu, kullanıcı girdisini bir şablonun **içine
gömüp** şablonu çalıştırıyor. Girdi "sadece gösterilecek veri" değil de "şablon koduymuş" gibi
değerlendirilirse, sen sunucuya **kod yazdırıyorsun.**

---

## 🔗 Önceki konularla zincir

- **OS Command Injection (#1):** Orada girdi doğrudan **shell'e** gidiyordu (`& whoami`). Burada
  girdi **template engine'e** gidiyor. İkisi de aynı aile: **A03 Injection** — *"girdi, veri
  sanılırken komut/kod olarak çalışıyor."* Sadece **sink** farklı (shell vs template).
- **XSS:** Orada da girdi "veri" sanılırken tarayıcıda **JavaScript** olarak çalışıyordu. Fark:
  XSS **istemci** tarafında (kurbanın tarayıcısı), SSTI **sunucu** tarafında (asıl makine) çalışır
  → genelde doğrudan **RCE**, çok daha ağır impact.
- **Ortak kök (tüm Injection ailesi):** *kod ile veri birbirine karışıyor.*

---

## 🔍 Adım 1 — Injection noktasını bulmak

Sayfada göze çarpan tek parametre `productId` idi (URL'de). Ama asıl zafiyet orada değildi.
Mağazadaki **ilk ürün stokta yoktu**; o ürüne girince uygulama bir **mesaj** basıyordu
("...is out of stock") ve bu mesaj metni URL'de bir parametre olarak taşınıyordu.

> **Ders (recon refleksi):** Injection noktası her zaman en görünür parametre değildir.
> "Kullanıcı girdisi nereye, nasıl geri yansıyor?" diye izini sür. Burada girdi, sunucunun
> ürettiği bir mesaja gömülüyordu → şablonun içine düşen yer orası.

---

## 🧪 Adım 2 — Engine fingerprinting (hangi dili konuşuyor?)

Her template engine'in **kendi sözdizimi** var. Hangisinin çalıştığını bulmak için zararsız bir
matematik testi yaparsın — hangi sözdizimi **49** döndürüyorsa engine odur:

| Payload | Engine |
|---------|--------|
| `{{7*7}}` | Jinja2 / Twig |
| `${7*7}` | Freemarker / bazı Java |
| `<%= 7*7 %>` | **ERB (Ruby)** |
| `#{7*7}` | Ruby (başka bağlam) / Pug |

Mesaj parametresine **`<%= 7*7 %>`** enjekte ettim → çıktı **`49`**.
→ Demek ki engine **ERB (Ruby)**. (Fingerprint = "hangi dili konuşuyor?" sorusu; XSS'teki
*context* mantığının sunucu-tarafı karşılığı: orada HTML mi/JS mi diye, burada hangi engine
diye payload değişir.)

---

## 💥 Adım 3 — Exploitation (49'dan RCE'ye)

`7*7=49` ispatı, engine'in girdiyi **gerçekten çalıştırdığını** gösterdi. ERB içinde Ruby kodu
çalıştırabildiğim için matematikten komut çalıştırmaya geçtim:

```erb
<%= system("rm morale.txt") %>
```

- `system(...)` → Ruby'nin işletim sistemi komutu çalıştıran fonksiyonu.
- `rm morale.txt` → labın istediği hedef dosyayı sildi.

Sunucuda komut çalıştı, dosya silindi → **lab çözüldü.** (Command Injection'daki `& whoami`
ile aynı his: artık sunucunun kendi makinesinde iş yapıyoruz.)

---

## 🛡️ Remediation (savunma tarafı)

Birleştirici ilke — tüm Injection ailesinde aynı: **KODU VERİDEN AYIR.**

1. **Kullanıcı girdisini asla şablon metninin içine koyma.** Girdi, şablona **parametre/değişken**
   olarak geçsin (`render template, locals: {name: user_input}`), şablon *stringine* değil.
   (SQLi'deki parameterized query'nin, XSS'teki context-aware encoding'in tam karşılığı.)
2. **Logicless template** tercih et (ör. Mustache) — şablon motoru rastgele kod çalıştıramasın.
3. **Sandbox:** engine'i kısıtlı/sandbox modda çalıştır; tehlikeli fonksiyonları (`system`, dosya
   erişimi) kapat. Ama sandbox'lar sık atlatılır → asıl çözüm 1. madde.
4. **Girdiyi doğrula/kaçışla** ama bunu tek savunma sanma (defans-in-depth'in bir katmanı).

---

## 📝 Notlar / çıkarım

- **SSTI = sunucu tarafı XSS'in büyük ağabeyi:** ikisi de "veri sanılan girdi, kod olarak çalışıyor";
  ama SSTI sunucuda → RCE.
- **İki aşama her zaman:** (1) fingerprint (zararsız math ile engine'i bul), (2) o engine'in diliyle
  payload yaz.
- Keyif notu: **ikinci kez tam puan** verdiğim lab — ilki Command Injection'dı. İkisi de ortak:
  *sunucuda kod çalıştırmak (RCE).* Pusula net: zirve keyfim server-side execution.
