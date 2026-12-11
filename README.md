# logseq-tepsi — Logseq için Windows Tepsi Aracı ve Eklentisi

<p align="center">
  <a href="README.md">🇹🇷 Türkçe</a> | <a href="README.en.md">🇬🇧 English</a>
</p>

<p align="center">
  <a href="https://github.com/Ercaner1988/logseq-tepsi/releases"><strong>⬇️ İndir (Sürümler)</strong></a> • <a href="#yenilikler"><strong>📰 Yenilikler</strong></a> • <a href="eklenti/README.md"><strong>🧩 Eklenti</strong></a> • <a href="https://github.com/Ercaner1988/logseq-tepsi/issues"><strong>🐞 Sorun bildir</strong></a> • <a href="LICENSE"><strong>⚖️ Lisans</strong></a>
</p>

> **logseq-tepsi:** Logseq'i küçültünce görev çubuğundan kaldırıp sistem tepsisine (bildirim alanı) gizler; tek tıkla ya da `Ctrl+Alt+L` ile geri getirir, `Ctrl+Alt+N` ile anında not açar. Windows aracı (Rust) + Logseq eklentisi ("Tepsi").

<p align="center">
  <img src="docs/gorsel/tepsi-menusu.png" alt="Tepsi menüsü ve Ayarlar alt menüsü">
</p>

<p align="center">
  <img src="docs/gorsel/tepsi-kapali.png" alt="Logseq kapalıyken soluk tepsi simgesi"> <img src="docs/gorsel/logseq-arac-cubugu.png" alt="Logseq araç çubuğundaki Tepsi düğmesi">
</p>

---

## 📑 İçindekiler ve Sekmeli Dizin

<details open>
<summary><strong>[Ağaç Dizinini Daralt / Genişlet]</strong></summary>

- [Ne işe yarar](#ne-işe-yarar)
  - [Sekmeli yetenek kanalları](#sekmeli-yetenek-kanalları)
- [Hızlı başlangıç](#hızlı-başlangıç)
- [Mimari](#mimari)
  - [Sandıklar](#sandıklar)
  - [Tepsi düğmesine basınca ne olur](#tepsi-düğmesine-basınca-ne-olur)
- [Kurulum](#kurulum)
- [Örnek kullanım](#örnek-kullanım)
- [Ayarlar](#ayarlar)
  - [API sunucusu otomatik başlatma](#api-sunucusu-otomatik-başlatma)
- [Yerel uç](#yerel-uç)
- [Güvenlik ve gizlilik](#güvenlik-ve-gizlilik)
- [Sorun giderme](#sorun-giderme)
- [Sınama](#sınama)
- [Doğrulama durumu ve sınırlar](#doğrulama-durumu-ve-sınırlar)
- [Bağımlılıklar](#bağımlılıklar)
- [Yenilikler](#yenilikler)

</details>

---

## Ne işe yarar

Logseq masaüstü uygulamasının tepsi özelliği yok: küçültülen Logseq görev çubuğunda yer kaplar, kapatılınca da tamamen kapanır. **logseq-tepsi** bu boşluğu iki parçayla doldurur:

1. **Tepsi aracı** (`logseq-tepsi.exe`): arka planda çalışan küçük bir Windows programı. Tepsiye Logseq simgesini koyar, Logseq küçültülünce penceresini gizler, genel kısayolları kaydeder ve eklentinin konuşabileceği yalnız-yerel bir uç (`127.0.0.1:47123`) açar.
2. **Logseq eklentisi** ("Tepsi"): Logseq'in içinden aracı yönetir. Araç çubuğuna bir gizle düğmesi, komut paletine komutlar ve ayar sayfası ekler; Logseq açılınca kalınan sayfaya döner.

Araç dış ağa hiç çıkmaz. Logseq'e yalnız şu yollarla dokunur: `Logseq.exe`yi başlatmak, `logseq://` adresiyle eklentiye komut iletmek, Logseq'in `127.0.0.1:12315` API portuna salt bağlantı yoklaması ve Logseq kapalıyken `configs.edn` içindeki tek anahtar (`:server/autostart`).

| Parametre | Değer | İşletimsel rol |
|---|---|---|
| **Sistem tipi** | Rust masaüstü aracı (Win32, tek ikili) + TypeScript Logseq eklentisi | `logseq-tepsi.exe` tepsi süreci; eklenti Logseq'in içinde çalışır |
| **Sürüm** | 0.2.1 | `Cargo.toml`, `eklenti/package.json` |
| **Lisans** | MIT | `LICENSE` |
| **Platform** | Yalnız Windows | `windows-sys` ile Win32 API |
| **Arayüz dili** | Türkçe, English | Araç Windows dilini, eklenti Logseq dilini izler |
| **Yerel uç** | `127.0.0.1:47123` (yalnız döngü adresi) | Eklenti ↔ araç sözleşmesi |
| **Ağ erişimi** | Yok | Dışarıya istek gönderilmez |
| **Boşta yük** | CPU sıfıra yakın | Küçültme olayla yakalanır, yoklama yok |
| **Sınamalar** | 288 Rust + 137 eklenti sınaması | Son ölçüm 2026-12-11, hepsi geçti |

### Sekmeli yetenek kanalları

<details open>
<summary><strong>1.1 Tepsiye gizleme</strong></summary>

- Tepsiye tek simge koyar (Logseq'in kendi simgesi, ipucu "Logseq"). Logseq kapalıyken simge soluk (gri, yarı saydam) görünür ve ipucu "Logseq kapalı, tıklayınca açılır" der (ipucu `tik` ve `kapaliyken_tik_acar` ayarına göre değişir; kısayol kaydedilemediyse "kısayol kaydedilemedi", iki kısayol aynı tuşa ayarlıysa "kısayollar çakışıyor" uyarısı ekler). Durum 2 sn'de bir yoklanır, yalnız değişince simge tazelenir. Simge eklenemezse ya da küçültme kancası kurulamazsa günlüğe yazar ve artan gecikmeyle (1 sn ... 30 sn) yeniden dener; kanca yokken ipucu "küçültme izlenemiyor" der.
- Logseq ana penceresi simge durumuna küçültülünce gizlenir: görev çubuğu düğmesi kalkar (`kucultme = gorev_cubugu` ise gizlenmez). Olay `SetWinEventHook(EVENT_SYSTEM_MINIMIZESTART)` ile yakalanır; yoklama yok, boşta CPU sıfır. Olay `IsIconic` tazelenmeden gelirse kısa gecikmeyle bir kez daha bakılır.
- **Çok pencere:** her pencere ayrı hatırlanır (gizlenenler kümesi). Sol tık: görünür pencere varsa hepsini gizler; yoksa en son gizleneni gösterir (geri yükler, öne getirir); Logseq hiç açık değilse Logseq'i başlatır (`kapaliyken_tik_acar = hayir` ise başlatmaz). Varsayılan `tik = tek` kipinde çift tık tek tık sayılır; `tik = cift` kipinde yalnız çift tık göster/gizle yapar, tek tık hiçbir şey yapmaz.
- **Açılışta tarama:** araç Logseq açıkken başlarsa küçük pencereyi gizler (`kucultme = gorev_cubugu` iken gizlemez); zaten gizli olanı tepsiden geri getirilebilsin diye hatırlar.
- Kapatma (X) düğmesine dokunmaz: Logseq kapanır, araç ve simge kalır.
- **Tek örnek:** ikinci kopya hemen çıkar, ama önce çalışan kopyaya "simgeyi yeniden ekle" iletisi yollar (simge, kanca ve açılış taraması tazelenir).

</details>

<details>
<summary><strong>1.2 Tepsi menüsü</strong></summary>

- Sağ tık menüsü: **Göster**, **Hepsini göster**, **Tepsiye gizle**, **Çıkış**, **Tepsi aracını kapat**, **Anında not**, **API sunucusunu başlat/durdur (deneysel)** ve **Ayarlar** alt menüsü.
- **Çıkış** tüm Logseq ana pencerelerini kapatır (gizliyse önce görünür yapılır, sonra `WM_CLOSE`); araç tepside kalır, simgeye tıklayınca Logseq yeniden açılır.
- **Tepsi aracını kapat** yalnız aracı kapatır, Logseq'e dokunmaz (gizliyse önce gösterir). Oturum kapanırken (`WM_ENDSESSION`) gizli pencere gösterilir.
- API öğesi Logseq kapalıyken soluktur; etiketi sunucunun durumunu söyler. Eklentinin belgesiz `doAction` kanalına dayandığı ve canlı doğrulanmadığı için "deneysel" diye işaretlidir.
- **Ayarlar** alt menüsü [Ayarlar](#ayarlar) tablosundaki her seçeneği içerir; seçim anında uygulanır ve kaydedilir.

</details>

<details>
<summary><strong>1.3 Genel kısayollar</strong></summary>

- `Ctrl+Alt+L` (`kisayol_goster_gizle`): Logseq görünürse gizler, gizliyse gösterir, kapalıysa başlatır.
- `Ctrl+Alt+N` (`kisayol_not`): [anında not](#sekmeli-yetenek-kanalları) açar.
- Kısayollar `RegisterHotKey` ile kaydedilir. Başka bir program tuşu tutuyorsa günlüğe yazılır, ipucu uyarır ve kayıt artan gecikmeyle (1 sn ... 30 sn) yeniden denenir. İki kısayol aynı tuş olamaz; yer değiştirebilirler. Yazım kuralları [Ayarlar](#ayarlar) tablosunda.

</details>

<details>
<summary><strong>1.4 Anında not</strong></summary>

- Genel kısayol `kisayol_not` (varsayılan `Ctrl+Alt+N`) ya da menüdeki **Anında not**: Logseq gizliyse gösterip öne getirir; kapalıysa başlatır ve ana pencere görünene **ve eklenti araca kendini gösterene** kadar bekler (en çok 60 sn, 500 ms aralıkla; eklenti haber vermese de pencere görünürse süre dolunca bir kez denenir).
- Sonra `Logseq.exe "logseq://x-callback-url/invokeCommand?action=plugin.logseq-tepsi.models.anindaNot&payload=<hedef>"` çalıştırır. Adres Logseq'in çalışan örneğine gider ve eklentinin `anindaNot` modelini çağırır: `gunluk` bugünün günlük sayfasının sonuna boş blok, `yeni_sayfa` "Not YYYY-MM-DD HH:mm" adlı sayfa açar (ad çakışırsa sonuna sayı); sayfaya gider ve bloğu düzenlemeye açar.
- **Neden bekleniyor:** eklenti yüklenmeden gelen adres Logseq'te sessizce kaybolur. Hazır işareti, izinli `Origin` ile yetkili bir istek (eklentinin açılıştaki `GET /ayar`ı) gelince temas zamanı (unix ms) olarak kaydedilir. Yalnız ŞU ANKİ ana Logseq sürecinin başlangıcından (`GetProcessTimes`) sonraki temas hazır sayılır; Logseq kapanıp hızla yeniden açılsa bile önceki örneğin teması geçerli olmaz. İşaret Logseq kapalı görüldükçe ve araç Logseq'i kendisi başlatırken sıfırlanır. Bir not hazırlığı sürerken gelen ikinci istek yok sayılır.

</details>

<details>
<summary><strong>1.5 Logseq eklentisi ("Tepsi")</strong></summary>

- **Araç çubuğu düğmesi:** tıklayınca Logseq'i tepsiye gizler.
- **Komut paleti** (`Ctrl+Shift+P`): `Tepsi: Logseq'i tepsiye gizle`, `Tepsi: durum`, `Tepsi: aracı başlat`, `Tepsi: anında not`, `Tepsi: API sunucusunu başlat/durdur (deneysel)`.
- **Eklenti kısayolu:** varsayılan `Ctrl+Shift+X` (Mac'te `Cmd+Shift+X`).
- **Ayar sayfası:** tepsi aracının ayarlarını Logseq'ten değiştirir (araçla `GET/POST /ayar` üzerinden eşitlenir).
- **Kalınan sayfa:** Logseq açılınca son bakılan sayfaya döner (sayfa silinmişse ana sayfada kalınır).
- **Açılış denetimi:** Logseq açılırken araç çalışmıyorsa bir kez uyarır.
- Ayrıntılar: [eklenti/README.md](eklenti/README.md).

</details>

<details>
<summary><strong>1.6 API sunucusu (deneysel)</strong></summary>

- Logseq'in `127.0.0.1:12315` HTTP API sunucusunun çalışıp çalışmadığını kısa bir TCP bağlantısıyla (300 ms) bilir. `GET /durum` sonuna `api=acik|kapali` canlı yoklamayla eklenir; menü etiketi arka plan iş parçacığının 2 sn'de bir güncellediği son durumu kullanır. Logseq kapalıyken yoklanmaz, bu yüzden menü açılışı beklemez.
- Menüden başlat/durdur, eklentinin `apiSunucusu` modelini aynı `logseq://` adres yoluyla çağırır. Eklentinin `window.top.apis.doAction` erişimi canlı doğrulanmadı; bu yüzden menü etiketleri ve eklenti komutları "(deneysel)" diye işaretlidir.
- `api_otomatik_baslat` ayarı Logseq'in `configs.edn` dosyasındaki `:server/autostart` değeridir; ayrıntı: [API sunucusu otomatik başlatma](#api-sunucusu-otomatik-başlatma).

</details>

<details>
<summary><strong>1.7 Dil (Türkçe / English)</strong></summary>

- Tepsi menüsü, Ayarlar alt menüsü, simge ipucu, `kur`/`kaldir` konsol çıktısı, başlangıç kısayolunun açıklaması ve yerel uçtan dönen insan-okunur nedenler (`POST /ayar` 400 gövdesi, `api_otomatik_neden`) `dil` ayarına göre yazılır.
- `otomatik` (varsayılan) Windows görüntü dilini izler (`GetUserDefaultUILanguage`; birincil dil Türkçeyse Türkçe, değilse English); `tr` ve `en` Windows dilini ezer. Ayarlar alt menüsünün sonundaki **Dil** bölümü üç radyo öğesidir; seçim anında uygulanır (ipucu hemen, menü bir sonraki açılışta).
- Metinlerin tamamı `metin/` sandığındadır; her metin iki dilde yazılmıştır, eksik çeviri derlenmez.
- **Dil dışında kalanlar:** ayar anahtarları ve değerleri (`evet`/`hayir`, `tepsi`, ...), yerel uç sözleşmesi (`GET /durum`, `anahtar=değer` gövdeleri, HTTP durum satırları), `gunluk.txt` (iç kayıt, Türkçe) ve `--sina-*` sınama komutlarının çıktısı.

</details>

<details>
<summary><strong>1.8 Logseq yolu, günlük ve DPI</strong></summary>

- **Logseq yolu sabit değil.** Sıra: çalışan ana pencerenin süreç yolu; `%LOCALAPPDATA%\logseq-tepsi\logseq-yolu.txt` (son bilinen yol, araç kendisi yazar); kayıt defteri Uninstall girdileri (HKCU, HKLM, WOW6432Node; `InstallLocation`, `DisplayIcon`, `UninstallString`; `DisplayVersion`ı en yüksek olan önce, sayısal karşılaştırma: `0.10.15` < `2.0.2`); son çare sabit yollar. Sürümü bilinen en yüksek kurulumdan düşük bir yol (örn. 2.x varken eski Squirrel) ayara yazılmaz, ayardan da okunmaz. İlk var olan kullanılır.
- Logseq ayrık süreç olarak başlatılır (`ELECTRON_RUN_AS_NODE` kaldırılır, stdio boş, `DETACHED_PROCESS` + yeni süreç grubu + izin varsa iş nesnesinden kopuk).
- **Günlük:** `%LOCALAPPDATA%\logseq-tepsi\gunluk.txt` (UTC zaman damgası; 64 KB'ta `gunluk.eski.txt`'ye döner; panik iletisi de buraya yazılır).
- **DPI:** çalışma zamanında `PER_MONITOR_AWARE_V2` istenir (manifest yok).

</details>

## Hızlı başlangıç

1. [Sürümler](https://github.com/Ercaner1988/logseq-tepsi/releases) sayfasından `logseq-tepsi.exe`yi indirip kalıcı bir klasöre koyun (ör. `C:\Araçlar\logseq-tepsi\`).
2. Bir kez çalıştırın: `logseq-tepsi kur`. Bu, bilgisayar açılınca aracı başlatan kısayolu ve `logseq-tepsi://` adresini kaydeder. Sonra `logseq-tepsi` ile aracı başlatın (ya da oturumu yeniden açın).
3. Logseq'te **Eklentiler → Pazar → "Tepsi" → Kur**. Araç çubuğunda Tepsi düğmesi belirir.
4. Logseq'i küçültün: pencere tepsiye iner. Simgeye tıklayın ya da `Ctrl+Alt+L`ye basın: geri gelir.

## Mimari

[![logseq-tepsi mimari diyagramı](docs/mimari.svg)](docs/mimari.html)

**[Etkileşimli mimariyi aç](docs/mimari.html)** · GitHub HTML'yi sayfada çalıştırmaz; dosyayı **Raw / Download** ile indirip tarayıcıda açın. Düğümleri seçebilir, haritayı sürükleyip yakınlaştırabilirsiniz. Diyagram Archify-Graft'in çalışma alanı indeksinden (Cargo bağımlılıkları) üretilmiştir; çalışma zamanı yürütme izi değildir.

Tasarım ilkesi: **karar saf kodda, yan etki kabukta.** Ne yapılacağına karar veren her şey (karar tabloları, ayar ayrıştırma, HTTP ayrıştırıcı, EDN düzenleyici, kısayol ayrıştırıcı) Win32'den bağımsız sandıklardadır ve birim sınamayla doğrulanır. Win32 çağrıları yalnız `sistem/` ve ikili sandıkta (`src/`) yapılır.

### Sandıklar

| Sandık | Klasör | Sorumluluk |
|---|---|---|
| `logseq-tepsi` | `src/` | Win32 kabuğu: pencere, tepsi simgesi, ileti döngüsü, ayarların uygulanması (`ayarlar`), anında not/API adresi gönderme (`not_gonder`), TCP sunucusuna köprü (`uc_sunucu`) |
| `logseq-tepsi-cekirdek` | `cekirdek/` | Win32'den bağımsız saf kod: karar tabloları (`mantik`), ayara bağlı davranış (`davranis`), gizlenenler kümesi (`gizlenen`), yol adayları ve kayıt değeri ayrıştırma (`yollar`), `ayar.toml` okuma/yazma (`ayar`), menü modeli (`menu`), `logseq://` adresi ve Logseq-hazır kararı (`not`), günlük biçimi (`gunluk`), komut satırı (`komut`) |
| `logseq-tepsi-metin` | `metin/` | Kullanıcıya görünen TÜM metinler (Türkçe ve English), `dil` tercihi ve `LANGID` → dil kararı; bağımlılıksız. `gunluk.txt` metinleri burada değil |
| `logseq-tepsi-kisayol` | `kisayol/` | Genel kısayol dizgesi ayrıştırıcısı ve kayıt planı (önce bırak, sonra kaydet); yalnız `metin`e bağlı |
| `logseq-tepsi-uc` | `uc/` | Yerel uç: HTTP ayrıştırıcı ve yetki kararı (`uc`), bağlantı başına iş parçacıklı TCP sunucusu (`sunucu`), pencere sahibine eşzamanlı ayar devri (`devir`), `/durum` önbelleği (`onbellek`) |
| `logseq-tepsi-logseq` | `logseq/` | Logseq tarafı (Win32'siz): `configs.edn` için dar EDN düzenleyici (`edn`), yedekli atomik yazım (`yapilandirma`), API sunucusu yoklaması ve `api_otomatik_baslat` karar tablosu (`api`) |
| `logseq-tepsi-sistem` | `sistem/` | Windows katmanı: kayıt defteri (`kayit`), başlangıç kısayolu ve `kur`/`kaldir` (`kurulum`), Windows görüntü dili (`dil`), genel kısayol kaydı (`tus`), soluk tepsi simgesi (`soluk`), süreç sorguları (`surec`) |
| Eklenti | `eklenti/` | TypeScript Logseq eklentisi (Bun ile derlenir ve sınanır); yerel uca `fetch` ile bağlanır |

### Tepsi düğmesine basınca ne olur

1. Logseq'teki **Tepsi** düğmesi (eklenti) `POST http://127.0.0.1:47123/gizle` isteği gönderir; istek `X-Logseq-Tepsi: 1` başlığını ve eklentinin kökenini (`Origin: lsp://logseq.io`) taşır.
2. Aracın yerel ucu (`uc/`) isteği kendi iş parçacığında okur, başlığı, kökeni ve `Host`u denetler; uymayan istek 403 alır.
3. Uç işi pencereye yapmaz: `PostMessageW` ile aracın gizli ileti penceresine devreder ve hemen `204` döner.
4. İleti penceresi (`src/`) görünür bütün Logseq ana pencerelerini gizler ve gizlenenler kümesine ekler; görev çubuğu düğmesi kalkar.
5. Tepsi simgesine tıklamak ya da `Ctrl+Alt+L` en son gizlenen pencereyi geri getirir.

Eklenti aracı **ayarlarındaki "Araç portu"** üzerinden bulur (varsayılan `47123`). Araç bu portta dinlemiyorsa eklenti "Tepsi aracı çalışmıyor ya da erişilemiyor" der; bkz. [Sorun giderme](#sorun-giderme).

## Kurulum

<details open>
<summary><strong>Sekme A: Hazır ikili (tavsiye edilen)</strong></summary>

1. [Sürümler](https://github.com/Ercaner1988/logseq-tepsi/releases) sayfasından `logseq-tepsi.exe`yi indirip kalıcı bir klasöre koyun.
2. Bir kez çalıştırın:

```sh
logseq-tepsi kur
```

</details>

<details>
<summary><strong>Sekme B: Kaynaktan derleme</strong></summary>

```sh
git clone https://github.com/Ercaner1988/logseq-tepsi.git
cd logseq-tepsi
cargo install --path . --locked
logseq-tepsi kur
```

</details>

<details>
<summary><strong>Sekme C: Logseq eklentisi</strong></summary>

- **Pazardan:** Logseq'te Eklentiler → Pazar → "Tepsi" → Kur.
- **Zip'ten:** [Sürümler](https://github.com/Ercaner1988/logseq-tepsi/releases) sayfasındaki `logseq-tepsi-v*.zip`'i açıp `logseq-tepsi` klasörünü `~/.logseq/plugins/` altına koyun, Logseq'i yeniden başlatın.
- **Kaynaktan:** `cd eklenti && sh kur.sh` (derler, sınar, `~/.logseq/plugins/logseq-tepsi` altına kopyalar). Ayrıntı: [eklenti/README.md](eklenti/README.md).

</details>

<details>
<summary><strong>Sekme D: <code>kur</code> ve <code>kaldir</code> ne yapar</strong></summary>

`kur` (idempotent, ne yaptığını yazar; çıktının dili `ayar.toml`daki `dil` ayarına, dosya yoksa Windows diline göredir; `kur` ayar dosyasına yazmaz):

- `%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup\Logseq-tepsi.lnk` başlangıç kısayolunu `--oturum` argümanıyla oluşturur (`oturumda_gizli_baslat` yalnız bu argümanla başlayınca geçerlidir). Kısayol varsa ve aynı exe'yi aynı argümanla gösteriyorsa dokunmaz; başka exe'yi gösteriyorsa, argümanı farklıysa (eski kurulum) ya da bozuksa yeniden yazar ve bunu söyler.
- `HKCU\Software\Classes\logseq-tepsi` URL şemasını yazar (`"<exe>" --url "%1"`). `--url` argümanı yalnız aracı başlatır (çalışıyorsa mevcut kopyaya "simgeyi yeniden ekle" gider).
- Görev Zamanlayıcı kullanılmaz.

`logseq-tepsi kaldir`: yalnız kendi eklediği kısayolu ve şema anahtarını siler.

</details>

## Örnek kullanım

| Komut | Sözdizimi | Etki |
|---|---|---|
| Başlat | `logseq-tepsi` | Aracı başlatır; zaten çalışıyorsa simgeyi tazeler ve çıkar |
| Oturum başlangıcı | `logseq-tepsi --oturum` | Başlangıç kısayolunun kullandığı kip; `oturumda_gizli_baslat = evet` ise Logseq'i gizli başlatır |
| Kur | `logseq-tepsi kur` | Başlangıç kısayolu + `logseq-tepsi://` URL şeması |
| Kaldır | `logseq-tepsi kaldir` | Yalnız kendi eklediklerini siler |
| Durum | `curl -H "X-Logseq-Tepsi: 1" http://127.0.0.1:47123/durum` | Sürüm, gizli pencere sayısı, Logseq ve API durumu |
| Gizle | `curl -X POST -H "X-Logseq-Tepsi: 1" http://127.0.0.1:47123/gizle` | Görünür Logseq pencerelerini tepsiye gizler |
| Ayar | `curl -X POST -H "X-Logseq-Tepsi: 1" --data "tik=cift" http://127.0.0.1:47123/ayar` | Ayarı anında uygular ve kaydeder |

## Ayarlar

Tek kaynak: `%LOCALAPPDATA%\logseq-tepsi\ayar.toml` (TOML; değerler dizge, `evet`/`hayir`). Tepsi menüsündeki **Ayarlar** alt menüsü, eklenti ayarları ve `GET/POST /ayar` aynı ayarları okur ve yazar; seçim anında uygulanır ve atomik olarak (geçici dosya + yeniden adlandırma) kaydedilir.

| Anahtar | Değerler (varsayılan ilk) | Ne yapar |
| --- | --- | --- |
| `kucultme` | `tepsi`, `gorev_cubugu` | `tepsi`: küçültünce Logseq tepsiye gizlenir. `gorev_cubugu`: küçültme kancası gizlemez (menüdeki "Tepsiye gizle" ve `POST /gizle` yine gizler) |
| `tik` | `tek`, `cift` | Tepsi simgesinde hangi tık göster/gizle yapar; seçilmeyen tık türü hiçbir şey yapmaz. Sağ tık menüsü her kipte açılır |
| `kapaliyken_tik_acar` | `evet`, `hayir` | Logseq kapalıyken simge tıkı Logseq'i başlatsın mı (menüdeki Göster ve genel kısayol her zaman başlatır) |
| `kisayol_goster_gizle` | `Ctrl+Alt+L`; boş = kapalı | Genel kısayol (`RegisterHotKey`): görünürse gizler, gizliyse gösterir, kapalıysa Logseq'i başlatır. `Ctrl`, `Alt`, `Shift`, `Win` + harf/rakam/`F1`-`F24`/`Space`/`Enter`/`Tab`/`Esc`/ok ve gezinme tuşları; büyük/küçük harf duyarsız, yalnız ASCII; en az bir `Ctrl`/`Alt`/`Win` gerekir (`Shift` tek başına yalnız F tuşuyla). Kurallı yazımla (`Ctrl+Alt+L`) saklanır. Kayıt başarısızsa (başka program kullanıyor) günlüğe yazılır, ipucu uyarır ve kayıt artan gecikmeyle (1 sn ... 30 sn) yeniden denenir. Ayar değişince değişen kısayolların hepsi önce bırakılır, sonra kaydedilir (iki kısayol yer değiştirebilir). Menüden kapatınca boşalır, açınca varsayılan yazılır |
| `oturumda_gizli_baslat` | `hayir`, `evet` | Yalnız araç başlangıç kısayolundan `--oturum` argümanıyla başlarsa: Logseq açık değilse başlatır, ana penceresi görününce (en çok 90 sn, 1 sn aralıkla yoklanır) tepsiye gizler. Elle başlatmada etkisizdir |
| `baslangicta_calis` | `evet`, `hayir` | Dosyada TUTULMAZ: başlangıç kısayolunun (`Startup\Logseq-tepsi.lnk`) varlığıdır. Değiştirmek kısayolu kurar/siler (URL şemasına dokunmaz) |
| `kisayol_not` | `Ctrl+Alt+N`; boş = kapalı | Anında not için genel kısayol (yazım kuralları `kisayol_goster_gizle` ile aynı). `kisayol_goster_gizle` ile AYNI olamaz: `POST /ayar` 400 + neden verir, menü isteği günlüğe yazılıp reddedilir; iki ayar aynı gövdede yer değiştirirse (takas) kabul edilir |
| `not_hedefi` | `gunluk`, `yeni_sayfa` | Anında not nereye yazılır; adresin `payload` değeri olarak eklentiye gider |
| `kalinan_sayfa` | `evet`, `hayir` | Eklenti, Logseq açılışında son bakılan sayfaya dönsün mü. Dosyada tutulur ve eklenti ayarıyla eşitlenir; dönüşü eklenti yapar |
| `api_otomatik_baslat` | `evet`, `hayir` | Dosyada TUTULMAZ: gerçek kaynak `%APPDATA%\Logseq\configs.edn` içindeki üst düzey `:server/autostart` değeridir (anahtar yok ya da `nil` = `hayir`) |
| `dil` | `otomatik`, `tr`, `en` | Arayüz dili. `otomatik`: Windows görüntü dili Türkçeyse Türkçe, değilse English. Büyük/küçük harf duyarsız; geçersiz değer `POST /ayar`da 400 verir |

<details>
<summary><strong>Ayar dosyası eksik, bozuk ya da kilitliyse</strong></summary>

Dosya eksikse varsayılanlarla çalışılır (günlüğe yazılır). İçerik bozuksa (TOML hatası, geçersiz değer ya da UTF-8 olmayan bayt) `ayar.toml.bozuk-<unix saniye>` adıyla kenara alınır (eski kenar dosyalarının üstüne yazılmaz; aynı saniyede sonek alır), varsayılanlarla çalışılır ve günlüğe yazılır; kenara alınamazsa dosyanın üstüne hiç yazılmaz. Dosya okunamıyorsa (kilit, izin gibi G/Ç hatası; içerik bozuk demek değildir) dosyaya dokunulmaz, varsayılanlarla çalışılır ve o oturumda üstüne yazılmaz. Tanınmayan anahtar uyarıyla korunur ve kayıtlarda aynen geri yazılır.

</details>

### API sunucusu otomatik başlatma

Logseq `:server/autostart` değerini açılışta okur (asar: `electron.server/reset-state!`; `server-indicator` bileşeni `:autostart` doğruysa 1 sn sonra `:server/do :restart` yollar). Araç bu anahtarı şöyle yönetir:

<details>
<summary><strong>Yazma kuralları, EDN düzenleyici ve yedek</strong></summary>

- **Yazma yalnız Logseq kapalıyken.** Logseq açıkken verilen istek (menü, `POST /ayar`, eklenti) `ayar.toml`a `api_bekleyen = "evet"|"hayir"` olarak yazılır (uçtan değiştirilemez); menü etiketi, `GET /ayar` (`api_otomatik_bekleyen`) ve eklenti "Logseq kapanınca uygulanacak" der. "Logseq kapandı" kuralı menüden gelen istekte de durum yoklamasındaki bekleyen yolunda da AYNIDIR: ana pencere yok **ve** `Logseq.exe` süreci yok (`CreateToolhelp32Snapshot`; yalnız bilinen Logseq yollarındaki süreç sayılır, aynı adlı başka program sayılmaz; yolu okunamayan süreç ve alınamayan süreç listesi var sayılır) **ve** pencere 2 sn aralıklı **ardışık 2 durum yoklamasında** yok (pencere kaybolduktan en erken ~2, en geç ~4 sn sonra). Biri sağlanmıyorsa istek bekletilir. İstenen zaten gerçek değerse bekleyen silinir. `POST /ayar` sonucu yanıtta söyler: yazıldı, beklemede ya da hata + neden. `configs.edn` okunamazsa ya da yapısı beklenmedikse gerçek değer bilinmez: istek `hata` + neden döner (`false` varsayılıp "yazıldı" denmez).
- **Dar metin düzenleyici** (`logseq/src/edn.rs`; tam EDN ayrıştırıcı değil): üst düzey `{ ... }` haritasının elemanlarını bulur (dizge, `;` yorum, `\x` karakter sabiti, iç içe `{ [ (`, `#{}`, `#"..."`, etiketli öğe farkında). `:server/autostart` varsa yalnız değeri (`true`/`false`) değişir (mevcut değer `true`/`false`/`nil` değilse üstüne yazılmaz); `##Inf`/`##-Inf`/`##NaN` tek simgedir; anahtar yoksa kapanış `}`'den önce dosyanın satır sonu (LF/CRLF) ve girintisiyle eklenir; öbür baytlar aynen kalır, UTF-8 BOM korunur. Çıktı yazılmadan önce yeniden ayrıştırılır (sigorta): anahtar tam bir kez ve beklenen değerde değilse yazılmaz. **Beklenmeyen yapıda yazma reddedilir** (`#_`, `^`, harita olmayan üst düzey, kapanmamış kap, artık içerik, tek sayıda eleman, çift anahtar, `true/false/nil` olmayan değer) ve günlüğe yalnız sabit neden yazılır.
- İlk yazımdan önce bir kez `configs.edn.tepsi-yedek` alınır (yedek alınamazsa yazılmaz); yedek de yazma da atomiktir (`configs.edn.tepsi-yedek-tmp` / `configs.edn.tepsi-tmp` + yeniden adlandırma). **Yedek, dosyanın tamamını, yani `:server/tokens` içindeki token'ları da içerir**: depoya, paylaşıma ya da buluta koymayın.
- Dosya içeriği, token ve değerler günlüğe, hata iletisine ya da sınama çıktısına HİÇ basılmaz; sınamalar sözcük listesinden üretilmiş sahte içerikle çalışır, gerçek `configs.edn`e dokunulmaz.
- API sunucusu yoklaması `127.0.0.1:12315`e 300 ms'lik TCP bağlantısıdır (Logseq'in varsayılanı; `:server/host`/`:server/port` değiştirilmişse yoklama yanılır).

</details>

## Yerel uç

`127.0.0.1:47123` (yalnız döngü adresi; bağlanamazsa günlüğe yazılır, araç çalışmaya devam eder). Bu sözleşme eklentiyle paylaşılır ve sabittir.

| İstek | Yanıt |
| --- | --- |
| `GET /durum` | 200 `text/plain; charset=utf-8`: `logseq-tepsi <sürüm>\ngizli=<sayı>\nlogseq=<acik\|kapali>\napi=<acik\|kapali>\n` (ilk üç satırın sözleşmesi aynen; `api` Logseq API sunucusunun TCP yoklamasıdır, 1 sn önbellekli) |
| `POST /gizle` | 204; görünür tüm Logseq ana pencerelerini tepsiye gizler |
| `POST /goster` | 204; tepsideki tüm ana pencereleri gösterir, en son gizlenen öne gelir |
| `GET /ayar` | 200 `text/plain; charset=utf-8`: `anahtar=değer` satırları (`kucultme`, `tik`, `kapaliyken_tik_acar`, `kisayol_goster_gizle`, `oturumda_gizli_baslat`, `baslangicta_calis`; sabit sıra) + `kisayol_not`, `not_hedefi`, `kalinan_sayfa`, `api_otomatik_baslat`, `api_otomatik_bekleyen` + en sona `dil` |
| `POST /ayar` | Gövde: bir ya da birkaç `anahtar=değer` satırı (`Content-Length` zorunlu, en çok 1024 bayt). Hepsi geçerliyse pencere sahibi uygulayıp kaydedene kadar (en çok 1,5 sn) beklenir: 204; gövde `api_otomatik_baslat` içeriyorsa 200 + `api_otomatik_baslat=yazildi\|beklemede\|hata` (hatada ayrıca `api_otomatik_neden=...`). Zamanında yanıt yoksa istek iptal edilir, 503. Biri geçersizse hiçbiri uygulanmaz: 400 + neden (etkin `dil`de). `Content-Length` yoksa 411, 1024'ten büyükse 413 |
| `OPTIONS` (ön uçuş) | İzinli Origin ise 204 + `Access-Control-Allow-Origin: <aynı origin>`, `Access-Control-Allow-Methods: GET, POST, OPTIONS`, `Access-Control-Allow-Headers: X-Logseq-Tepsi`, `Access-Control-Allow-Private-Network: true`; değilse 403 |

<details>
<summary><strong>Sunucu ayrıntıları</strong></summary>

Bloklayıcı `accept` (boşta CPU sıfır); her bağlantı kendi iş parçacığında işlenir (aynı anda en çok 8, fazlasına hemen 503): yavaş ya da asılı bir istemci (2 sn okuma süresi) diğerlerini bekletmez. En küçük HTTP/1.1 ayrıştırıcı: istek satırı ve başlıklar; gövde yalnız yetkili `POST /ayar` için okunur; başlık bloğu en çok 8 KB, toplam okuma 2 sn, her bağlantı kapatılır. Bilinmeyen yol 404, yanlış metot 405, bozuk istek 400, büyük istek 431, zaman aşımı 408. Pencere ve ayar işleri HTTP iş parçacığında yapılmaz: gizle/göster ileti penceresine `PostMessageW` ile, ayar değerleri bir kuyruk ve `SendMessageTimeoutW` ile (sonuç beklenir, zaman aşımında iptal) devredilir.

</details>

## Güvenlik ve gizlilik

- **Dışarıya kapalı:** uç yalnız `127.0.0.1`de dinler; araç hiçbir dış adrese bağlanmaz.
- **Başlık zorunlu:** `OPTIONS` dışındaki her istek `X-Logseq-Tepsi: 1` taşımalı, yoksa 403. Yetkisiz isteğin gövdesi okunmaz.
- **Köken izin listesi:** `Origin` varsa yalnız `lsp://logseq.io` ve `lsp://logseq.com` kabul edilir (`cekirdek/src/uc.rs` `IZINLI_ORIGINLER`). `null` ve `file://` bilerek yok: sandbox iframe'ler ve yerel HTML dosyaları da onları gönderir. Origin göndermeyen yerel süreç (curl gibi) yalnız özel başlıkla geçer.
- **DNS yeniden bağlama savunması:** `Host` varsa `127.0.0.1:47123` ya da `localhost:47123` olmalı.
- **Sırlar:** `configs.edn` içeriği ve token'lar günlüğe, hata iletisine ya da sınama çıktısına hiç yazılmaz.

## Sorun giderme

<details open>
<summary><strong>Eklenti "Tepsi aracı çalışmıyor" diyor ama tepsi simgesi duruyor</strong></summary>

Eklenti aracı **kendi ayarındaki port** üzerinden arar. Ayar `47123`ten farklıysa (ör. `47122`) araç çalışsa bile bulunamaz ve gizle düğmesi hata verir; tepsi simgesi ve genel kısayollar eklentiden geçmediği için çalışmaya devam eder.

1. Aracın dinlediği portu görün: `%LOCALAPPDATA%\logseq-tepsi\gunluk.txt` içinde `yerel uc: 127.0.0.1:47123 dinleniyor` satırı.
2. Logseq'te **Eklentiler → Tepsi → Ayarlar → Araç portu** değerini aynı sayı yapın (varsayılan `47123`) ve Logseq'i yeniden başlatın.

</details>

<details>
<summary><strong>Kısayol çalışmıyor ya da ipucu "kısayol kaydedilemedi" diyor</strong></summary>

Tuş birleşimini başka bir program tutuyor. Araç kaydı artan gecikmeyle yeniden dener; kalıcıysa Ayarlar alt menüsünden ya da eklenti ayarlarından başka bir birleşim seçin.

</details>

<details>
<summary><strong>Araç çubuğunda Tepsi düğmesi görünmüyor</strong></summary>

Logseq, bir kez sabitlenmiş eklenti düğmesi varsa araç çubuğunda yalnız sabitlenmişleri gösterir; öbürleri araç çubuğundaki eklenti menüsünde durur. Tepsi düğmesini orada bulup sabitleyin ya da Logseq kapalıyken `cd eklenti && sh kur.sh --sabitle` çalıştırın. Ayrıntı: [eklenti/README.md](eklenti/README.md).

</details>

<details>
<summary><strong>Araç öldürüldü, Logseq penceresi gizli kaldı</strong></summary>

Aracı yeniden başlatın: açılış taraması gizli pencereyi hatırlar, simgeye tıklayınca geri gelir.

</details>

## Sınama

```sh
cargo test --workspace --locked   # çekirdek, kısayol, metin, sistem, uç, logseq ve ikili sandık
cd eklenti && bun test            # eklenti: ağ, ayar eşleme, anında not, kalınan sayfa, API başlat/durdur
```

Son ölçüm (2026-12-11): **288 Rust sınaması ve 137 eklenti sınaması geçti, 0 düştü.** CI her itmede `cargo fmt --check`, `cargo clippy -D warnings`, `cargo test` ve eklentinin `bun test` + `bun run build` adımlarını koşar (`.github/workflows/ci.yml`).

<details>
<summary><strong>Canlı sınama komutları (çalışan araç ve Logseq gerekir)</strong></summary>

```sh
logseq-tepsi --sina-gizle-goster   # sol tık işlevini iki kez çağırır (gizle, göster)
logseq-tepsi --sina-kucult         # çalışan tepsi sürecini dışarıdan sınar: küçült, gizlenmeyi bekle, geri yükle
logseq-tepsi --sina-simge-tikla    # çalışan sürecin ileti penceresine tıklama yollar, simgenin kayıtlı olduğunu doğrular
logseq-tepsi --sina-tik            # tek sol tık iletisi yollar (Logseq açık olmasa da)
logseq-tepsi --sina-pencereler     # Logseq ana pencerelerini ve durumlarını yazar
```

Sınama komutları sonunda Logseq penceresini görünür ve geri yüklenmiş bırakır. Çıktı üst sürecin konsoluna yazılır.

</details>

## Doğrulama durumu ve sınırlar

<details>
<summary><strong>Logseq 2.0.2'de doğrulananlar (asar okuması)</strong></summary>

`C:\Program Files\Logseq\resources\app.asar` (kaynak haritası içindeki ClojureScript metni; `rg -a -o '.{0,300}desen.{0,500}' app.asar` ile salt okunur arandı). Hiçbiri canlı Logseq'e dokunularak sınanmadı:

- **invokeCommand adresi.** `electron.core` URL işleyicisi `(= action "/invokeCommand")` dalında `get-URL-decoded-params parsed-url ["action" "payload"]` ile (`URL.searchParams`: standart yüzde çözme) `{:action :payload}` alıp `send-to-focused-renderer "invokeCommand"` yollar. Renderer'da `(defevent! :editor/invoke-command ...)` `action`ı `.` ile böler (`[tür kimlik grup]`, eylem = sonuncu) ve `:plugin` ise `plugin-api/invoke_external_plugin_cmd`ı `id group action` ve tek öğeli vektör içinde `payload` ile çağırır; `:models` grubu `plugin-handler/call-plugin-user-model!` ile eklentinin `provideModel` işlevini **adı olduğu gibi** (büyük/küçük harf korunur) ve ilk argüman `payload` dizgesi olarak çağırır. Eklenti tarafı (`@logseq/libs` 0.3.4 `_callUserModel`) `userModel[ad]` işlevini `payload` argümanıyla çalıştırır. Bu yüzden eklenti kimliği klasör adıyla aynı (`logseq-tepsi`) olmalı ve adreste `.` kodlanmaz.
- **İkinci örnek.** `Logseq.exe <adres>` `electron.core` `second-instance` işleyicisine gider: `win/switch-to-window!` (küçültülmüşse geri yükler, `focus` çağırır) ve komut satırındaki `logseq:` ile başlayan ilk argümanı `open-url-handler` ile işler. Gizli (`SW_HIDE`) pencereyi bu işleyici kendisi göstermez (okumadan çıkarım; araç anında not için pencereyi önceden gösterir). API başlat/durdur adresinde pencere gösterilmez.
- **Eklenti yüklenmeden gelen adres kaybolur.** `call-plugin-user-model!` `(when-let [pl (get-plugin-inst pid)] ...)`; eklenti örneği yoksa sessizce `nil`. Araç bu yüzden eklentinin araca ulaşmasını (`Origin` işareti) bekler.
- **API sunucusu.** `electron.server/do-server!` `:start` (yalnız durum `nil/:closed/:error` iken), `:stop`, `:restart`; renderer'ın kendi menüsü başlat için `:restart`, durdur için `:stop` yollar (`(ipc/ipc :server/do :restart)`). Varsayılan adres `get-host` = `127.0.0.1`, `get-port` = `12315`. Otomatik başlatma: `reset-state!` `:autostart (cfgs/get-item :server/autostart)` okur; `server-indicator` bileşeni açılışta durumu yükler ve `:autostart` doğruysa 1 sn sonra `:server/do :restart` yollar.
- **doAction biçimi.** `frontend.util/ipc` argümanlarda JS nesnesi yoksa `window.apis.doAction` a transit JSON dizgesi verir; `electron.handler/decode-main-ipc-message` dizge değilse `bean->clj` yapar, `handle` çoklu yöntemi `(keyword (first args))` ile dağıtır ve son öğe `js-obj` ise sonucu `bean->js` döner. Eklenti bu yüzden `["server/do","restart","js-obj"]` dizisini verir (`handle :server/do [_win [_ action]]`).
- **Sayfa API'leri.** `logseq.api/create_page` var olan sayfayı döndürür (`<get-block name`), `create_journal_page` `YYYY-MM-DD` ya da `Date` alıp `create_page ... {:journal true :redirect false}` çağırır. Eklenti önce `:block/journal-day` sorgusuyla bugünün günlüğünü arar, yoksa `createJournalPage` çağırır.

</details>

<details>
<summary><strong>Canlı doğrulanmadı</strong></summary>

Aşağıdakiler asar okumasına ve birim sınamalara dayanır; çalışan Logseq'te denenmedi:

- `invokeCommand` adresinin gerçek `Logseq.exe` ikinci örneğiyle çalışan örneğe ulaşması ve eklentinin `anindaNot`/`apiSunucusu` modellerinin tetiklenmesi (Windows komut satırı argüman geçişi dahil).
- Anında notta `logseq.DB.datascriptQuery` ile `:block/journal-day` sorgusu, `Editor.appendBlockInPage(.., "")` ile boş blok, `App.pushState('page', {name: <uuid>})` ve `Editor.editBlock` zinciri; günlük sayfa adı DB ve dosya grafiklerinde farklı olabilir. Sayfa yönlendirmesi için uuid kullanılır.
- `window.top.apis.doAction` erişimi: eklenti iframe'i ana pencereden yalıtılmışsa `window.top.apis` `SecurityError` verir; bu durumda eklenti "Logseq bu sürümde izin vermiyor" der. Çalışıp çalışmadığı bilinmiyor.
- Gizli pencereye `second-instance` `focus` çağrısının pencereyi gösterip göstermediği (anında notta pencere zaten önceden gösterilir; API başlat/durdur adresinde gizli pencere belirebilir).
- Logseq yeniden açıldığında eklentinin araca kendini göstermesinin (hazır işareti) tam zamanlaması; süre dolunca (60 sn) pencere görünüyorsa bir kez denenir.
- `POST /ayar` eşzamanlı devri (`SendMessageTimeoutW`) yalnız sahte ileti penceresiyle sınandı; gerçek tepsi penceresinde, açık menü ya da başka modal döngü sürerken denenmedi.
- Menü etiketindeki API durumu arka plan yoklayıcısının son (en çok 2 sn eski) sonucudur.
- `configs.edn` yazımı yalnız sahte içerikle sınandı; Logseq'in dosyayı kapanırken yeniden yazması, ~4 sn bekleme dışında ölçülmedi.

</details>

<details>
<summary><strong>Sınırlar</strong></summary>

- Yalnız Windows.
- Araç görev bitirilerek öldürülürse gizli pencere gizli kalabilir; yeniden başlatınca açılış taraması gizli pencereyi hatırlar, simgeye tıklayınca geri gelir.
- Birden çok Logseq ana penceresi birim sınamalıdır (karar tabloları); canlıda yalnız tek pencereyle ölçüldü.
- Tepsi simgesi sürüm 0 geri çağrısı kullanır (`NIM_SETVERSION` yok): klavye ile (Enter) seçme çalışmaz. Sürüm 4'e geçilirse `mantik::tepsi_olayi` birlikte değişmeli.
- Kayıt defterinde birden çok Logseq kurulumu varsa, çalışan pencere ve ayar dosyası yoksa ilk bulunan (HKCU, sonra HKLM) denenir.

</details>

## Bağımlılıklar

<!-- kapi-belge:bagimliliklar:start -->
| Bağımlılık | Bildirilen sürüm |
|---|---|
| `logseq-tepsi-cekirdek` | `{ path = "cekirdek" }` |
| `logseq-tepsi-uc` | `{ path = "uc" }` |
| `logseq-tepsi-sistem` | `{ path = "sistem" }` |
| `logseq-tepsi-logseq` | `{ path = "logseq" }` |
| `windows-sys` | `{ version = "0.59", features = ["Win32_Foundation", "Win32_Security", "Win32_Graphics_Gdi", "Win32_Storage_FileSystem", "Win32_System_Console", "Win32_System_LibraryLoader", "Win32_System_SystemInformation", "Win32_System_Threading", "Win32_UI_Accessibility", "Win32_UI_HiDpi", "Win32_UI_Input_KeyboardAndMouse", "Win32_UI_Shell", "Win32_UI_WindowsAndMessaging"] }` |
<!-- kapi-belge:bagimliliklar:end -->

Eklenti (`eklenti/package.json`): `@logseq/libs` `0.3.4`; derleme ve sınama Bun ile.

## Yenilikler

- **Belgeler — README yenilendi:** CHM düzeni, Archify-Graft mimari diyagramı, hızlı başlangıç, sorun giderme ve tam İngilizce ayna ([README.en.md](README.en.md)).
- **0.2.1 — yayın onarımı:** `v0.2.0` etiketi CRLF sınaması kırık commit'te kaldığı için yayın oluşmamıştı; metin sınaması CRLF checkout'ta da doğru sayıyor.
- **0.2.0 — iki dilli arayüz:** tepsi menüsü, ipucu, `kur`/`kaldir` çıktısı ve uç nedenleri Türkçe ve English; `dil` ayarı (`otomatik`/`tr`/`en`); eklenti Logseq'in dilini izler.
- **0.2.0 — hakem düzeltmeleri ve ekran görüntüleri:** README'ye tepsi menüsü, soluk simge ve araç çubuğu görselleri.
- **0.1.0 — ilk yayın:** Logseq'i küçültünce tepsiye gizleme, soluk simge, genel kısayollar, tepsi menüsü ve Ayarlar alt menüsü, yerel uç (`/durum`, `/gizle`, `/goster`, `/ayar`), anında not, kalınan sayfa, API sunucusu başlat/durdur (deneysel) ve `:server/autostart` yönetimi, Logseq eklentisi, CI ve yayın akışları.
- **0.1.0 — kilitlenme düzeltmesi:** kısayol/tık ile gizle-göster ileti döngüsünü kilitliyordu (küme kilidi `if let` koşulunda tutuluyordu).
- Tüm sürümler: [Releases](https://github.com/Ercaner1988/logseq-tepsi/releases).

<!-- kapi-belge:kaynak=1bb9fe7266f7988a -->
