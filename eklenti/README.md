# Tepsi — logseq-tepsi için Logseq Eklentisi

<p align="center">
  <a href="https://github.com/Ercaner1988/logseq-tepsi/blob/main/eklenti/README.md">🇹🇷 Türkçe</a> | <a href="https://github.com/Ercaner1988/logseq-tepsi/blob/main/eklenti/README.en.md">🇬🇧 English</a>
</p>

<p align="center">
  <a href="https://github.com/Ercaner1988/logseq-tepsi/releases"><strong>⬇️ İndir (Sürümler)</strong></a> • <a href="#yenilikler"><strong>📰 Yenilikler</strong></a> • <a href="https://github.com/Ercaner1988/logseq-tepsi#readme"><strong>🖥️ Tepsi aracı</strong></a> • <a href="https://github.com/Ercaner1988/logseq-tepsi/issues"><strong>🐞 Sorun bildir</strong></a> • <a href="https://github.com/Ercaner1988/logseq-tepsi/blob/main/eklenti/LICENSE"><strong>⚖️ Lisans</strong></a>
</p>

> **Tepsi:** Logseq'i tek tıkla ya da `Ctrl+Shift+X` ile Windows sistem tepsisine gizler, tepsi aracının durumunu gösterir, anında not açar, Logseq açılınca kaldığınız sayfaya döner ve tepsi aracının tüm ayarlarını Logseq'in ayar sayfasından yönetmenizi sağlar. Arayüz Türkçe ve İngilizce.

<p align="center">
  <img src="https://raw.githubusercontent.com/Ercaner1988/logseq-tepsi/main/docs/gorsel/logseq-arac-cubugu.png" alt="Logseq araç çubuğundaki Tepsi düğmesi">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Ercaner1988/logseq-tepsi/main/docs/gorsel/tepsi-menusu.png" alt="Tepsi menüsü ve Ayarlar alt menüsü">
</p>

---

## 📑 İçindekiler ve Sekmeli Dizin

<details open>
<summary><strong>[Ağaç Dizinini Daralt / Genişlet]</strong></summary>

- [Ne işe yarar](#ne-işe-yarar)
  - [Komutlar ve kısayol](#komutlar-ve-kısayol)
- [Gereksinim](#gereksinim)
- [Kurulum](#kurulum)
- [Örnek kullanım](#örnek-kullanım)
- [Ayarlar](#ayarlar)
  - [Dil (Türkçe / English)](#dil-türkçe--english)
- [Mimari](#mimari)
  - [Modüller](#modüller)
  - [Yerel uç sözleşmesi](#yerel-uç-sözleşmesi)
- [Sorun giderme](#sorun-giderme)
- [Geliştirme ve sınama](#geliştirme-ve-sınama)
- [Sınırlar](#sınırlar)
- [Bağımlılıklar](#bağımlılıklar)
- [Yenilikler](#yenilikler)
- [Lisans](#lisans)

</details>

---

## Ne işe yarar

Logseq masaüstü uygulamasının tepsi özelliği yoktur. Bu boşluğu [logseq-tepsi](https://github.com/Ercaner1988/logseq-tepsi#readme) adlı küçük bir Windows aracı doldurur: Logseq'in penceresini bildirim alanına gizler, genel kısayolları tutar. **Tepsi** eklentisi bu aracın Logseq içindeki kumandasıdır.

Eklenti pencereyi kendisi gizleyemez: Logseq eklentileri yalıtılmış bir iframe içinde çalışır ve pencereye erişemez. Bunun yerine aracın yalnız bu bilgisayardan erişilebilen yerel ucuna (`127.0.0.1:47123`) istek atar. Araç kapalıysa eklenti yine yüklenir, yalnız uyarı verir.

| Parametre | Değer | İşletimsel rol |
|---|---|---|
| **Sürüm** | `0.2.1` | Tepsi aracıyla aynı sürüm numarası |
| **Eklenti kimliği** | `logseq-tepsi` | Klasör adı; `logseq://` adresleri bu kimlikle eklentiye ulaşır |
| **Ağ** | Yalnız `127.0.0.1` | Dış ağa hiç istek atılmaz |
| **Dil** | Türkçe / English | Varsayılan: Logseq'in arayüz dilini izler |
| **Sınama** | 137 birim sınaması | `bun test`, sahte `fetch` ve sahte Logseq API'siyle |
| **Çalışma zamanı bağımlılığı** | `@logseq/libs` 0.3.4 | Tek bağımlılık |

<details>
<summary><strong>1.1 Tepsiye gizleme</strong></summary>

Araç çubuğundaki Tepsi düğmesi, `Tepsi: Logseq'i tepsiye gizle` komutu ya da `Ctrl+Shift+X` (Mac'te `Cmd+Shift+X`) Logseq'i tepsiye gizler. Eklenti aracın `POST /gizle` ucunu çağırır. Geri getirmek için tepsi simgesine tıklamak ya da aracın genel kısayolu (`Ctrl+Alt+L`) yeter.

</details>

<details>
<summary><strong>1.2 Durum ve açılış denetimi</strong></summary>

`Tepsi: durum` aracın çalışıp çalışmadığını, sürümünü ve gizli pencere sayısını gösterir. Logseq açılırken araç çalışmıyorsa eklenti bir kez uyarır (ayardan kapatılabilir). `Tepsi: aracı başlat` kapalı aracı başlatmayı dener; ayrıntı [Sorun giderme](#sorun-giderme) bölümünde.

</details>

<details>
<summary><strong>1.3 Anında not</strong></summary>

Tepsi aracının genel kısayolu (`Ctrl+Alt+N`) ya da tepsi menüsündeki "Anında not", Logseq'e şu adresi gönderir:

```text
logseq://x-callback-url/invokeCommand?action=plugin.logseq-tepsi.models.anindaNot&payload=<hedef>
```

Eklenti bunu `provideModel({ anindaNot })` ile karşılar ve hedefe göre bugünün günlük sayfasının sonuna ya da yeni bir "Not YYYY-MM-DD HH:mm" sayfasına boş bir blok açıp imleci oraya koyar. Aynı iş `Tepsi: anında not` komutuyla da çalışır.

<details>
<summary><strong>Akış ayrıntısı (<code>src/not.ts</code>)</strong></summary>

Logseq API'si `DefterApi` arayüzüyle enjekte edilir, mantık birim sınamalıdır.

- **Günlük:** önce `:block/journal-day` sorgusu (bugünün `YYYYMMDD` değeri), sayfa yoksa `createJournalPage("YYYY-MM-DD")`.
- **Yeni sayfa:** `createPage` ile "Not YYYY-MM-DD HH:mm" (yerel saat); ad doluysa ` 2`, ` 3` … eklenir.
- Ardından `appendBlockInPage(sayfa, "")` ile boş blok, `pushState('page', {name: <uuid>})` ile sayfaya gidiş, 300 ms bekleme ve `editBlock(uuid)`.
- Herhangi bir Logseq çağrısı hata verirse etkin dilde ileti gösterilir, eklenti çökmez.

**Model adları ve payload.** Araç adresle şu işlevleri çağırır: `anindaNot` (payload `gunluk` ya da `yeni_sayfa`; geçersizse eklenti ayarı `notHedefi`, o da yoksa günlük) ve `apiSunucusu` (payload `baslat` ya da `durdur`). Logseq 2.0.2 asar'ında doğrulandı: `invokeCommand`, `action` değerini `.` ile bölüp `plugin.<kimlik>.models.<işlev>` biçimini ister ve modeli `payload` dizgesini ilk argüman olarak vererek çağırır ([kök README'de doğrulama durumu](https://github.com/Ercaner1988/logseq-tepsi#doğrulama-durumu-ve-sınırlar)).

</details>

</details>

<details>
<summary><strong>1.4 Kalınan sayfaya dönüş</strong></summary>

Eklenti `onRouteChanged` ile son açık sayfanın adını (grafla birlikte) kendi deposunda tutar. Logseq açılınca, ayar açıksa, siz henüz bir sayfaya gitmediyseniz ve sayfa hâlâ varsa oraya gider. Sayfa silinmişse sessizce ana sayfada kalınır.

<details>
<summary><strong>Ayrıntı (<code>src/kalinan.ts</code>)</strong></summary>

- Yalnız `/page/:name` rotaları saklanır.
- Depo: önce `logseq.FileStorage` (eklenti deposu), olmazsa iframe `localStorage`. Erişim hatası fırlatan katman atlanır; hiçbiri çalışmazsa kayıt sessizce atlanır.
- Açılışta 1,5 sn beklenir, graf yüklenene kadar (en çok 10 sn) yoklanır. Kullanıcı bu arada bir sayfaya gittiyse (`gezildi`) ya da kayıt başka grafa aitse hiçbir şey yapılmaz.
- Anında not başlar başlamaz (ilk eşzamansız işten önce) `gezildi` kurulur. Sayfa sorgusu sürerken kurulursa da dönüş `git`ten hemen önce yeniden denetlenip iptal edilir: açılıştaki anında not, kalınan sayfaya dönüşle ezilmez.

</details>

</details>

<details>
<summary><strong>1.5 API sunucusu başlat / durdur (deneysel)</strong></summary>

`Tepsi: API sunucusunu başlat (deneysel)` ve `… durdur (deneysel)` komutları Logseq'in yerel HTTP API sunucusunu yönetmeyi dener. **Bu kanal canlı Logseq'te doğrulanmadı.**

<details>
<summary><strong>Nasıl çalışır (<code>src/sunucu.ts</code>)</strong></summary>

Logseq'in kendi arayüzü sunucuyu `window.apis.doAction` ile yönetir (`ipc :server/do :restart` / `:stop`). Eklenti özellik algılamayla `window.top.apis.doAction` varsa `["server/do", "restart"|"stop", "js-obj"]` dizisini çağırır (asar'daki `decode-main-ipc-message` dizi biçimini kabul eder). Yoksa, erişim `SecurityError` verirse ya da çağrı hata verirse "Logseq bu sürümde izin vermiyor; Logseq'in kendi sunucu menüsünü kullanın." der. İstek gittikten 1,5 sn sonra aracın `/durum` yanıtındaki `api=` satırıyla sunucunun gerçek durumunu bildirir. Eklenti iframe'i ana pencereden yalıtılmışsa kanal kullanılamaz ve uyarı yolu devreye girer.

</details>

</details>

<details>
<summary><strong>1.6 Aracın ayarları Logseq'te</strong></summary>

Tepsi aracının bütün ayarları (küçültme davranışı, tık türü, genel kısayollar, oturumda gizli başlatma, bilgisayarla başlatma, anında not hedefi, API otomatik başlatma, dil) eklentinin ayar sayfasında görünür ve oradan değiştirilir. Tek kaynak aracın `ayar.toml` dosyasıdır; ayrıntı [Ayarlar](#ayarlar) bölümünde.

</details>

### Komutlar ve kısayol

Komut paletinden (`Ctrl+Shift+P`) çalışır. Etiketler arayüz diline göre değişir; komut kimlikleri dilden bağımsızdır.

| Kimlik | Türkçe etiket | İngilizce etiket |
|---|---|---|
| `tepsi-gizle` | Tepsi: Logseq'i tepsiye gizle | Tepsi: hide Logseq to the tray |
| `tepsi-durum` | Tepsi: durum | Tepsi: status |
| `tepsi-baslat` | Tepsi: aracı başlat | Tepsi: start tool |
| `tepsi-aninda-not` | Tepsi: anında not | Tepsi: quick note |
| `tepsi-api-baslat` | Tepsi: API sunucusunu başlat (deneysel) | Tepsi: start API server (experimental) |
| `tepsi-api-durdur` | Tepsi: API sunucusunu durdur (deneysel) | Tepsi: stop API server (experimental) |

Logseq içi kısayol varsayılan olarak `Ctrl+Shift+X`tir (Mac'te `Cmd+Shift+X`) ve yalnız `tepsi-gizle`ye bağlıdır; ayarlardan değişir. Aracın genel kısayolları (`Ctrl+Alt+L`, `Ctrl+Alt+N`) bundan ayrıdır ve her programda çalışır.

## Gereksinim

- **Windows** ve çalışan **logseq-tepsi aracı** (`logseq-tepsi.exe`). Araç [Sürümler](https://github.com/Ercaner1988/logseq-tepsi/releases) sayfasından indirilir; kurulumu [aracın README'sinde](https://github.com/Ercaner1988/logseq-tepsi#kurulum).
- Araç bir kez `logseq-tepsi kur` ile kaydedilirse `Tepsi: aracı başlat` komutu da çalışır (araç `logseq-tepsi://baslat` adresini kaydeder).
- Eklentideki **Araç portu**, aracın portuyla aynı olmalıdır (varsayılan `47123`).

## Kurulum

<details open>
<summary><strong>Sekme A: Logseq pazarından (tavsiye edilen)</strong></summary>

Logseq'te **Eklentiler → Pazar**, "Tepsi" diye aratın, **Kur**. Pazar sürümü [Sürümler](https://github.com/Ercaner1988/logseq-tepsi/releases) sayfasındaki `logseq-tepsi-v*.zip` dosyasıdır; aynı zip elle de kurulabilir: açıp `logseq-tepsi` klasörünü `~/.logseq/plugins/` altına koyun ve Logseq'i yeniden başlatın.

</details>

<details>
<summary><strong>Sekme B: Betikle (geliştirici kipi gerekmez)</strong></summary>

[Bun](https://bun.sh) gerekir. Depoyu indirip `eklenti` klasöründe:

```sh
sh kur.sh            # derler, sınar, ~/.logseq/plugins/logseq-tepsi altına kopyalar
sh kur.sh --sabitle  # ayrıca araç çubuğu düğmesini sabitler (Logseq kapalıyken)
```

Ardından Logseq'i (yeniden) başlatın. Logseq, `~/.logseq/plugins` altındaki her klasörü açılışta eklenti olarak yükler; klasör adı (`logseq-tepsi`) eklenti kimliği olur. `LOGSEQ_DIZIN` ortam değişkeni farklı bir Logseq klasörünü gösterebilir.

</details>

<details>
<summary><strong>Sekme C: Elle</strong></summary>

1. `bun install --frozen-lockfile && bun run build`
2. `package.json`, `icon.svg`, `README.md`, `LICENSE` ve `dist/` klasörünü `~/.logseq/plugins/logseq-tepsi/` içine kopyalayın.
3. Logseq'i yeniden başlatın.

Ya da Logseq'te **Ayarlar → Gelişmiş** bölümünden geliştirici kipini açıp Eklentiler sayfasında "Paketlenmemiş eklenti yükle" ile bu klasörü seçin.

</details>

## Örnek kullanım

1. Logseq açıkken araç çubuğundaki Tepsi düğmesine basın ya da `Ctrl+Shift+X`'e basın: Logseq görev çubuğundan kalkar, tepsiye iner.
2. Tepsi simgesine tıklayın ya da herhangi bir programdayken `Ctrl+Alt+L`'ye basın: Logseq geri gelir.
3. Başka bir programda çalışırken `Ctrl+Alt+N`'ye basın: Logseq öne gelir (kapalıysa açılır) ve bugünün günlük sayfasının sonunda yazmaya hazır boş bir blok açılır.
4. `Ctrl+Shift+P` → `Tepsi: durum`: şuna benzer bir bildirim çıkar: "Tepsi aracı çalışıyor (sürüm 0.2.1). Gizli pencere: 0. Logseq: açık. API sunucusu: kapalı."
5. Eklenti ayarlarında **Anında not nereye yazılsın** değerini `yeni_sayfa` yapın: sonraki anında not "Not 2026-12-11 14:30" gibi yeni bir sayfaya yazılır.

## Ayarlar

"(araç)" ile biten ayarlar tepsi aracının ayarlarıdır ve tek kaynakları aracın `ayar.toml` dosyasıdır. Eklenti açılışta `GET /ayar` ile bunları okuyup ayar sayfasını araçtakine eşitler; sayfada değiştirdiğinizde `POST /ayar` ile araca yazar (araçtan gelen eşitleme geri yazmaz, döngü olmaz).

| Ayar | Varsayılan | Açıklama |
| --- | --- | --- |
| Araç portu | `47123` | Aracın yerel uç portu |
| Açılışta araç yoksa uyar | açık | Logseq açılırken tek seferlik uyarı |
| Tepsiye gizle kısayolu | `mod+shift+x` | Logseq içi kısayol. Boş bırakılırsa kısayol atanmaz; değişiklik eklenti yeniden yüklenince geçerli olur |
| Küçültme düğmesi (araç) | `tepsi` | `tepsi` ya da `gorev_cubugu`: küçültünce Logseq tepsiye mi gizlensin, görev çubuğunda mı kalsın |
| Tepsi simgesi tıkı (araç) | `tek` | `tek` ya da `cift`: hangi tık göster/gizle yapar |
| Logseq kapalıyken tık Logseq'i açsın (araç) | açık | Kapalıyken tepsi simgesine tıklamak Logseq'i başlatsın mı |
| Genel kısayol: Logseq'i göster/gizle (araç) | `Ctrl+Alt+L` | Her programda çalışan genel kısayol (yalnız ASCII); boş = kapalı. Logseq içi kısayoldan ayrıdır |
| Oturum açılınca Logseq'i gizli başlat (araç) | kapalı | Araç başlangıç kısayolundan başlarsa Logseq'i başlatıp tepsiye gizler |
| Bilgisayar açılınca aracı başlat (araç) | kapalı | Başlangıç klasöründeki araç kısayolunu koyar ya da siler |
| Anında not: genel kısayol (araç) | `Ctrl+Alt+N` | Her programda çalışan genel kısayol; Logseq'i gösterir (kapalıysa başlatır) ve not satırı açar. Boş = kapalı |
| Anında not nereye yazılsın (araç) | `gunluk` | `gunluk`: bugünün günlük sayfasının sonuna boş blok. `yeni_sayfa`: "Not YYYY-MM-DD HH:mm" adlı sayfa (çakışırsa sonuna sayı) |
| Logseq açılınca kaldığım sayfaya dön (araç) | açık | Açılışta, henüz gezinmediyseniz, son sayfaya gider |
| Logseq açılınca API sunucusu otomatik başlasın (araç) | kapalı | Logseq'in `configs.edn` `:server/autostart` değeri. Logseq açıkken yazılamaz: araç bekletir, Logseq kapanınca uygular; eklenti bunu "Logseq kapanınca uygulanacak" diye bildirir |
| Dil / Language (araç) | `otomatik` | `otomatik`, `tr` ya da `en`; ayrıntı aşağıda |

<details>
<summary><strong>Eşitleme hataları nasıl ele alınır</strong></summary>

- **Araç çalışmıyorsa** değişiklik iletilemez: eklenti bunu bir uyarıyla bildirir ve ayar, eklenti bir sonraki açılışta araçtaki değere döner.
- **Araç değeri reddederse** (örneğin geçersiz kısayol, iki kısayolun aynı olması) nedeni gösterilir ve ayar araçtaki değere geri alınır.
- **Yanıt zaman aşımına düşerse ya da 503 gelirse** (araç değişikliği uygulamış olabilir) ayar araçtaki gerçek değerle eşitlenir.
- **API otomatik başlatma:** araç sonucu `POST /ayar` yanıtında söyler (yazıldı / beklemede / hata). Hata olursa (beklenmeyen dosya yapısı) eklenti nedenle birlikte uyarır ve ayarı araçtaki değere geri alır.

</details>

### Dil (Türkçe / English)

Etkin dil `dil` ayarından çıkar (`src/metin.ts`, saf `dilKarar` işlevi): `tr` ya da `en` seçiliyse o; `otomatik`te Logseq'in arayüz dili (`logseq.App.getUserConfigs()` içindeki `preferredLanguage`; `tr` ile başlıyorsa Türkçe, değilse ya da okunamazsa English). `dil` ayarı tepsi aracıyla da eşitlenir (`GET/POST /ayar`, anahtar `dil`).

<details>
<summary><strong>Dil değişince ne zaman yenilenir</strong></summary>

Logseq 2.0.2 asar'ı ve eklenti kitaplığı kodu okunarak belirlendi; **canlı Logseq'te denenmedi**.

- **Bildirimler:** hemen. Her bildirim gösterildiği anda etkin dilin tablosundan üretilir.
- **Komut paleti etiketleri:** hemen. Eklenti dil değişince her komutu `registerCommandPalette`in döndürdüğü siliciyle siler ve yeni etiketle yeniden kaydeder (silmeden yeniden kaydetmek komutu yinelerdi). Komut kimlikleri ve model adları (`anindaNot`, `apiSunucusu`) hiç değişmez; araç adresleri bundan etkilenmez.
- **Araç çubuğu düğmesi ipucu:** hemen (Logseq `register-plugin-ui-item` aynı anahtarlı öğeyi değiştirir).
- **Ayar sayfası:** şema hemen yeniden gönderilir (`useSettingsSchema` yeniden çağrılabilir); zaten açık bir ayar penceresi kendini yenilemeyebilir, kapatıp açın. `enum` seçenekleri (`tepsi`, `gorev_cubugu`, `otomatik`, `tr`, `en` …) Logseq'te değerin kendisi olarak görünür, ayrı etiketleri yoktur; bu yüzden çevrilmez, açıklamalar anlamlarını söyler.

**Eski araç sürümleri** `dil` satırı döndürmez. Bu hata değildir: ayar yalnız eklentide yaşar ve araca gönderilmez (eski araç bilinmeyen anahtarı reddederdi; araç henüz okunamadıysa da gönderilmez, ilk başarılı `GET /ayar` eşitler). Araç bir ayarı `400` ile reddederse gösterilen neden aracın kendi dilinde gelir; eklenti çevirmez.

</details>

## Mimari

Eklenti, Logseq ile tepsi aracı arasında ince bir köprüdür. Logseq'e bağlanan tek dosya `src/main.ts`'tir; geri kalan mantık Logseq'ten ve ağdan bağımsız, enjekte edilen arayüzlerle sınanabilir saf modüllerdir.

```text
Logseq (eklenti iframe'i)                       Windows
┌─────────────────────────────┐                 ┌──────────────────────────┐
│ main.ts  ── komut, düğme,   │  HTTP + başlık  │ logseq-tepsi.exe         │
│             ayar şeması     │ ──────────────▶ │ 127.0.0.1:47123          │
│ eylemler.ts / ayar.ts       │  X-Logseq-Tepsi │ /durum /gizle /goster    │
│ ag.ts (fetch, 3 sn)         │                 │ /ayar                    │
│ not.ts  kalinan.ts          │ ◀────────────── │ logseq://…invokeCommand  │
│ sunucu.ts  metin.ts         │  anında not,    │ (Ctrl+Alt+N, tepsi menü) │
└─────────────────────────────┘  API başlat     └──────────────────────────┘
```

Aracın kendi yapısı (7 Rust sandığı) için kök depodaki [mimari şemasına](https://github.com/Ercaner1988/logseq-tepsi#mimari) bakın.

### Modüller

| Dosya | Görev |
|---|---|
| `src/main.ts` | Logseq API'sine tek bağlantı: araç çubuğu düğmesi, komutlar, kısayol, ayar şeması, `provideModel`, rota izleme |
| `src/eylemler.ts` | Gizle, durum, başlat eylemleri; Logseq'e bağımlılık almadan sınanır |
| `src/ag.ts` | Yerel uca istekler; hata sınıfları `kapali`, `yasak`, `zaman-asimi` (3 sn), `beklenmedik` |
| `src/ayar.ts` | Araç ayarlarıyla eklenti ayarları arasındaki eşleme ve doğrulama |
| `src/not.ts` | Anında not akışı (`DefterApi` enjekte) |
| `src/kalinan.ts` | Kalınan sayfanın saklanması ve açılışta dönüş |
| `src/sunucu.ts` | API sunucusu başlat/durdur (deneysel) |
| `src/metin.ts` | Kullanıcıya görünen bütün metinler, iki dilde tek tablo (`Record<Dil, Metinler>`) |
| `src/mesajlar.ts` | Etkin dile göre metin seçen ince cephe |

### Yerel uç sözleşmesi

Adres `http://127.0.0.1:<port>`; her istekte `X-Logseq-Tepsi: 1` başlığı zorunludur (araç başlıksız istekleri reddeder).

| İstek | Yanıt |
| --- | --- |
| `GET /durum` | `200 text/plain`: `logseq-tepsi <sürüm>`, `gizli=<sayı>`, `logseq=<acik\|kapali>` satırları; yeni araçlar ayrıca `api=<acik\|kapali>` satırı ekler (eski yanıtlarda yoktur, eklenti ikisini de kabul eder) |
| `POST /gizle` | `204` |
| `POST /goster` | `204` |
| `GET /ayar` | `200 text/plain`: `anahtar=değer` satırları (`kucultme`, `tik`, `kapaliyken_tik_acar`, `kisayol_goster_gizle`, `oturumda_gizli_baslat`, `baslangicta_calis`, `kisayol_not`, `not_hedefi`, `kalinan_sayfa`, `api_otomatik_baslat`, `api_otomatik_bekleyen`; yeni araçlarda ayrıca `dil=otomatik\|tr\|en`) |
| `POST /ayar` | Gövde: bir ya da birkaç `anahtar=değer` satırı. Başarıda `204`; gövde `api_otomatik_baslat` içeriyorsa `200` + `api_otomatik_baslat=yazildi\|beklemede\|hata` (hatada ayrıca `api_otomatik_neden=...`); geçersizse (iki kısayolun aynı olması, iki eşzamanlı istek arasındaki çakışma dahil) `400` + neden; pencere sahibi zamanında yanıt vermezse `503` |

<details>
<summary><strong>CORS ve köken</strong></summary>

Eklentinin iframe'i `Origin: lsp://logseq.io` ile istek atar (bazı kurulumlarda `lsp://logseq.com`). Özel başlık gönderildiği için tarayıcı önce bir `OPTIONS` ön denetimi yapar; araç buna `Access-Control-Allow-Origin` (yalnız izinli kökenler için), `Access-Control-Allow-Headers: X-Logseq-Tepsi` ve `Access-Control-Allow-Methods: GET, POST, OPTIONS` ile yanıt verir.

</details>

## Sorun giderme

<details>
<summary><strong>"Tepsi aracı çalışmıyor" uyarısı çıkıyor ama tepsi simgesi duruyor</strong></summary>

Eklenti ayarlarındaki **Araç portu**nun aracın portuyla (varsayılan `47123`) aynı olduğunu denetleyin. Port yanlışsa düğme ve komutlar aracı bulamaz. CORS ön denetimi reddedildiğinde de aynı uyarı çıkar, çünkü tarayıcı iki durumu ayırt ettirmez.

</details>

<details>
<summary><strong>Araç çubuğunda Tepsi düğmesi görünmüyor</strong></summary>

Logseq, bir kez bile bir eklenti düğmesi sabitlendiyse araç çubuğunda yalnız sabitlenmişleri gösterir; öbürleri araç çubuğundaki eklenti menüsünde durur. Tepsi düğmesini orada bulup sabitleyin ya da Logseq kapalıyken `sh kur.sh --sabitle` çalıştırın. Komut paleti ve kısayol bundan etkilenmez.

</details>

<details>
<summary><strong><code>Tepsi: aracı başlat</code> bir onay penceresi açıyor</strong></summary>

Logseq'in `logseq.App.openExternalLink` işlevi yalnız `http(s)` adreslerini açar, özel şemaları sessizce yok sayar. Bu yüzden eklenti `logseq-tepsi://baslat` adresini `window.open` ile açar. Logseq bu adresi yakalar ve `http`, `https`, `mailto` dışındaki şemalar için onay penceresi gösterir. Onaylarsanız Windows adresi kayıtlı uygulamaya (aracın kendisine) yönlendirir; eklenti ardından birkaç saniye `/durum` ucunu yoklayıp sonucu bildirir. Adres kayıtlı değilse önce araçta `logseq-tepsi kur` çalıştırın.

</details>

<details>
<summary><strong>Kısayol değişikliği uygulanmadı</strong></summary>

Logseq içi kısayol (`Tepsiye gizle kısayolu`) eklenti yeniden yüklenince geçerli olur. Aracın genel kısayolları ise hemen uygulanır.

</details>

## Geliştirme ve sınama

```sh
bun install --frozen-lockfile
bun test          # ağ katmanı, ayar eşlemesi, eylemler (sahte fetch) ve iki dilli metinler
bun run build     # dist/main.js + dist/index.html
```

`bun test` 137 sınama koşar (2026-12-11: 137 geçti, 0 kaldı). `test/metin.test.ts` iki dilin anahtar kümesinin eşitliğini, boş metin olmadığını ve İngilizce metinlerde Türkçeye özgü harf bulunmadığını sınar. `node_modules` ve `dist` depoya girmez; `dist` sürüm paketine (GitHub release zip'i) konur. Depodaki CI her itmede eklentiyi derler ve sınar.

## Sınırlar

- Windows odaklıdır; tepsi aracının kendisi Windows'a özgüdür.
- Logseq içi kısayol değişikliği eklenti yeniden yüklenmeden uygulanmaz (genel kısayol hemen uygulanır).
- CORS ön denetimi reddedilirse eklenti bunu "araç çalışmıyor" diye gösterir (tarayıcı ikisini ayırt ettirmez).
- API sunucusu başlat/durdur kanalı ve dil değişikliğinin canlı yenilenmesi Logseq kodu okunarak tasarlandı, canlı Logseq'te doğrulanmadı.

## Bağımlılıklar

| Bağımlılık | Sürüm | Rol |
|---|---|---|
| `@logseq/libs` | `0.3.4` (sabit) | Logseq eklenti API'si |
| [Bun](https://bun.sh) | geliştirme | Derleme (`build.ts`) ve sınama; kullanıcı kurulumunda gerekmez |

## Yenilikler

- **v0.2.1:** Yayın düzeltmesi. v0.2.0 etiketi CRLF sınaması kırık bir commit'te kaldığı için sürüm paketi oluşmamıştı; içerik v0.2.0 ile aynı.
- **v0.2.0:** İki dilli arayüz (Türkçe/English) ve `Dil / Language` ayarı; komut etiketleri, bildirimler, ipucu ve ayar sayfası dil değişince yenilenir. Hakem düzeltmeleri.
- **v0.1.0:** İlk sürüm. Araç çubuğu düğmesi, komutlar, kısayol, açılış denetimi; aracın ayarları eklenti ayar sayfasında; anında not, kalınan sayfaya dönüş, API sunucusu başlat/durdur (deneysel); `kur.sh`.

## Lisans

MIT. Ayrıntı: [LICENSE](https://github.com/Ercaner1988/logseq-tepsi/blob/main/eklenti/LICENSE).
