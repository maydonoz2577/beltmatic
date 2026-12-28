# SayıHattı — Geliştirme İlerleme Günlüğü

> Hedef: Tek `index.html`, Canvas 2D, harici kütüphane/görsel yok, tamamen Türkçe koyu tema arayüz, `390×844` mobil dokunmatik uyumlu özgün sayı fabrikası oyunu.

## Başlangıç Depo Kontrolü
- **Tarih**: 28 Aralık 2026
- **Açık PR kontrolü**: Açık PR yok (`#1`, `#2`, `#3` daha önce `main` dalına birleştirilmiş, `main` HEAD: `29af596`).
- **GitHub Pages**: `https://maydonoz2577.github.io/beltmatic/` aktif (`status: built`, kaynak: `main /`).
- **Çalışma dalı**: `sayihatti-asama-1` (güncel `main` üzerinden açıldı).

## Alınan Temel Tasarım Kararları
- **Görsel kimlik**: Koyu endüstriyel tema (mor/menekşe vurgu yok). Zemin `#0b1017`, grid `#151f2d` / `#1f2e42`, bant `#14b8a6`, çıkarıcı `#f97316`, `+` `#38bdf8`, `×` `#10b981`, `−` `#f59e0b`, `÷` `#06b6d4`, silici/uyarı `#f43f5e`, Hub `#eab308`. Sayı çipleri yüksek kontrastlı fildişi (`#f8fafc`) üzerine koyu rakam ve renkli kenarlık.
- **Performans temeli**: `beltCells` ve diğer harita yapılarında string yerine tamsayı anahtar (`(gx + 100000) * 200001 + (gy + 100000)`), yeniden kullanılan `Set` nesneleri, sıkı görünür alan kırpma (culling) ve uzaklaştıkça LOD.
- **Bant modeli**: Çift katmanlı `BeltCell` (`tracks: [track0]` veya köprüde `[track0, track1]`). İki düz bant dik kesişince otomatik **Köprü** oluşur; yatay ve dikey hatların sayıları birbirine karışmaz.
- **Birleştirme ve dağıtım**: Yandan bağlanınca `mergeCursor` + `reservedFrom` ile sıralı (round-robin) birleştirme; bir çıkıştan birden çok banda bağlanınca `splitCursor` ile eşit dağıtım (2 yolda %50/%50, 3 yolda %33/%33/%33).
- **Kısmi silme**: Köprüde sürükleme ekseni belli ise yalnızca o eksendeki hat silinir; tek dokunuşta üstteki hat kaldırılır, alttaki hat kalır.
- **Otomatik test API**: `window.__sayihatti` (kamera, simülasyon adımı, sayım ve durum okuyucuları).

## Aşama Durumu
- [x] **Aşama 1 — Bantlar**: Koyu tema (`#0b1017`), SayıHattı markası, tamsayı hücre anahtarları, çift katmanlı otomatik köprü (dik kesişimde sayılar karışmadan geçer), sıralı birleştirme (round-robin), eşit dağıtım (2 yolda %50/%50, 3 yolda %33/%33/%33) ve tek hat/kısmi köprü silme tamamlandı (`PR #4` -> `main`, Pages `2384731` doğrulandı).
  - Simülasyon testi (`test_stage1.js`): Köprü (13×`1` yatay, 11×`3` dikey sıfır karışma), kısmi silme (yatay sürükle-sil ve tek dokunuş), sıralı birleştirme (`2,1,2,1,2,1,2,1`), 2-yollu (`10/10`) ve 3-yollu (`6/6/6`) eşit dağıtım, yan dal sürükleme, işlemci ve pinch-to-zoom regresyonu GEÇTİ.
  - Tarayıcı `390×844` testi: Sıfır konsol hatası; koyu tema, turkuaz korkuluklu köprü, dağıtıcı rozeti ve fildişi sayı çipleri görsel olarak doğrulandı.
- [x] **Aşama 2 — Makineler**: Sayı yatakları üzerine kurulan 1×1 **Çıkarıcı** (bant sürüklerken otomatik çıkış yönü, doğrudan yataktan üretim kapatıldı), `+ − × ÷` 2×1 makinelerde 4 yönlü döndürme (`R`) ve `A⇄B` giriş değiştirme (`F` + canlı denetçi), sonuç `< 1` (0/negatif) veya tam bölünmeyen bölmede makinenin girişleri silmeden **durup Türkçe nedenini** göstermesi tamamlandı (`PR #5` -> `main`, `f230611`).
  - Simülasyon testi (`test_stage2.js`): Çıkarıcı kurulum/yön/silme, `1−4` durma -> `A⇄B` takasla `4−1=3` toparlanma, `3÷2` tam bölünmeyen bölme durması ve tampon temizleme, Çıkarıcı + Köprü sıfır karışma regresyonu GEÇTİ.
  - Tarayıcı `390×844` testi: İlk kontrolde yakalanan alt menü sağ kenar taşması ve `A | B` satır kayması kompakt dikey ikon+etiket düzeni ve `white-space: nowrap` ile düzeltildi; yeniden kontrolde 7 düğmenin tamamı `x=35..355` aralığında kırpılmadan doğrulandı, `Döndür ↑` ve `Giriş A | B` tek satırda, `⚠ Sonuç < 1 (3−4)` durma etiketi ve `A⇄B` ile `1` üretimi 0 konsol hatasıyla doğrulandı.
- [x] **Aşama 3 — İlerleme**: Merkez 4×4 **Hub** (`x ∈ [-2,1], y ∈ [-2,1]`, 16 çevre giriş yuvası, ilerleme halkası, teslim parlaması), **24 özgün seviye + Sonsuz mod (`Sonsuz #1..`)**, **1–9 sayı yatakları** (Hub çevresi `1–4` çiftleri + yakın `5–9` kümeleri + uzaklaştıkça açılan prosedürel 8×8 yataklar), sıralı açılım (`Sv.2: +`, `Sv.6: ×`, `Sv.11: −`, `Sv.16: ÷`) ve üst-sol Kompakt Hedef HUD tamamlandı (`PR #6` -> `main`, Pages `e1ad2f5` doğrulandı).
  - Çözülebilirlik kanıtı (`test_stage3_solvability.js`): **24/24 seviye + Sonsuz #1–#10** otomatik BFS çözücüyle yalnızca o seviyede açık araçlar ve erişilebilir yataklar kullanılarak (`>= 1` ve tam bölme kurallarıyla) **%100 kanıtlandı**. Örnek: `Sv.1: 2`, `Sv.2: (1+4)=5`, `Sv.6: (2×6)=12`, `Sv.11: (2+9)=11`, `Sv.16: (2×9)=18`, `Sv.20: 5×(5×5)=125`, `Sv.24: 5×(8×9)=360`, `Sonsuz #1: (6×7)×(1+9)=420`.
  - Tarayıcı `390×844` testi: Sıfır konsol hatası; altın halkalı 4×4 Hub, `1–4` (ve `7–8`) yataklar, kilitli `+ × − ÷` simgeleri ve uyarı tostu, 2'li çıkarıcı hattıyla Hub'a `10/10` teslim edip `Sv. 2` (`5`, `0/15`) geçişi ve `+` kilidinin açılması görsel olarak doğrulandı.
- [x] **Aşama 4 — Geliştirmeler ve Kayıt**: Hub stok bankası (`hubBank`), 3 yükseltme hattı (**Bant Hızı**, **Çıkarıcı Hızı**, **Makine Hızı**, Sv. 1–8), alınabilirlik noktası (`#upgrade-dot`), mobil alt çekmece (**Geliştirmeler** + **Ayarlar**), `localStorage` otomatik kayıt (`sayihatti_save_v1`, köprülerin iki katmanı + çipler + durmuş/ters makineler dâhil) ve 2 adımlı uygulama içi **Fabrikayı Sıfırla** onayı tamamlandı (`PR #7` -> `main`, `24743b5`).
  - Simülasyon testi (`test_stage4.js`): Yükseltmelerin gerçek hızları (`1.6→2.0`, `0.9→1.2`, `0.40→0.32`) artırdığı, maliyet düşüşü, sıfırdan yüklemede köprü/çıkarıcı/durmuş makine geri yükleme ve 2 adımlı sıfırlamanın `localStorage` temizliği GEÇTİ.
  - Tarayıcı `390×844` testi: 9/9 kontrol GEÇTİ, 0 konsol hatası; üst çubuk çakışmasız, `Bant Hızı Sv. 2/8` yükseltme, yenileme sonrası kalıcılık ve 2 adımlı sıfırlama görsel olarak doğrulandı.
- [x] **Aşama 5 — Kullanım**: **Geri Al** (`↶` / `Ctrl+Z`, 40 adımlı yığın), **Alan Seçimi (`Seç`)** ile dikdörtgen seçip **Kopyala** (hayalet önizleme + `Yapıştır ✓`), **Taşı** (`Bırak ✓` / `İptal`), **Sil** (Hub/yataklar korunur), **Duraklat** (`⏸`/`▶` / `Space`), **Hub'a Dön** (`⌂`), canlı **Teslim Hızı** paneli (30 sn kayan pencere `/dk` + `/sn` + tahmini süre + FPS / ms sayaçları) ve 3 adımlı atlanabilir Türkçe **Öğretici** tamamlandı (`PR #8` -> `main`, `dfc7086`).
  - Simülasyon testi (`test_stage5.js`): Öğretici kalıcılığı, Geri Al (bant+köprü+makine), Alan Kopyala/Yapıştır (köprü ve ters `A⇄B` makine korunur), Taşı/İptal, Alan Sil + Geri Al, Duraklat/Devam ve 30 sn teslim hızı (`96/dk`, `1.60/sn`) GEÇTİ.
  - Tarayıcı `390×844` testi: 0 konsol hatası; üst çubuk (`x=10..380`, çakışma yok), **8/8 alt menü düğmesi** (`x=29..361`, kırpılma yok), öğretici 1/3→2/3→3/3→Başla, duraklatma rozeti, `Seç → Kopyala → Yapıştır ✓` önizlemesi, Geri Al ve **Teslim Hızı** sekmesi (`60 fps`, `40/dk`) doğrulandı.
- [x] **Aşama 6 — Son Kontrol ve Akıcılık Ölçümü**:
  - **500+ Bant Stres Testi (`?bench=1`)**: **701 aktif bant, 747 hat, 46 köprü, 24 çıkarıcı, 20 makine** kurularak ölçüldü.
    - **Node (600 tick)**: `avg = 0.332 ms`, `p95 = 0.558 ms`, `max = 2.641 ms`.
    - **Tarayıcı `390×844`**: `BENCH 701 bant • 46 köprü • 60 fps • sim 0.5ms • çiz 1.7ms` (0 konsol hatası).
  - **Hata düzeltmesi**: Tarayıcı testi sırasında `?bench=1` sayfasının `pagehide` / 10 sn aralıkla `localStorage`'a yazabildiği tespit edildi; `saveGame`, `scheduleSave` ve `loadGame` içine `if (IS_BENCH_MODE) return false;` koruması eklendi ve testle doğrulandı.
  - **Baştan sona oyun & içerik denetimi (`test_stage6_e2e_bench.js`)**: Temiz başlangıç → Öğretici → `Sv. 1` → `Sv. 2` (`+`) → Bant Hızı yükseltme → `1+4=5` Hub teslimi → Kayıt/Yükleme → Sıfırlama GEÇTİ. Harici URL: **0**, `Beltmatic`/`BeltFactory` kalıntısı: **0**.

## Görsel Yenileme 2.0
- [x] **Görsel Yenileme 2.0 (`sayihatti-gorsel-2`)**: Mevcut koyu endüstriyel renk kimliği (`#0b1017`, `#14b8a6`, `#f97316`, `#38bdf8`, `#10b981`, `#f59e0b`, `#06b6d4`, `#eab308`) korunarak arayüz, Canvas 2D çizim sistemi, gerçek zamanlı makine durumları, birleşik mobil detay paneli ve Az Hareket Modu geliştirildi (`README.md` değiştirilmedi).
  - **Eklenen özellikler**:
    - 8 gerçek makine çalışma durumu (`Boşta`, `Girdi bekliyor`, `Girdi alıyor`, `İşlem gerçekleştiriyor`, `Çıkış üretildi`, `Çıkış bandı dolu`, `Tıkanmış`, `Hata durumu`) ve Çıkarıcı durum/telemetri takibi.
    - Birleşik mobil detay paneli (`#inspector-bar`): **Matematik makineleri**, **Çıkarıcı** ve **Bant / Köprü** için gerçek üretim hızı, verimlilik, kapasite, bağlantı, son işlem (`6 + 2 = 8`), ilerleme çubuğu ve yerinde eylemler (`A⇄B`, `Döndür`, `Temizle`, `Sil`). Eski `inspector-*` ID'leri korundu.
    - Gerçek bant hızına kilitli ok animasyonu (`beltAnimPhase`) ve dolu/duraklamış bantlarda donma (`blocked` / `frozenPhase`, amber oklar).
    - Hub çevresel teslim halkaları (`hubAnyFlash`, `hubDeliveryPulses`, en fazla 12 aktif halka).
    - **Ayarlar → Az Hareket Modu** anahtarı (`reducedMotion`, OS `prefers-reduced-motion` algılama, `localStorage` `rm` alanı; eski `v: 1` kayıtlarla tam uyumlu).
    - `window.__sayihatti` için yeni test kancaları (`getProcessorState`, `getProcessorStats`, `getExtractorState`, `getExtractorStats`, `inspectAt`, `clearInspection`, `isReducedMotion`, `setReducedMotion`, `getBeltAnimPhase`, `getHubDeliveryPulseCount`, `render`).
  - **Değiştirilen ana fonksiyonlar (`index.html`)**: `drawBeltSegment`, `renderBeltCellBase`, `renderBridgeUpperTrack`, `renderBeltItem`, `renderSourceTile`, `drawCornerBolts` (yeni), `renderExtractor`, `renderProcessor`, `renderStallBanner`, `renderHub`, `renderHubDeliveryEffects` (yeni), `renderInspectedHighlight` (yeni), `render`, `updateInspectorUI`, `inspectAt` (yeni), `clearInspection` (yeni), `rotateInspectedTarget` (yeni), `deleteInspectedTarget` (yeni), `deliverToHub`, `pushValueToTarget`, `stepSimulation`, `placeExtractor`, `removeExtractor`, `placeProcessor`, `removeProcessor`, `clearProcessorBuffers`, `eraseAt`, `handlePointerEnd`, `serializeState`, `applySerializedState`, `resetGame`, `restoreStructureSnapshot`, `frame`.
  - **Geliştirilen görsel sistemler**: Metalik bant rayları, ince pah vurguları, merkez sürtünme kanalı, birleşim bileziği ve dağıtıcı gövdesi; köprü alt tünel gölgesi, çelik ayak başlıkları ve perçinli çift turkuaz korkuluk; fildişi sayı çiplerinde alt ton, makineden çıkarken belirme ve makineye girerken hafif küçülme, basamağa göre taşmayan tipografi (`maxWidth`); her operatöre özgü makine iç detayı (`+` kanal barları, `×` sadece işlem anında dönen 6 dişli çark, `−` ve `÷` kaliperler), köşe cıvataları ve 8-durum LED'i; 4×4 Hub zırh plakası, 24 bölmeli kadran ve teslim halkaları. `shadowBlur` sayısı: **0**, gradient üretimi: **0**.
  - **Düzeltilen hatalar**:
    - `renderBeltItem` içinde geniş sayı çip ölçek hesabı (`rawW * animScale`) sadeleştirilerek düzeltildi.
    - Tarayıcı `360×740` kontrolünde tespit edilen `#bench-pill` sağ/sol taşması `max-width: calc(100vw - 16px)` ve kısa metin formatıyla (`701 bant • 46 köprü • 60 fps • 0.4/1.6ms`) giderildi (`left=46.59, right=313.41 <= 360`).
    - `390×844` ekran görüntüsünde tespit edilen `#inspector-type` üç nokta kesilmesi (`İşlem • Sv. 3/8 • A | B`), `Tıkanmış` durumunda mavi kalan ilerleme çubuğu (`#f43f5e` kırmızıya çevrildi) ve pasif `#undo-btn` düğmesinin arkadaki taşları göstermesi (`opacity: 1` opak koyu zemin) düzeltildi.
  - **Test sonuçları**:
    - `test_stage3_solvability.js`: GEÇTİ (24/24 seviye + Sonsuz #1–#10).
    - `test_stage4.js`: GEÇTİ (geliştirmeler, tam kayıt/yükleme, 2 adımlı sıfırlama).
    - `test_stage5.js`: GEÇTİ (öğretici, geri al, kopyala/taşı/sil, duraklat, teslim hızı).
    - `test_stage6_e2e_bench.js`: GEÇTİ (0 harici URL, 0 `Beltmatic`/`BeltFactory`; 701 bant 600 tick `avg=0.407ms`, `p95=0.718ms`, `max=3.081ms`).
    - `test_visual_overhaul_2.js`: GEÇTİ (1–17 tüm ölçütler, 8 gerçek durum, `workPhase` kilidi, bant hızı/donma, köprü/birleştirme/dağıtım, eski `v1` kayıt, Az Hareket Modu, detay paneli eylemleri, dokunmatik kaydırma/pinch-to-zoom, 3 zoom seviyesi render testi: `0 shadowBlur`, `0 gradient`, `30686` çizim çağrısı, 600 tick `avg=0.386ms`).
    - Tarayıcı doğrulaması: `390×844` (sıfır konsol hatası, `ÇIKARICI MK-I` / `KONVEYÖR BANT` / `TOPLAMA MK-III` panelleri, Az Hareket Modu anahtarı, `?bench=1` `60 fps • 0.4/1.8ms`), `360×740` ve `430×932` (tüm paneller, üst bar, `#bench-pill` ve 8 düğmeli alt menü taşmasız/çakışmasız).

## 2.5D Revolution (İzometrik Fabrika Dünyası)
- [x] **2.5D Revolution (`main` üzerinde `1fa5b27` checkpoint üstüne yerel commit)**: Mevcut tüm oyun mekaniği, kayıt biçimi (`sayihatti_save_v1`, `v: 1`), yükseltmeler, seviyeler, Sonsuz mod, geri al, kopyala/taşı/sil, öğretici ve mobil paneller korunarak düz 2D görünüm hacimli 2.5D izometrik fabrika dünyasına geçirildi (`README.md` değiştirilmedi).
  - **Prototip alanı (`?proto=1`) doğrulaması ve tam geçiş**:
    - `IS_PROTO_MODE` ve `IS_SANDBOX_MODE = IS_BENCH_MODE || IS_PROTO_MODE` eklendi (`localStorage` sızıntısı sıfır). `spawnPrototypeArea()` içinde Çıkarıcı, `+`, `×`, düz/köşe bantlar, birleştirme, 2-yollu dağıtıcı, iki katlı köprü ve canlı `36` teslimatı doğrulandı.
    - `390×844` tarayıcı prototip testi: `2.5D PROTOTİP • 60 fps • 0.1/1.6ms`, canlı teslimat (`5/45`, `60/dk`), `0` konsol hatası. Doğrulamanın ardından aynı 2.5D tasarım dili tüm oyuna uygulandı.
  - **Ayrık 2.5D izometrik projeksiyon ve derinlik sıralaması**:
    - `CONFIG.ISO_HALF_W = 0.62`, `ISO_HALF_H = 0.36`, `ISO_ELEV = 0.56`, `BELT_Z = 0.16`, `BRIDGE_Z = 0.54` (1.72:1 oran; 4×4 Hub ve başlangıç `1–4` çiftleri `390×844` varsayılan `zoom = 1.0` kadrajına sığar).
    - `isoX`, `isoY`, `tileToScreen(wx, wy, wz)`, `screenToTile(sx, sy)`, `getVisibleWorldBounds`, `inspectAtScreen(sx, sy)` (yükseltilmiş çatı -> köprü -> bant -> zemin dokunma önceliği) ve yön rozetleri/okları (`↗ ↘ ↙ ↖`) güncellendi. Kaydırma, tekerlek zoom ve iki parmakla yakınlaştırma analitik ters dönüşümle çapalanıyor.
    - Havuzlu arkadan-öne Painter derinlik sıralaması (`drawQueue`): `4×4 Hub = -1.0`, `2×1 işlemciler = (minX+minY+maxX+maxY)*0.5`, çıkarıcı ve bantlar `x+y`.
    - `render()` içinde ekran sınırı ayıklaması (screen-bounds culling, `pad = scale * 1.6`): döndürülmüş izometrik AABB'nin ekran dışı köşeleri doğrudan atlanır.
  - **Ortak ışıklandırma, önbellek ve katmanlı zemin**:
    - Sabit sol-üst ışık yönü (`Üst 1.0x`, `Sol-ön 0.72x`, `Sağ-ön 0.48x`), `getShaded` renk önbelleği, `drawIsoQuad`, `drawIsoBox`, `drawIsoCylinder`, `drawIsoGroundShadow`, `drawIsoArrow`, `drawIsoCornerRivet`, `drawIsoStallOutline`.
    - `depositSpriteCache`: `1–9` maden yatakları için zoom kovasına göre offscreen sprite önbelleği (gömülü 3D yuva + 3 yüzeyli kristal + rakam; headless Node için güvenli geri dönüş).
    - `renderIsoFloor`: alternatif 8×8 çelik fabrika plakaları, kiriş dikişleri, izometrik ızgara, eksenler ve köşe ankraj işaretleri. `shadowBlur`: **0**, kare başı gradient: **0**.
  - **Hacimli 3D makineler, yükseltilmiş bantlar/köprüler ve 3D sayı çipleri**:
    - **Çıkarıcı (`renderExtractor`)**: Çelik kaide, bakır portal, yalnızca üretim anında hareket eden silindir matkap (`!reducedMotion`), eliptik ilerleme yayı, çıkıntılı tahliye oluğu ve durum LED'i.
    - **Matematik makineleri (`renderProcessor`)**: Her işlem için ayrı 3D mimari siluet (`+` mavi ikiz hunili füzyon kulesi, `×` yeşil silindirik türbin + `workPhase` ile dönen 6 dişli çark, `−` amber hidrolik makas kemeri, `÷` camgöbeği çift tamburlu santrifüj), girintili giriş hunileri, aktif emissive şerit, çatı üstü LED direği ve `z = 0.92` konumunda yüzen `renderStallBanner`.
    - **4×4 Altın Hub (`renderHub`)**: 3 katmanlı kale gövdesi (`z = 0..0.70`), `BELT_Z` hizasında 16 çevre giriş yuvası, 4 köşe pilonu, 24 bölmeli kadran, eliptik ilerleme halkası ve çakışmasız `SV. X` / `X/Y` rozetleri.
    - **Konveyör bantlar ve köprüler (`renderBeltCellBase`, `renderBridgeUpperTrack`)**: `BELT_Z = 0.16` yüksekliğinde taşıyıcı ayaklı bantlar, hareketli 3 palet çıtası ve 2 yön oku (durduğunda donar), özel 3D birleştirme bileziği ve dağıtıcı kulesi, iki katlı köprülerde (`BRIDGE_Z = 0.54`) alt bant üstüne düşen gölge ve perçinli çift korkuluk.
    - **3D sayı çipleri (`renderBeltItem`)**: Renkli ekstrüde yan duvarlar, fildişi üst yüzey, hedef değerde altın çerçeve, çıkma/girme mikro ölçekleme (`!reducedMotion`) ve `maxWidth` taşma koruması.
  - **Düzeltilen hatalar ve iyileştirmeler**:
    - Hub merkezindeki `SEVİYE`, hedef rakam ve `X/Y` metinlerinin izometrik elipste çakışması, üst/alt koyu rozetlere alınarak giderildi.
    - İzometrik 90° bant köşelerindeki üçgen boşluklar `drawIsoBeltSegment` içinde `lineCap = "round"` yapılarak kapatıldı.
    - Headless Node test ortamındaki `ctx.measureText` uyumsuzluğu, `renderHub` içinde hızlı analitik genişlik hesabına geçilerek çözüldü.
    - `?bench=1` ekran sınırı ayıklaması eklenerek çizim süresi `9.5–17.0 ms` aralığından `5.2–5.6 ms` seviyesine indirildi.
  - **Test sonuçları (son kodla doğrulandı)**:
    - `test_stage3_solvability.js`: GEÇTİ (`24/24` seviye + `Sonsuz #1–#10`).
    - `test_stage4.js`: GEÇTİ.
    - `test_stage5.js`: GEÇTİ.
    - `test_stage6_e2e_bench.js`: GEÇTİ (`0` harici URL, `0` `Beltmatic` metni; 701 bant 600 tick `avg=0.487ms`, `p95=0.783ms`, `max=8.246ms`, `delivered=8`).
    - `test_visual_overhaul_2.js`: GEÇTİ (`0 shadowBlur`, `0 gradient`, `88638` çağrı, 600 tick `avg=0.462ms`).
    - `test_25d_revolution.js`: GEÇTİ (exact `tileToScreen ↔ screenToTile`, wheel/pan/pinch analitik kilit, Hub & 2×1 derinlik sıralaması, `?proto=1` `delivered=6` / `entities=32` / `0` depolama sızıntısı, çatı & zemin dokunma testi, 701 bant `0 shadowBlur` / `0 gradient` / `93972` çağrı / 600 tick `avg=0.401ms`).
    - Tarayıcı `390×844` normal oyun: HTTP `200`, `0` konsol hatası, öğretici atlama, `2` yatağına Çıkarıcı + izometrik bant → Hub teslimatı (`Sv. 1` → `Sv. 2`), `ÇIKARICI MK-I` ve `KONVEYÖR BANT` panelleri, **Ayarlar → Az Hareket Modu** geçişi ve yenileme sonrası otomatik kayıt koruması doğrulandı.
    - Tarayıcı `390×844` stres testi (`?bench=1`, `701 bant • 46 köprü`): `0` konsol hatası; ayıklama öncesi `33–37 fps` (`0.4–0.5 / 9.5–17.0ms`), ayıklama sonrası **`39–44 fps`** (anlık tepe `50 fps`, yazılımsal rasterizasyon altında), **`0.4 / 5.2–5.6ms`** JS süresi (~`5.8ms` toplam çerçeve bütçesi). `ÇIKARMA MK-III` detay paneli taşmasız doğrulandı; yakınlaştırılmış ve uzaklaştırılmış kenarlarda kırpılma yok.
    - Tarayıcı duyarlı yerleşim (`360×740`, `430×932`, `390×844`, `#inspector-bar` açık): `#hud-goal`, `.top-actions`, `#bench-pill`, `#inspector-bar` ve 8 düğmeli `#tool-menu` tüm boyutlarda ekran içinde, taşmasız ve çakışmasız.
  - **Düşük zoom görsel tutarlılık ve sıfır-tahsisli çizim optimizasyonu (`index.html`, ayrı commit)**:
    - **Düşük zoom iyileştirmeleri**: `renderProcessor` merkez rozeti `Math.max(2.2, scale * 0.24)` ile küçültüldü (uzaklaştırmada taşan boş kırmızı diskler giderildi, operatör sembolü `scale >= 11` eşiğine çekildi); çıkarıcı ve işlemci mikro giriş/çıkış okları `scale >= 14` ile sınırlandı; `renderHub` hedef sayısı `scale >= 7` eşiğine kadar okunaklı tutuldu (üst/alt koyu rozetler `scale >= 14`).
    - **Toplu stroke ve sıfır tahsis**: `drawIsoBeltSegment` düz bantlarda `lineTo` hızlı yolunu kullanıp 3 palet çıtasını ve 2 yön okunu tek `beginPath()/stroke()` çağrısında birleştirdi (`evalIsoBeltPt` / `Math.atan2` / nesne tahsisi düz bantlarda tamamen kaldırıldı). `drawBeltSupportLegs` içindeki geçici dizi tahsisi kaldırıldı; `renderBeltItem` içinde opak çiplerde gereksiz `ctx.save()/restore()` ve `scale < 18` altında temas gölgesi atlandı.
    - **Güncel doğrulama sonuçları**:
      - 6 Node paketi GEÇTİ (`test_stage3_solvability.js`, `test_stage4.js`, `test_stage5.js`, `test_stage6_e2e_bench.js` `avg=0.431ms` / `0` harici URL / `0` `Beltmatic`, `test_visual_overhaul_2.js` `88638 → 81066` çağrı / `avg=0.424ms`, `test_25d_revolution.js` `93972 → 85346` çağrı / `avg=0.423ms` / `0 shadowBlur` / `0 gradient`).
      - Tarayıcı `390×844` (`0` konsol hatası): `?proto=1` **`60 fps • 0.1/1.3ms`** (`4/45`–`5/45`, `48/dk`); `?bench=1` (`701 bant • 46 köprü`) varsayılan görünümde **`45–46 fps • 0.3–0.4/4.3–4.4ms`**, uzaklaştırılmış tüm fabrika görünümünde **`54 fps • 0.3/4.4ms`**. Hub `18` hedefi uzak zoomda net, dış işlemcilerde taşan disk yok.
  - **Bilinen sınırlar**: Fiziksel çoklu dokunma (iki parmakla yakınlaştırma) gerçek mobil cihazda kullanıcı tarafından son kontrolde doğrulanmalıdır.



