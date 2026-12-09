```
 ███████╗██╗████████╗███████╗     ██████╗██╗      ██████╗ ███╗   ██╗███████╗
 ██╔════╝██║╚══██╔══╝██╔════╝    ██╔════╝██║     ██╔═══██╗████╗  ██║██╔════╝
 ███████╗██║   ██║   █████╗      ██║     ██║     ██║   ██║██╔██╗ ██║█████╗
 ╚════██║██║   ██║   ██╔══╝      ██║     ██║     ██║   ██║██║╚██╗██║██╔══╝
 ███████║██║   ██║   ███████╗    ╚██████╗███████╗╚██████╔╝██║ ╚████║███████╗
 ╚══════╝╚═╝   ╚═╝   ╚══════╝     ╚═════╝╚══════╝ ╚═════╝ ╚═╝  ╚═══╝╚══════╝
```

**Claude Code'a bir URL verin. Karşılığında siteyi açıklayan bir belge ve doğrulanmış, piksellere neredeyse birebir uyan bir yeniden yapım alın.**

`/clone-site https://some.site/` → canlı sayfayı gerçek bir tarayıcıda ölçer, her efekti çalışma zamanındaki kesin parametreleriyle açıklar, sayfayı yeniden oluşturur ve sonucu otomatik piksel karşılaştırmasıyla doğrular.

```
@1440: özgün 8791px klon 8791px | ortalama %0,00 en kötü %0,00
@768:  özgün 10326px klon 10326px | ortalama %0,01 en kötü %0,12
@390:  özgün 12312px klon 12312px | ortalama %0,01 en kötü %0,10
```
<sub>[plinthai.xyz](examples/plinthai-teardown.md) çalıştırmasından gerçek çıktı — GPU canvas'ları maskelenerek DOM izi canlı siteyle karşılaştırıldı.</sub>

---

## Pakette neler var?

Tek depo, tek kurulum, **tek komut**. `/clone-site <url>` tüm süreci yürütür: siteyi klonlar, doğrular, ardından *"Şimdi bunu kendine göre uyarlayalım mı?"* diye sorup `/remix-site`'a devreder. Altta, birlikte çalışan dört beceri bulunur:

```
 /clone-site <url>  ──▶  doğrulanmış klon  ──▶  /remix-site <dir>  ──▶  sizin siteniz
      │                                            │
      ├─ dom-clone       (DOM/CSS hattı)           ├─ belirteçle → yeniden giydir → 3 tasarım → ayar paneli
      └─ shader-extract  (WebGL/canvas hattı)      └─ klonun TEARDOWN / tokens / motion / site dosyalarını okur
```

| Beceri | Komut | Ne yapar? | Gereksinimler |
|---|---|---|---|
| **clone-site** | `/clone-site <url> [--analyze-only]` | Koordinatör. Canlı sayfayı inceler, `TEARDOWN.md` yazar, DOM ile GPU işlerini yönlendirir, projeyi oluşturur ve piksel farkını çalıştırır. | `dom-clone`, `shader-extract` |
| **dom-clone** *(dahili)* | — | DOM/CSS hattı: tam hesaplanmış değerlerden teknik özelliklere ve bileşenlere gider. `clone-site` tarafından çağrılır; menüde gösterilmez. | — |
| **shader-extract** *(dahili)* | — | GPU hattı: tek bir WebGL/WebGPU/canvas yüzeyinin kanıta dayalı yakalanması ve yeniden oynatılması. MIT lisanslı [web-shader-extractor](https://github.com/lixiaolin94/skills) aracını sarar. | — |
| **remix-site** | `/remix-site <clone-dir> [--phase …]` | Doğrulanmış klondan sonraki adım: belirteçlere ayırır → yeniden giydirir (markanız/metniniz/görselleriniz) → üç tasarım yönü sunar → ayar paneli açar. | — |

**Hepsini kurun** (önerilen — `clone-site` iki alt becerisi olmadan çalışmaz):

```bash
git clone https://github.com/cth9191/site-clone.git
cp -r site-clone/skills/* ~/.claude/skills/
```

**Seçerek kurulum:** Yalnızca istediğiniz klasörleri kopyalayın. Asgari kurulumlar:
- Yalnızca analiz (`--analyze-only`): `clone-site` + `dom-clone` + `shader-extract`
- Elinizdeki bir siteyi yeniden uyarlamak: `remix-site` + `clone-site` (`remix-site`, teardown yoksa `clone-site`'ın inceleme betiklerini kullanır)

Kopyalama işleminden sonra Claude Code'u yeniden başlatın (veya yeni bir oturum açın); beceriler `/` altında görünür.

**Tipik oturum:**

```
/clone-site https://www.example.com/          # yaklaşık 10–45 dk → output/www.example.com/ + TEARDOWN.md + QA raporu
# …clone-site "Bunu kendine göre uyarlayalım mı?" sorusuyla biter — evet deyin, remix-site devralsın; ya da daha sonra:
/remix-site output/www.example.com/           # sizden 3 kez girdi ister: marka özeti → tasarım seçimi → panel
```

Her beceri doğal dille de tetiklenebilir (*"Bunu nasıl yapmışlar?"*, *"bunu bana göre uyarla"*, *"üç farklı sürüm hazırla"*); bu yüzden `/` komutlarını kullanmanız çoğu zaman gerekmez.

## Neden geliştirildi?

"Bu web sitesini klonla" denemelerinin çoğu aynı iki nedenle başarısız olur:

1. **Sayfayı ölçmek yerine kaynak kodunu okurlar.** Küçültülmüş bir paket, sitenin *derlenmiş* hâlidir. Sınıf adları hash'lenmiştir, GSAP ayarları closure'larda saklanır, CSS atomiktir. Kaynak kodunu kabaca tarif etmek, neyin gerçekten ekranda olduğunu söylemez.
2. **Kimse sonucu kontrol etmez.** Ekran görüntüsünde "doğru görünen" bir yeniden yapım, genellikle *yapay zekâ işi* hissi veren %2–5'lik hatalar barındırır: aralıklar kaymıştır, yazı kalınlığı yanlıştır, renkler yaklaşık seçilmiştir. Ölçülebilir bir kalite kontrolü olmadan "benziyor" demek yeterli değildir.

Bu beceri ikisini de çözmeye odaklanır. Temel gözlem basit: modern ve tasarım odaklı bir site, **birbirine kaynaşmış iki farklı malzemeden** oluşur — `getComputedStyle()` ile yeniden kurulabilen DOM/CSS ve ayrı araçlar gerektiren GPU/canvas efektleri.

## Ne elde edersiniz?

```
output/<hostname>/
├── TEARDOWN.md          ← okunabilir plan: teknoloji yığını, ölçülmüş tasarım sistemi,
│                          her efektin işleyişi, varlıklar ve oluşturma planı
├── surface-map.json     ← DOM / WEBGL / CANVAS2D / VIDEO olarak etiketlenmiş görsel bölgeler
├── motion.json           ← canlı çalışma zamanından alınan kesin animasyon parametreleri
├── tokens-1440.json      ← sıklığa göre sıralanmış palet, tipografi ölçeği, aralıklar, yazı tipleri…
├── ROUTING.md            ← her bölümün hangi hatta ait olduğu
├── captures/             ← bölümlere göre referans ekran görüntüleri
├── site/                 ← yeniden oluşturulan proje (hedefe göre Vite / Next)
└── qa/                   ← piksel farkı raporu ve kırılım noktalarına göre karşılaştırma görselleri
```

`TEARDOWN.md` içindeki her iddia bir kanıt etiketi taşır: **CONFIRMED** (çalışma zamanı nesnesinden veya hesaplanmış stilden okundu), **OBSERVED** (kaydırma/üzerine gelme taramasında görüldü) ya da **INFERRED** (kanıtlardan çıkarım yapıldı). Böylece ölçümle çıkarımı birbirinden ayırabilirsiniz.

`--analyze-only` seçeneğini kullanırsanız süreç teardown belgesinden sonra durur — "bunu nasıl yapmışlar?" sorusuna yanıt almak birkaç dakika sürer.

## Nasıl çalışır?

```
 ┌─────────────┐   ┌──────────────┐   ┌───────────────┐   ┌───────────┐   ┌───────────┐
 │ 1. İNCELEME │ → │ 2. İSKELET   │ → │ 3. İKİ HAT    │ → │ 4. BİRLEŞTİR│ → │ 5. PİKSEL QA│
 │ araştır +   │   │ uygun en     │   │ DOM ‖ GPU     │   │ GPU'yu DOM │   │ özgünle    │
 │ tara →      │   │ yalın temel  │   │ paralel çalış │   │ kabuğuna   │   │ karşılaştır│
 │ TEARDOWN.md │   │              │   │               │   │ yerleştir  │   │ 3 genişlik │
 └─────────────┘   └──────────────┘   └───────────────┘   └───────────┘   └───────────┘
```

**1. İnceleme** — üç araştırma betiği canlı sayfanın içinde çalışır:

| Betik | Elde ettiği bilgiler |
|---|---|
| `surface-map.js` | Gerçekte hangi bağlamın istendiğine göre sınıflandırılmış tüm canvas'lar (`getContext` ön yüklemesi araçlandırılır), videolar, hareketli SVG'ler ve yumuşak kaydırma izleri → yönlendirme planı |
| `motion-probe.js` | Tüm GSAP tween'leri ve `ScrollTrigger.getAll()` (tetikleyici / sabitleme / başlangıç / bitiş / scrub / değişkenler), keyframe'li WAAPI animasyonları, CSS `@keyframes` ve scroll-timeline'ları, Lenis seçenekleri |
| `tokens-probe.js` | Sıklığa göre sıralanmış palet, tipografi ölçeği, yazı tipleri ve `@font-face` kaynakları, aralık düzeni, köşe yarıçapları, gölgeler, z-katmanları, kırılım noktaları, `:root` özel özellikleri, bölüm haritası ve sabit arayüz öğeleri |

Ardından ekran görüntüleri eşliğinde kaydırma/üzerine gelme/tıklama taraması yapılır. Yalnızca hâlâ açıklanamayan efektler için indirilen paket üzerinde hedefli arama yapılır. İçeriği özetlenmiş bir fetch kullanılmaz.

**2–3. Oluşturma** — DOM hattı için iki yaklaşım:

- **Hızlı aslına uygunluk yolu** (site kapsamla ilişkilendirilmiş CSS kullanıyorsa varsayılandır — Vue `data-v-*`, CSS Modules, Tailwind, styled-components): hidratasyon sonrası HTML ve sitenin kendi stil sayfaları yakalanır.
- **Bileşenleri yeniden oluşturma** (`dom-clone`): kesin hesaplanmış değerlerle bölüm bölüm teknik özellikler çıkarılır ve sürdürülebilir, temiz bileşenler yazılır.

GPU yüzeyleri **`shader-extract`**'e yönlendirilir (Spector.js / WebGPU Inspector ile kanıta dayalı yakalama ve yeniden oynatma). Paket bilinen bir kütüphanenin izlerini taşıyorsa (Paper Shaders, Unicorn Studio, Spline…), uygun yol buna göre seçilir.

**5. Kalite kontrolü** — Playwright + pixelmatch ile özgün ve klon 1440 / 768 / 390 genişliklerinde karşılaştırılır. GPU canvas'ları maskelenir; farklar görünüm dilimlerine göre raporlanır. Böylece rapor yalnızca "fark var" demez, *nerede* olduğunu da gösterir (`y=19800 %16`).

## Kurulum

Yukarıdaki **Pakette neler var?** bölümüne bakın — dört becerinin tümü için tek bir `cp -r` komutu yeterlidir. Gereksinimler: oturumdan kontrol edebileceğiniz bir tarayıcı (`playwright-cli` becerisi…) ve Claude Code.

## Kullanım

```
/clone-site https://www.example.com/
/clone-site https://www.example.com/ --analyze-only
/site-teardown https://www.example.com/          # diğer ad
```

Ya da doğrudan isteyin: *"Bunu nasıl yapmışlar?"*, *"Bu siteyi incele"*, *"Bunu klonla ama hero kısmı WebGL gibi görünüyor"*.

## Sonra kendinize göre uyarlayın: `/remix-site`

Bir klon, *ölçülmüş bir tasarım sistemi ve doğrulanmış bir yapı* demektir — başkasının sitesini kopyalamak amaç değildir. `remix-site`, klon doğrulandıktan sonraki adımdır. Klonun `TEARDOWN.md` dosyasını, belirteçlerini, hareket ayarlarını ve kodunu kullanarak markanıza uygun bir sonuç oluşturur.

```
 ┌────────────────┐   ┌────────────────┐   ┌──────────────────┐   ┌────────────────┐
 │ 0. BELİRTEÇLER │ → │ 1. YENİDEN GİYDİR│ → │ 2. 3 TASARIM YÖNÜ│ → │ 3. AYAR PANELİ │
 │ sabit değerler →│   │ metin · marka ·│   │ geçersiz kılma   │   │ 10–15 canlı    │
 │ var(--rx-*)     │   │ varlıklar · font│   │ dosyaları, yan   │   │ ayar, kalıcı URL│
 │ %0,000 fark     │   │ → şablon        │   │ yana; seçiminiz  │   │ seçiminizden    │
 └────────────────┘   └────────────────┘   └──────────────────┘   └────────────────┘
```

- **Belirteçlere ayırma** — `tokenize-css.js`, klonun stil sayfasını yeniden yazar; ölçülen her değer `var(--rx-<role>, <original>)` üzerinden akar. Yalnızca bildirimler değiştirilir, seçiciler değil — Tailwind'in keyfî değerleri gibi durumlarda güvenlidir.
- **Yeniden giydirme** — zorunlu aşamadır. Metin, özgün sitenin *biçimini* korur (başlık uzunlukları ±%20, kart sayıları); marka öğeleri ayrılmış alanlara yerleştirilir, dekoratif varlıklar özgün referanslardan hareketle yeniden üretilir.
- **Tasarım yönleri** — önce *ince / orta / iddialı* bir değişiklik düzeyi ve aklınızdaki estetik sorulur; sonra beş değil üç seçenek hazırlanır. Her seçenek yalnızca veriden oluşan bir geçersiz kılma dosyasıdır (belirteçler + hareket + shader özellikleri + varlıklar); yan yana karşılaştırılır.
- **Ayar paneli** — seçilen tasarımda `tweak-panel.js` CSS değişkenleri, hareket parametreleri ve shader özellikleri için gruplandırılmış canlı kontroller sunar. Durum `#rx=` içine serileştirilir, böylece her URL paylaşılabilir; ayrıca *Copy JSON* seçeneği bulunur.

```
/remix-site output/www.example.com/
/remix-site output/www.example.com/ --phase panel
```

## Örnek çalışmalar

| Site | Bulunan teknoloji yığını | GPU | 1440'da DOM farkı | Notlar |
|---|---|---|---|---|
| [plinthai.xyz](examples/plinthai-teardown.md) | Next.js + Tailwind + framer-motion | 3 tür Paper Shaders | **%0,00** | Paket okunabilirdi; shader parametreleri doğrudan kopyalandı → kaynakla aynı aslına uygunluk |
| [fin.com](examples/fin-teardown.md) | Nuxt + Lenis + GSAP + CSS scroll-timelines | TresJS küresi + Canvas2D hash ızgarası | **%0,02** | Küre, doğrulanmış uniform değerlerinden yaklaşık olarak yeniden oluşturuldu; hash ızgarası… |

Her iki teardown da çıktı örnekleri olarak [`examples/`](examples/) klasöründe; ayrıca [QA aracı](examples/qa-diff.mjs) da burada bulunur.

## Yapabildikleri ve sınırları

**Piksel düzeyinde eşleşme ve doğrulama:** yerleşim, tipografi, renk, aralıklar, görseller, CSS animasyonları, kaydırma tabanlı CSS ve üzerine gelme durumları. Özellikle kapsamlı/yardımcı CSS kullanan framework sitelerinde başarılıdır — yani modern sitelerin çoğunda.

**Yakın sonuç, açıkça etiketlenmiş:** özel WebGL/shader efektleri. Dokular, uniform değerler, kamera ve kaydırma durumları çalışma zamanından alınır; yeniden yapılan efekt aynı görünümü verir ama aynı shader değildir.

**Gözlemle yeniden oluşturulanlar:** JS durum makineleri (tema geçişleri, içerik değişimleri). Uygulamadan önce her geçişin çevresindeki eşikler hassas biçimde örneklenir — geçiş çoğu zaman ara değerlerden ziyade ikili bir durumdur.

**Çalışmadığı durumlar:** bot engelleri / Cloudflare sınamaları, giriş gerektiren sayfalar, kullanıcıya özel sunucu içeriği ve önemli işlevleri arka uca bağlı olan uygulamalar. Bu araç *sayfayı* klonlar, uygulamayı değil.

## Yeniden öğrenmenize gerek kalmasın diye edinilen dersler

- Playwright'ta başlatma betikleri fonksiyon kapsamındadır — araştırma betikleri `window` nesnesine aktarılmalıdır (`build-bundle.js` bunu yapar).
- QA bağlamında `reducedMotion: 'reduce'` kullanmak özgün sayfanın JS davranışını değiştirir ve hayalet farklara neden olur. Hareketi enjekte edilen CSS ile dondurun.
- `waitUntil: 'networkidle'`, Vite geliştirme sunucusundaki HMR soketi nedeniyle beklemede kalır.
- Sayfa yüklenirken hesaplanan kaydırma tetikleyicileri, tembel yüklenen görseller düzeni kaydırınca geçersizleşir; belge yüksekliği değiştiğinde yenileyin.
- SPA çerçeveleri yalnızca etkin durumu işler — etkin olmayan sekme panelleri yakalamada bulunmaz. Her sekmeye tıklayıp ayrı ayrı görüntü alın.
- Bir sınıf geçişinin hiçbir etkisi olmadığını varsaymadan önce CSS değişkeni sürücülerini (`color-mix(... var(--progress))`) kontrol edin.
- Özgün sayfa bir efekt sarmalayıcısını koşullu oluşturuyorsa, yedek görünümün boş kutu göstermemesi için montaj öğeniz görsel olarak etkisiz olmalıdır.

Ayrıntıların tamamı [`skills/clone-site/references/`](skills/clone-site/references/) altında.

## Kullanım ilkeleri

Klonlama işlemini taşıma, kendi kaybolan kaynak kodunuzu kurtarma veya bir yapının nasıl çalıştığını öğrenme amacıyla kullanın. Başkasının markasını ya da tasarımını kendinizinmiş gibi sunmayın ve bunu kimlik avı veya taklit amacıyla kullanmayın —

## Katkıda bulunanlar

`shader-extract`, lixiaolin94 tarafından geliştirilen MIT lisanslı [web-shader-extractor](https://github.com/lixiaolin94/skills) aracını sarar — [`ATTRIBUTION.md`](skills/shader-extract/ATTRIBUTION.md) dosyasına bakın. Teardown…

## Lisans

Depodaki her şey MIT lisanslıdır; vendored motor kendi upstream MIT lisansını taşır.
