# Dada İstanbul — Web Sitesi Statik Prototipi (dadaistanbul-view)

## Proje Tanımı

Dada İstanbul (yaratıcı ajans, İstanbul) web sitesinin statik prototipi. Mevcut site
(dadaistanbul.com, Glacier/Envato template) yerine brief'e uygun modern, sade, premium
bir ajans deneyimi üretilir.

- **Stack:** Vanilla HTML + CSS + JS. Build pipeline YOK, framework YOK, bundler YOK.
  Sayfalar doğrudan tarayıcıda açılır; local test `python3 -m http.server` ile yapılır.
- **Deploy hedefi:** GitHub Pages, public repo `By4r/dadaistanbul-view`.
- **İçerik kaynağı:** `/Users/gaviaworks/Desktop/Dadaistanbul Sources` (brief docx +
  eski template) ve canlı site dadaistanbul.com (proje isimleri, filtre kategorileri,
  logo). **Kaynaklarda olmayan metin UYDURULMAZ.** Kaynak metin yetmezse boşluk
  `[İÇERİK BEKLENİYOR: …]` placeholder'ı ile işaretlenir ve lead'e raporlanır.
- **İletişim bilgisi güvenliği (KALICI KURAL):** İletişim bilgileri (adres, telefon,
  e-posta) SADECE canlı dadaistanbul.com'dan alınır. Canlıda yoksa
  `[İletişim bilgisi eklenecek]` nötr placeholder'ı kullanılır; ASLA demo telefon/adres
  uydurulmaz veya template'ten kopyalanmaz (template'teki Melbourne/+61 bilgileri
  SAHTEDİR). Demo içerik serbestliği metinler için geçerlidir, iletişim/yasal bilgiler
  için DEĞİLDİR.
- **Dil:** Prototip Türkçe-öncelikli. İngilizce ayrı bir faz (plan.md'de).

## Her Oturum Açılışı

1. `tasks/handoff.md` OKU — güncel durum, bekleyen işler, tuzaklar orada.
2. İşe başlamadan önce `tasks/plan.md` ve `tasks/lessons.md`'ye göz at.

## Agent Team Modeli

- **Lead (bu oturum):** SADECE koordinasyon — görev dağıtır, çıktıları denetler,
  plan/handoff günceller. **Lead kod yazmaz.**
- **Frontend teammate'lar:** Model **Sonnet** (kota ekonomisi; lead Fable/Opus'ta kalır).
  Her teammate'a net dosya sahipliği verilir. **Ortak dosyada (tokens.css, shared.css,
  shell parçaları) full-file overwrite YASAK — sadece targeted edit (Edit tool).**
  Kendi sahip olduğu sayfa dosyasında serbesttir.
- **QA teammate:** Model **Sonnet**. Playwright ile **1440px ve 390px** viewport
  screenshot alır; SS'ler `docs/screenshots/` altına, dosya adında sayfa + viewport +
  tur bilgisiyle (`index-1440-r1.png`). Her QA ajanı KENDİ SS dosyasını yazar,
  başkasınınkini ezmez.
- **FRONTEND-DESIGN SKILL ZORUNLU:** Her frontend teammate, HER sayfa üretiminden önce
  `frontend-design` skill'ini okur ve uygular. Bu talimat spawn prompt'una yazılır.

## Öz-Denetim Loop'u (her sayfa için)

1. Sayfa üret.
2. SS al (1440 + 390).
3. Dört eksende YAZILI öz-değerlendirme: (a) tasks/plan.md'deki modernlik rubriği,
   (b) UI/UX best practice, (c) içerik sadakati (kaynağa uygunluk, uydurma yok),
   (d) kimlik sadakati (token/renk/tipografi sistemine uygunluk).
4. Bulunan sorunları düzelt → tekrar SS.
5. **Max 2 revize turu**, sonra DUR ve durumu raporla — mükemmeliyetçilik döngüsü yok.
6. SS'ler CC'nin kendi değerlendirmesi içindir; Beyar'a SS gösterilmez, kısa yazılı
   rapor yeter.

## Pilot Kuralı (Wave 1)

- Wave 1 = **SADECE index.html**. Tek frontend teammate + tek QA teammate. Tam team yok.
- Beyar'dan **"pilot onaylandı"** gelmeden Wave 2 BAŞLAMAZ.
- Pilot onayıyla token sistemi + shell (header/footer/nav) **KANONİK** olur.
- Wave 2'de kanonik shell KLONLANIR: kaliteyi yükseltmek serbest, yeniden tasarlamak
  YASAK.

## Component Sözlüğü

- `tasks/components.md` TEK kaynaktır. Teammate yeni desen İCAT ETMEZ; ihtiyaç görürse
  lead'e bildirir, lead sözlüğe ekler, sonra kullanılır.
- QA cross-page denetiminde sözlükten desen sapması = **FAIL**.

## Token Sistemi

- TÜM renkler, tipografi ölçeği, spacing, radius, shadow, ease değerleri
  `assets/css/tokens.css` içinde tanımlanır. Sayfa CSS'inde **hardcoded renk/font
  YASAK** — sadece `var(--…)`.

## Görsel Kuralları

- Kare/kapak görselleri `<img>` ile DEĞİL, `div` + `background-image` +
  `background-size: cover` + `background-position: center` ile yapılır.
- Retina için 2x boyut çarpması YAPILMAZ.
- Anlamlı görsellerde erişilebilirlik: `role="img"` + `aria-label`.

## Git Disiplini

- **`git add -A` ve `git add .` YASAK** — dosyalar tek tek, adıyla stage edilir.
- Ayrı concern = ayrı commit (içerik düzeltmesi ile CSS değişikliği aynı commit'e girmez).
- Commit mesajı İngilizce, açıklayıcı, kişisel isim yok.
- **Push için Beyar'ın AÇIK onayı gerekir.** Commit işi oturum sonunda handoff akışına
  bırakılır; ara commit atılmaz.
- `tasks/` ve `docs/screenshots/` gitignore'dadır, ASLA commit'e girmez.

## Deploy / Pages

- Background polling ve "Pages deploy oldu mu" bekleme döngüsü YASAK. Deploy sonrası
  TEK kontrol yapılır, gerisi Beyar'dadır.

## Referanslar (kompozisyon kalitesi için; renk/font ALINMAZ)

1. https://gaviaworks.com
2. https://by4r.github.io/dadamutfak-view/v7-6cu356/anasayfa-portal-v3a.html
   (local kopya: `/Users/gaviaworks/Developer/Projects/dadamutfak/v7-6cu356/`)

Renk paleti + tipografi Dada İstanbul'un KENDİ kimliğinden türetilir
(bkz. tasks/plan.md → Kimlik Önerisi).
