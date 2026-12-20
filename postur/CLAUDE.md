# Postür ve hareket analizi (`/postur`)

Kamerayla postür ve egzersiz açısı ölçen tek sayfalık web uygulaması.
Canlı adres: https://luckydown.github.io/postur/ (GitHub Pages, `main` dalı, derleme adımı yok).
Kullanıcıyla Türkçe konuş; arayüz metinleri Türkçe.

## Dosyalar
- `index.html` — tüm uygulama: HTML, CSS ve JS tek dosyada. Build, paket yöneticisi ya da framework yok.
- `mp/` — MediaPipe Pose (legacy solution, npm `@mediapipe/pose@0.5.1675469404`) dosyaları, depoda yerel olarak duruyor.
  `pose.setOptions({modelComplexity:1})` → `pose_landmark_full.tflite` kullanılıyor. Bu dosyaları silme ya da CDN'e taşıma; sayfa dış siteye bağımlı olmasın diye yerelde.
- `fonts/` — Plus Jakarta Sans (OFL) değişken font, yalnızca `latin` ve `latin-ext` alt kümeleri (Türkçe karakterler bunlarda). `index.html` başındaki `@font-face` ile yükleniyor; Google Fonts'a bağlantı yok.

## Mimari (index.html içindeki script)
- `initPose()` modeli yükler; `startCam()` kamerayı açar (`getUserMedia`), `widen()` en düşük zoom'u uygular ve arka kamerada ultra geniş lensi (`WIDE` regex) otomatik seçer. `loop()` her karede `pose.send` çağırır, sonuç `onRes()`'e gelir.
- İki mod: `appMode = 'posture' | 'fit'` (üstteki Postür/Fitness sekmeleri, `setApp()`). Sekmeler ARIA tab deseninde (`role="tab"`, `aria-selected`, ok tuşlarıyla geçiş); `setApp()` bu öznitelikleri günceller.
- **Postür modu**
  - `analyze()` görünümü (yan/ön) histerezisle seçer (`viewSide`, omuz genişliği / gövde boyu oranı) ve metrikleri hesaplar.
  - Eşikler `DEF` nesnesinde: `t:[normal, hafif, orta]`, üstü "belirgin"; `grade()` puanı ve seviyeyi verir. Değerler araştırmaya dayalı (FNTA seviyeleri, RULA, Raine & Twomey 1997); kaynaklar sayfadaki "Referans değerler" kartında. Eşik değiştirirsen o tabloyu da güncelle.
  - Metrikler EMA ile yumuşatılıyor (`EM`, `sScore`).
  - `autoShot()` 5 sn hareketsizlikte (`HOLD`, `STILL_V`, `MOVE_V`) otomatik poz çeker; `capture()` / `renderShots()`.
  - Kalıcı kayıt, yalnızca cihazda: pozlar IndexedDB'de (`store`: veritabanı `postur`, tablo `shots`, anahtar `id` = çekim zamanı ms, en fazla 12), kalibrasyon `localStorage['postur.calib']` içinde. Sayfa açılınca yüklenir. Footer'daki "yalnızca bu tarayıcıda saklanır" ifadesini koru.
  - Oturum grafiği (`ses.hist`) tüm oturumu kapsar: saniyede bir örnek, 160'a ulaşınca ikişer birleşir ve aralık (`ses.hI`) iki katına çıkar.
  - Uyarı: 30 sn sürekli skor < 50.
- **Fitness modu**
  - Hareketler `EX` nesnesinde (squat, pushup, curl, press, lunge, plank, free). Her biri: `keys`, `dir` (-1 açı azalırken aktif), `rest`/`act`/`tgt` eşikleri, `val`, `arcs`, `form`, `grade`, `ref` (form notları), isteğe bağlı `pos`/`posMsg` (pozisyon ön koşulu: `pushup` ve `plank` için `flat` — omuz–ayak bileği çizgisi dikeyle `FLAT`=55°'den büyük açı yapmalı; değilse sayım/süre durur, tekrar durumu sıfırlanır). `press` ve `lunge` iki taraflı olduğu için `custom()` kullanıyor. `lunge` için tek bacağın (kalça–diz–ayak bileği) görünmesi yeterli; ikisi de görünüyorsa daha bükük diz ölçülür.
  - `fitFrame()` açıları çizer ve tekrar durum makinesini (`FS.phase` rest/act) çalıştırır; `finishRep()` tekrarı en uç anın fotoğrafıyla listeler. `hudSync()` sahnedeki büyük göstergeyi günceller.
- Yardımcılar: `a3()` üç nokta iç açısı, `fromV()` dikeyle açı, `tiltH()` yatayla açı. Koordinatlar piksel (landmark × W/H).
- Ön kamerada görüntü aynalı çiziliyor (`mirror`); canvas'a yazı yazarken `mx()` ile x'i çevir.

## Test
- Yerelde: depo kökünde `python3 -m http.server 8767`, sonra http://localhost:8767/postur/ (kamera için localhost ya da HTTPS gerekir).
- **Otomatik test:** sunucu açıkken http://localhost:8767/postur/test.html — uygulamayı iframe'de açar, sahte landmark besler ve sonuçları tabloda gösterir (sekme başlığı `GEÇTİ n/n` ya da `KALDI`; `window.__testDone`). Tekrar sayımı, şınav ve plankta yatay duruş kontrolü, lunge, press, postür açıları ve poz kaydı kapsanıyor. Her değişiklikten sonra çalıştır; yeni hareket ya da eşik eklersen senaryosunu da ekle. Test bir poz kaydedip siler.
- Kamerasız test kancası: `window.__postur.feed({image, poseLandmarks})`, `__postur.setMode('cam'|'img')`, `__postur.app('posture'|'fit')`, `__postur.ex('squat')`, `__postur.shot()` (son analizden poz çeker).
- Gerçek kullanım telefonda (Chrome / Safari). Mobil yerleşimi (390 px genişlik) kontrol et.

## Kurallar
- Depo kullanıcının GitHub Pages sitesi; `hava-gitari/`, `privacy/` vb. başka projeler de var — onlara dokunma.
- Ölçümler tıbbi tanı değil; arayüzdeki bu uyarıyı (Referans kartı ve footer) koru.
- Tasarım: iki temada da koyu petrol "ölçüm cihazı" ekranı (`color-scheme:dark`), tek turkuaz vurgu `--ac`; vurgu üstündeki yazı `--on`. Renkler `:root` değişkenlerinde; JS'deki `col()` ve canvas renkleri aynı paletten (ok `#2fc27a`, warn `#f0b429`, bad `#ff6b5e`). Kamera açılış ekranındaki çizim (çekül çizgisi + öne kaymış baş, 38°) gerçek geometriyle çizildi; değiştirirsen açıyı yeniden hesapla.
