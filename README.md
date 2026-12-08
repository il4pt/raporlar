# Roblox Askeri RP Oyunu: Memory ve Lag Optimizasyonu (Çalışma Kopyası)

Dec 7, 2026 · @l4ptl

Bu doküman, orijinal araştırma raporunun genişletilmiş çalışma kopyasıdır: ilk rapor aynen korunmuştur ve 7 Aralık 2026'da "DevForum derin araştırma" bölümü (Chrono, NPC ölçekleme, fizik replikasyonu, ağ kütüphaneleri, bütçe, sızıntı teşhisi ve uygulama planı) eklenmiştir. Ardından klasik sistemler (araç, tutuklama, kapı, siren, telsiz) için optimizasyon yöntemleri ve Studio'da okunan SpyCloud paketinin incelemesi eklenmiştir. Sonraki eklemeler en alttaki "Eklemeler" bölümünde yapılacak.

- [Özet](#özet)
- [Önce ölç: kasma nereden geliyor?](#önce-ölç-kasma-nereden-geliyor)
- [Harita ve StreamingEnabled: client memory'nin en büyük kolu](#harita-ve-streamingenabled-client-memorynin-en-büyük-kolu)
  - [Askeri RP'de streaming'e dikkat edilecek yerler](#askeri-rpde-streaminge-dikkat-edilecek-yerler)
  - [Streaming dışında harita tarafında memory kazandıran işler](#streaming-dışında-harita-tarafında-memory-kazandıran-işler)
- [Script mimarisi: sızıntıyı ve boş yere CPU yakmayı önle](#script-mimarisi-sızıntıyı-ve-boş-yere-cpu-yakmayı-önle)
  - [Sistemlerde sık görülen hatalar ve karşılıkları](#sistemlerde-sık-görülen-hatalar-ve-karşılıkları)
  - [Ağır işleri paralel çalıştırma](#ağır-işleri-paralel-çalıştırma)
  - [Native code generation](#native-code-generation)
- [Askeri RP sistemlerini tek tek inceleme](#askeri-rp-sistemlerini-tek-tek-inceleme)
  - [1. Silah ve mermi sistemi](#1-silah-ve-mermi-sistemi)
  - [2. Araçlar (zırhlı araç, helikopter, uçak, gemi)](#2-araçlar-zırhlı-araç-helikopter-uçak-gemi)
  - [3. Envanter, UI ve menüler](#3-envanter-ui-ve-menüler)
  - [4. Ses, efekt ve parçacıklar](#4-ses-efekt-ve-parçacıklar)
  - [5. NPC'ler (devriye askeri, hedef, eskiçağ düşman)](#5-npcler-devriye-askeri-hedef-eskiçağ-düşman)
  - [6. Hazır kitler ve free model'ler](#6-hazır-kitler-ve-free-modeller)
- [Sunucu otoritesi: kritik sistemleri sunucuya taşıma](#sunucu-otoritesi-kritik-sistemleri-sunucuya-taşıma)
  - [Hangi sistem nerede çalışmalı](#hangi-sistem-nerede-çalışmalı)
  - [“Tamamen sunucuda” ile lag arasındaki denge](#tamamen-sunucuda-ile-lag-arasındaki-denge)
  - [Önerilen mimari: hibrit, sunucu hakemli](#önerilen-mimari-hibrit-sunucu-hakemli)
  - [ByteNet Max ile ağ katmanı](#bytenet-max-ile-ağ-katmanı)
  - [Lag compensation (isteğe bağlı, başlangıçta kapalı)](#lag-compensation-isteğe-bağlı-başlangıçta-kapalı)
  - [Hile türleri ve bu mimarideki karşılıkları](#hile-türleri-ve-bu-mimarideki-karşılıkları)
- [DevForum derin araştırma: özel replikasyon, NPC ölçekleme ve fizik](#devforum-derin-araştırma-özel-replikasyon-npc-ölçekleme-ve-fizik)
  - [Roblox replikasyonu nasıl çalışır ve neden pahalı](#roblox-replikasyonu-nasıl-çalışır-ve-neden-pahalı)
  - [Chrono ve benzeri özel replikasyon sistemleri](#chrono-ve-benzeri-özel-replikasyon-sistemleri)
  - [NPC ölçekleme: ölçülmüş rakamlar](#npc-ölçekleme-ölçülmüş-rakamlar)
  - [Bant genişliği küçültme vakası: Astro Force (60 kat)](#bant-genişliği-küçültme-vakası-astro-force-60-kat)
  - [Fizik replikasyonu (IPR), araçlar ve network ownership](#fizik-replikasyonu-ipr-araçlar-ve-network-ownership)
  - [Ağ kütüphaneleri: karşılaştırmalara ne kadar güvenilir?](#ağ-kütüphaneleri-karşılaştırmalara-ne-kadar-güvenilir)
  - [Bütçe, culling ve bölge tabanlı aktivasyon](#bütçe-culling-ve-bölge-tabanlı-aktivasyon)
  - [Memory sızıntısı teşhisi: DevForum'dan öğrenilenler](#memory-sızıntısı-teşhisi-devforumdan-öğrenilenler)
  - [Bu oyun için uygulama planı](#bu-oyun-için-uygulama-planı)
- [Araç, tutuklama ve diğer klasik sistemler için optimizasyon](#araç-tutuklama-ve-diğer-klasik-sistemler-için-optimizasyon)
  - [Araç sistemi: kontrol listesi](#araç-sistemi-kontrol-listesi)
  - [Tutuklama sistemi: taşıma yöntemleri](#tutuklama-sistemi-taşıma-yöntemleri)
- [SpyCloud incelemesi (Studio'dan)](#spycloud-incelemesi-studiodan)
  - [Ölçümler](#ölçümler)
  - [Bulgular ve öneriler](#bulgular-ve-öneriler)
  - [İyi yapılmış olanlar](#i̇yi-yapılmış-olanlar)
  - [Askeri RP sistemlerini SpyCloud'a bağlarken](#askeri-rp-sistemlerini-spyclouda-bağlarken)
- [Örnek script'ler](#örnek-scriptler)
  - [1. Merkezi döngü: tek Heartbeat, çok görev](#1-merkezi-döngü-tek-heartbeat-çok-görev)
  - [2. Temizlik: Maid ve oyuncu yaşam döngüsü](#2-temizlik-maid-ve-oyuncu-yaşam-döngüsü)
  - [3. Object pool: mermi izi, kıvılcım, hit efekti](#3-object-pool-mermi-izi-kıvılcım-hit-efekti)
  - [4. Client'ta görsel mermi izi: tek döngü, havuz, üst sınır](#4-clientta-görsel-mermi-izi-tek-döngü-havuz-üst-sınır)
  - [5. Silah sunucusu: tek remote, rate limit, tek raycast](#5-silah-sunucusu-tek-remote-rate-limit-tek-raycast)
  - [6. NPC'ler: tek döngü, mesafeye göre seyrek güncelleme](#6-npcler-tek-döngü-mesafeye-göre-seyrek-güncelleme)
  - [7. UI: panelleri ihtiyaç olunca oluştur, yeniden kullan](#7-ui-panelleri-ihtiyaç-olunca-oluştur-yeniden-kullan)
  - [8. Sistemleri Luau Heap'te ayırt etmek](#8-sistemleri-luau-heapte-ayırt-etmek)
  - [9. Sunucu hakemli silah sistemi (5 dosya)](#9-sunucu-hakemli-silah-sistemi-5-dosya)
  - [10. ByteNet Max sürümü](#10-bytenet-max-sürümü)
- [Kontrol listesi](#kontrol-listesi)
- [Kaynaklar](#kaynaklar)
- [Eklemeler](#eklemeler)

## Özet

Kasmanın ve yüksek memory'nin üç ana kaynağı var ve çoğu zaman script sayısından çok script'lerin nasıl yazıldığına bağlı: haritadaki asset ve instance yükü, temizlenmeyen connection ve tablolar, her sistemin kendi döngüsü ile ağ trafiği. Roblox'un resmi rehberi client memory için en etkili tek adımın Instance Streaming olduğunu söylerken, script memory'sinde ana sorunun kapatılmayan connection'lar olduğunu belirtiyor ([Improve performance](https://create.roblox.com/docs/en-us/performance-optimization/improve)).

Bu rapor genel bir araştırma; senin oyununun asıl darboğazını ancak ölçüm gösterir. Önerilen sıra:

| Sıra | Adım | Neden |
| --- | --- | --- |
| 1 | Memory sekmesi, Script Profiler ve MicroProfiler ile ölç (telefonda da) | Hangi sistemin gerçekten pahalı olduğunu gösterir; tahminle optimize etme |
| 2 | StreamingEnabled'ı aç, yarıçapları küçült, kritik objeleri Persistent yap | Client memory'de Roblox'un gösterdiği en büyük kazanç |
| 3 | Texture, mesh, collision ve ses temizliği | Memory, piksel sayısına ve tekrar yüklenen asset'lere bağlı |
| 4 | Connection ve oyuncu tablolarını Maid ile temizle | Sunucu memory sızıntıları, özellikle uzun açık sunucularda |
| 5 | Sistem döngülerini tek merkezi Scheduler'a topla | Gereksiz CPU ve connection sayısı |
| 6 | Silah ve efektler: görseller client'ta, sunucu yalnızca doğrulasın, pool ve rate limit kullan (ayrıntı: Sunucu otoritesi bölümü) | CPU ve ağ trafiği |
| 7 | NPC'leri mesafeye göre güncelle, görsellerini client'ta üret | CPU, fizik ve replikasyon |
| 8 | Free model ve hazır kitleri denetle | Gizli instance üreten ve lag veya backdoor ekleyen script'ler |

&#91;embedded content: optimizasyon sırası · 8 adım\]

Sekiz adımın sırası yukarıdaki tabloyla aynı; vurgulu 6. adım bu raporda sunucu otoritesi ve ağ katmanı bölümlerinde ayrıntılandı.

**Güncelleme (7 Aralık 2026):** Bu raporun ilk sürümü genel bir araştırmaydı. Sonradan DevForum'daki yaklaşık 37 sayfa açılıp okundu ve "DevForum derin araştırma" bölümü eklendi. Üç ana sonuç: (1) bant genişliğinin çoğu sık gönderilen CFrame ve gereksiz remote'lardan gelir, kütüphane değiştirmek sonra gelir; (2) yüzlerce NPC için Humanoid'siz, sunucuda mantık ve client'ta görsel akışı ölçülmüş en büyük kazancı veriyor; (3) araç ağırlıklı oyunlarda ImprovedPhysicsReplication'ın 11 Ocak'ta varsayılan açık olması planlanıyor ve test edilmesi gerekiyor.

## Önce ölç: kasma nereden geliyor?

Kasmanın kaynağı CPU (script, fizik), render, ağ ya da memory olabilir ve her birinin çözümü farklıdır; Roblox da önce profil çıkarıp en pahalı adımı bulmayı öneriyor ([Improve performance](https://create.roblox.com/docs/en-us/performance-optimization/improve)). Aşağıdaki araçların hepsi Roblox'un kendi araçlarıdır, ek kurulum gerekmez.

| Araç | Nasıl açılır | Neyi gösterir |
| --- | --- | --- |
| Developer Console > Memory | F9 (veya sohbete `/console`) > Memory > Client/Server | CoreMemory, PlaceMemory, PlaceScriptMemory, UntrackedMemory; PlaceMemory içinde LuaHeap, Instances, Sounds, Gui |
| Luau Heap | Console > LuauHeap > Create Snapshot | Hangi script, tablo, fonksiyon ne kadar memory tutuyor; Unparented Instances (parent'ı olmayan ama script'in hâlâ tuttuğu objeler) |
| Script Profiler | Console > Script Profiler | Hangi script ne kadar CPU harcıyor (client/server ayrı kayıt) |
| MicroProfiler | Ctrl+F6 (mobilde Ayarlar > MicroProfiler) | Kare başına tüm görevler; turuncu kare script/fizik/animasyon, mavi ve kırmızı kare render darboğazı |
| Stats | Shift+F5 | Hızlı FPS ve memory özeti |

Kaynaklar: [Memory usage](https://create.roblox.com/docs/en-us/studio/optimization/memory-usage), [Script Profiler](https://create.roblox.com/docs/en-us/studio/optimization/scriptprofiler), [MicroProfiler](https://create.roblox.com/docs/en-us/performance-optimization/microprofiler).

Üç kural işini kolaylaştırır:

- **LuaHeap sürekli büyüyorsa** script kaynaklı memory sızıntısı vardır. **InstanceCount** sürekli artıyorsa silinmesi gereken objeler bir yerde tutuluyordur ([Improve performance](https://create.roblox.com/docs/en-us/performance-optimization/improve)).
- **60 FPS için kare süresi 16,67 ms'nin altında olmalı.** Ortalama kadar tutarlılık da önemli: 59 kare hızlı, 1 kare çok yavaşsa oyuncu yine takılma hisseder ([MicroProfiler](https://create.roblox.com/docs/performance-optimization/microprofiler)).
- **Telefonda test et.** Roblox'a göre oyuncuların çoğu telefon ve tablet kullanıyor, bu cihazlar termal ve güç sınırlarına sahip; orta seviye bir Android tablette iyi çalışan oyun masaüstünde çok daha iyi çalışır ([MicroProfiler](https://create.roblox.com/docs/en-us/performance-optimization/microprofiler)).

Kendi script'ini MicroProfiler'da görünür yapmak için kod bloğunu etiketle:

```lua
-- MicroProfiler'da "Silah_MermiGuncelle" adıyla ayrı bir şerit olarak görünür
debug.profilebegin("Silah_MermiGuncelle")
-- ... ölçmek istediğin iş
debug.profileend()
```

Oynarken memory'nin yönünü görmek için basit bir kayıt da işe yarar. Sürekli artıp hiç düşmüyorsa sızıntı şüphesi vardır:

```lua
-- Her 60 saniyede Luau heap boyutunu yazdırır (yaklaşık MB)
task.spawn(function()
	while true do
		task.wait(60)
		print(("[MEM] LuaHeap ~%.1f MB"):format(collectgarbage("count") / 1024))
	end
end)
```

## Harita ve StreamingEnabled: client memory'nin en büyük kolu

Roblox'a göre client memory'sini düşürmenin en etkili yolu Instance Streaming'i açmaktır; geniş haritalarda (askeri üs, şehir, cephe hattı) kazanç daha da büyür ([Improve performance](https://create.roblox.com/docs/en-us/performance-optimization/improve), [Memory Consumption](https://create.roblox.com/docs/projects/performance-optimization/memory)). Streaming yalnızca Workspace içindeki objeleri etkiler; ReplicatedStorage'daki objeler streaming dışındadır.

| Ayar (Workspace) | Resmi dokümandaki önerilen değer | Ne yapar |
| --- | --- | --- |
| StreamingEnabled | Açık | Streaming'i açar; Studio'da yeni place'lerde varsayılan açık |
| StreamingMinRadius | 64 | Bu yarıçaptaki objeler en yüksek öncelikle yüklenir ve asla stream out olmaz |
| StreamingTargetRadius | 1024 | Objelerin yüklenebileceği en uzak mesafe; memory'yi düşürmek için küçült |
| StreamOutBehavior | Opportunistic (varsayılan LowMemory) | Memory baskısı olmasa da uzak içeriğin boşaltılmasına izin verir |
| ModelStreamingBehavior | Improved (varsayılan Legacy) | Modeller, parçalarından biri uygun olunca stream edilir |
| StreamingIntegrityMode | PauseOutsideLoadedArea | Oyuncu yüklenmemiş bölgeye girerse oyunu duraklatır |

Kaynak: [Instance streaming](https://create.roblox.com/docs/en-us/workspace/streaming). Bu ayarlar script ile değiştirilemez, Studio'da Workspace üzerinde ayarlanır. Tablodaki değerler başlangıç noktasıdır; Roblox yarıçaplar için kesin bir "en iyi değer" vermiyor; küçültme yönünde deneyip MicroProfiler ve Memory sekmesiyle ölçmek gerekir.

### Askeri RP'de streaming'e dikkat edilecek yerler

Streaming açılınca client script'leri "obje hep oradadır" varsayımını yapamaz ([Techniques and conversion](https://create.roblox.com/docs/workspace/streaming/techniques)). Askeri oyunlarda sorun çıkaran noktalar şunlar:

- **ProximityPrompt, ClickDetector, Touched:** Parça client'ta yüklü değilse çalışmazlar. Her mesafeden çalışması gereken sistemler (silah dolabı, spawn noktası) için ilgili modeli Persistent yap, ama Persistent hiç boşaltılmadığı için memory'de kalıcı yer kaplar; az kullan.
- **Sabit referanslar:** `workspace.Base.Kapi` gibi doğrudan erişim, parça yoksa hata verir. `WaitForChild` kullan ya da `FindFirstChild` ile nil kontrolü yap.
- **RemoteEvent ile obje göndermek:** Olay ile obje ayrı yollardan gelir; client obje henüz yüklenmemiş olabilir. Timeout'lu `WaitForChild` veya sunucuda `RequestStreamAroundAsync` kullan.
- **ChildAdded ve CollectionService sinyalleri** stream in/out sırasında da tetiklenir; efektler tekrar oynamasın diye "Spawned" gibi bir attribute ile ilk doğuşu işaretle.
- **Sunucu tarafı kontroller:** Client'ın `GetDescendants` ve raycast sonuçları yalnızca yüklü içeriği görür. Mesafe, hasar ve bölge kontrollerini sunucuda yap.
- **Büyük model bölme:** Çok sayıda prop veya NPC tutan tek bir konteyner model, streaming verimini düşürür. Modelleri konuma veya mantığa göre küçük parçalara böl ve hiyerarşiyi düz tut.

### Streaming dışında harita tarafında memory kazandıran işler

- **Texture boyutu bellekte piksel sayısına bağlıdır, dosya boyutuna değil.** 1024x1024 bir texture, 512x512'nin dört katı grafik memory'si kullanır. Roblox büyük görseller için yaklaşık 512x512, küçük detaylar için çoğunlukla 256x256 altını öneriyor ([Memory Consumption](https://create.roblox.com/docs/projects/performance-optimization/memory)).
- **Aynı mesh'i bir kez yükle.** Aynı mesh'in tekrar yüklenmesi ayrı asset ID alır ve memory'ye birden fazla kez girer. Haritayı tek parça halinde import etmek bu kopyaları üretir; objeleri tek tek import et.
- **CollisionFidelity:** Precise ve Default pahalıdır. Küçük ve sabit parçalarda Box, küçük-orta objelerde Box veya Hull kullan; çarpışması gerekmeyen parçalarda CanCollide, CanTouch ve CanQuery'yi kapat.
- **RenderFidelity** ayarını Automatic veya Performance yap; statik modellerde `LevelOfDetail` için SLIM kullan.
- **Kısmi saydamlık (0 ile 1 arası) overdraw yapar.** Mümkünse yalnızca 0 veya 1 kullan ([Design for performance](https://create.roblox.com/docs/en-us/performance-optimization/design)).
- **Gölge ve ışık:** CastShadow, Light.Shadows, ışık menzili ve sayısını azalt.
- **Çok büyük haritayı bölmek:** Roblox, büyük place'leri daha yönetilebilir parçalara bölüp TeleportService ile geçiş yapmayı da seçenek olarak sunuyor (ör. ana üs, eğitim alanı, cephe hattı ayrı place).

## Script mimarisi: sızıntıyı ve boş yere CPU yakmayı önle

Çok sayıda sistemin olduğu bir oyunda memory'yi asıl şişiren şey genelde sistemlerin sayısı değil, her birinin kendi döngüsünü, kendi connection'larını ve kendi tablolarını çoğaltması ve hiç temizlememesidir. Roblox'un resmi rehberindeki kurallar şunlar ([Improve performance](https://create.roblox.com/docs/en-us/performance-optimization/improve)):

- **Engine, bağlı event'leri, callback'lerini ve bunların tuttuğu değerleri asla çöpe atmaz.** Bir connection'ı üç yoldan biriyle kapatman gerekir: `Disconnect()`, event'in sahibi objeyi `Destroy()` etmek ya da connection'ın bağlı olduğu script'i yok etmek.
- **Player objeleri oyuncu çıkınca otomatik yok edilmez.** Sunucuda `Player.CharacterAdded` gibi connection'lar bu yüzden sızabilir. Roblox, `Workspace.PlayerCharacterDestroyBehavior` ayarını açmayı ya da `CharacterRemoving` ve `PlayerRemoving` içinde `task.defer` ile elle `Destroy()` etmeyi öneriyor.
- **Oyuncu başına tabloya eklenen kayıtlar** (örneğin `PlayerAdded` içinde) işi bitince silinmezse tablo büyür ve üzerinde yapılan her döngü yavaşlar.
- **Sızıntılar sunucuda özellikle tehlikelidir**, çünkü sunucu günlerce açık kalırken bir client oturumu çok daha kısadır. Askeri RP sunucuları uzun süre açık kaldığı için bu seni doğrudan ilgilendiriyor.
- **RunService event'lerini (Heartbeat, PreRender vb.) sadece gerçekten sık çalışması gereken işlere ayır**, örneğin kamera. Diğer işleri daha seyrek çalıştır; büyük işleri `task.wait()` ile kareler arasına böl.
- **Ağır tablo işlemleri** (serileştirme, derin kopyalama) büyük tablolarda çok pahalıdır.
- **Başlangıçta gerekmeyen işleri ertele**, örneğin oyuncunun henüz açmadığı UI panelleri.

### Sistemlerde sık görülen hatalar ve karşılıkları

| Hata | Neden maliyetli | Yapılacak |
| --- | --- | --- |
| Her silah, araç ve NPC için ayrı `Heartbeat` veya `while true do` döngüsü | N sistem = N ayrı connection ve N ayrı döngü; NPC'lerde ayrı RunService bağlantısı laga yol açan örneklerden biri ([DevForum](https://devforum.roblox.com/t/optimal-way-to-handle-npcs/3128365)) | Tek merkezi döngü, objeleri bir tabloda tut ve hepsini tek `Heartbeat` içinde güncelle |
| Connection'ları saklayıp kapatmamak | Callback ve yakaladığı değerler bellekte kalır | Maid veya Janitor deseni ile toplu cleanup |
| Oyuncu ve karakter olaylarını temizlememek | Oyuncu ayrılınca connection'lar canlı kalır | `PlayerRemoving` ve `CharacterRemoving` içinde cleanup |
| Her mermi, kıvılcım ve ses için `Instance.new` ve `Destroy` | Sık oluşturma ve silme pahalı; bullet-hell benzeri sistemlerde havuz kullanımı öneriliyor ([DevForum](https://devforum.roblox.com/t/pooler-lets-go-for-a-swim/1677672)) | Object pool (örnek aşağıda) |
| Mermi veya efekti sunucuda üretip herkese replike etmek | Ağ ve sunucu maliyeti | Görsel mermi ve efektleri client'ta üret, sunucu yalnızca hasar doğrulasın |
| Sunucuda TweenService ile sürekli hareket | Her kare replike olur ve titrek görünür | Tween'i client'ta yap |
| Remote'ları her karede ateşlemek | Trafik ve sınır aşımı | Sadece değişiklikte gönder, rate limit koy |
| "Anti-lag" script'leri ve toolbox kitleri | Forumda sık sık lag ekleyen ya da backdoor taşıyan script olarak anlıyor ([DevForum](https://devforum.roblox.com/t/do-anti-lag-scripts-actually-work/1685514)) | Kullanma; önce kendi script'ini ölç |

### Ağır işleri paralel çalıştırma

Varsayılan olarak tüm script'ler tek thread'de sırayla çalışır. Parallel Luau ile NPC mantığı, raycast doğrulaması ve prosedürel üretim gibi işleri farklı `Actor`'lar altına bölüp aynı anda çalıştırabilirsin. Dikkat edilecekler ([Parallel Luau](https://create.roblox.com/docs/en-us/scripting/multithreading)):

- Script'i Actor altına koymak tek başına yetmez; aynı Actor'daki script'ler hâlâ sırayla çalışır. Paralellik farklı Actor'lardan gelir.
- Paralel bölümde bazı API'ler güvenli değildir; API referansındaki thread safety etiketlerine bak. `require()` paralel bölümde kullanılamaz, önce seri bölümde yükle.
- Her şeyi paralele taşıma. Roblox da bunun her iş için geçerli olmadığını belirtiyor.

### Native code generation

Bazı sunucu script'leri için, script'i bytecode yerine makine koduna derleyen bir işaret kullanılabiliyor ([Improve performance](https://create.roblox.com/docs/en-us/performance-optimization/improve)). Bu, matematik ağırlıklı döngülerde işe yarar; önce Script Profiler ile gerçekten CPU harcayan script'i bul, sonra dene ve ölç.

## Askeri RP sistemlerini tek tek inceleme

Aşağıdaki bulgular Roblox'un resmi rehberlerinden ve DevForum'daki geliştirici tartışmalarından geliyor. Forum kaynakları resmi başvuru değil, topluluk deneyimidir; her birini kendi oyununda profil çıkararak doğrula.

### 1. Silah ve mermi sistemi

Silahlar, kalabalık askeri RP'de en çok script yükü üreten sistemdir. Forumdaki örneklerde lag tipik olarak şu yerlerden geliyor:

- **Karşılıklı sunucu yükü:** Her atışı sunucuda işleyen sistemlerde 6+ oyuncu birlikte ateş edince atış hızı düşüyor, hit tespiti bozuluyor ve görsel efektler geriden geliyor ([DevForum: Weapon server lag](https://devforum.roblox.com/t/weapon-server-lag/741326)). Önerilen yapı: görsel efektleri client'ta üret, sunucu yalnızca hasarı ve ateş etme izni kontrolünü yapsın ([DevForum: non-laggy guns](https://devforum.roblox.com/t/how-to-make-non-laggy-guns/629880)).
- **Her atışta part oluştur ve sil:** Bunun yerine part cache (object pool) kullan. Bir forum örneğinde hit tespitini döngüden çıkarmak \~200 mermiyi 30 FPS'te çalışır hale getirmiş; başka bir kullanıcı da PartCache önermiş ([DevForum](https://devforum.roblox.com/t/how-to-optimize-this-script-its-currently-very-laggy/1762885)).
- **Kompleks mermi kütüphaneleri:** FastCast popüler ama “hitscan” (anında isabet) silahlarda gereksizdir; hitscan için tek `Raycast` yeterli ([DevForum](https://devforum.roblox.com/t/is-fast-cast-worth-it/962489)). Gerçek mermi yolu istiyorsan FastCast2 görsel mermiler için yerleşik ObjectCache sunuyor ([FastCast2 dokümanları](https://weenachuangkud.github.io/FastCast2/docs/api-reference)).
- **Beklenmedik pahalı işler:** Atış anında bir part'ın boyut ve konumunu değiştirmek (örn. lazer görünümü) harita büyüdükçe lag spike'ı artırmış ([DevForum](https://devforum.roblox.com/t/lag-spikes-whenever-gun-is-shot/2082226)).
- **Remote sınırları:** Her mermi için client'tan sunucuya remote göndermek, sınır aşımı ve zaman aşımına yol açabilir. Bir forum yanıtı client tarafı için saniyede \~15 çağrı sınırından söz ediyor, ancak Roblox'un güncel dokümanlarında kesin bir rakam bulamadım ve forumdaki rakamlar tutarsız (15, 20, 30 gibi). Bu yüzden sabür rakama güvenme: tam otomatik silahlarda ateşi toplu gönder veya sadece atış başlangıç/bitişini gönder, sunucuda kendi rate limit'ini koy.
- **Hazır silah kitleri (ACS gibi):** Forumdaki bazı kullanıcılar ACS'in kendi başına laggy olmadığını, sorunun çoğunlukla oyundaki optimizasyon eksikliğinden geldiğini söylüyor; bu bir görüş, kendi oyununda ölç. Aynı thread'de bir kullanıcı hasar remote'unda sunucu doğrulaması olmadığını söylüyor ([DevForum](https://devforum.roblox.com/t/acs-advanced-combat-system-robloxs-1-fps-combat-system/1285741/16)). Kit kullanıyorsan Script Profiler ile her kit script'ini ölç ve hasar remote'unu sunucuda doğrula.

### 2. Araçlar (zırhlı araç, helikopter, uçak, gemi)

Arıza genelde network ownership ve fizik maliyetinden gelir:

- **Network ownership sürücüde olursa** sürüş akıcı olur, ancak diğer oyuncular ve yolcular araç hareketini kesik görebilir; bu bilinen bir ticaret ([DevForum](https://devforum.roblox.com/t/if-cars-network-owner-is-set-to-driver-it-makes-every-moving-object-laggy-on-passengers-screen/4732327)). Sunucuda tutmak doğru çarpışma verir ama giriş gecikmesi doğurur ([DevForum](https://devforum.roblox.com/t/render-lag-with-non-vision-lag-vehicles/3007223)).
- **Araç kullanılmıyorken** sunucuda süspansiyon ve kuvvet hesabı yapmak sunucuya ciddi yük bindirebiliyor ([DevForum](https://devforum.roblox.com/t/minimising-load-on-server-with-scripted-suspension/479791)). Boşta duran araçları anchor'layıp sürücü binince çöz.
- **Fizik ayarları:** Roblox'a göre adaptive stepping 60, 120 veya 240 Hz arasında ayarlanır; Fixed mod 240 Hz'e zorlar ve çok daha pahalıdır. Fazla joint ve constraint, fazla simule edilen assembly de maliyeti artırır ([Improve performance](https://create.roblox.com/docs/en-us/performance-optimization/improve)).
- **Araç mesh'leri:** Yoğun mesh'lerde RenderFidelity Automatic veya Performance, CollisionFidelity Box ya da Hull kullan.
- **Araç modeli yapısı:** Streaming rehberi “açık bir araç gibi mantıksal olarak birbirine bağlı parçaları gruplamayı” öneriyor ([Techniques](https://create.roblox.com/docs/workspace/streaming/techniques)). Araçları Atomic yapmak, parçaların birlikte gelmesini sağlar.

### 3. Envanter, UI ve menüler

- **ResetOnSpawn:** `StarterGui` içindeki ve `ResetOnSpawn` açık bir GUI her ölümün ardından yeniden oluşturulur. Bir forum raporunda bu durumun “Gui” memory kategorisini her respawn'da artırdığı ve düşmediği bildirilmiş ([DevForum bug raporu](https://devforum.roblox.com/t/guis-in-startergui-with-resetonspawn-do-not-get-garbage-collected/747852)). Her ölümde aynı UI'yi ve ona bağlı script connection'larını yeniden kurmanın da ayrı bir sızıntı riski var; kalıcı UI'lerde `ResetOnSpawn = false` kullan ve connection'ları tek sefer kur.
- **Statik ve dinamik UI'yi ayrı ScreenGui'lere böl.** Roblox, sabit UI'nin render önbelleğini çok hareketli UI'nin bozmaması için bunu önermiş ([DevForum: Static UI Performance](https://devforum.roblox.com/t/static-ui-performance-improvements/222557)).
- **Yüzlerce elemanı aynı anda tutmak yerine** az sayıda elemanı yeniden kullan (scroll listelerinde yalnızca görünen satırları oluştur, kaydıkça güncelle) ([DevForum](https://devforum.roblox.com/t/best-way-to-handle-large-amounts-of-ui-objects-while-maintaining-decent-memory/2293586)).
- **Görsel boyutu:** UI ikonları için sprite sheet kullan, küçük görselleri 256x256 altında tut ([Memory Consumption](https://create.roblox.com/docs/projects/performance-optimization/memory)). Rütbe rozetleri ve ikonları tek sayfada topla.
- **Envanter güncellemesi:** Roblox, gönderilen verinin yalnızca değişen öğe olmasını, tüm envanter olmamasını öneriyor.
- **Kapalı panelleri başlangıçta yükleme.** Oyuncu açmadığı panelleri ihtiyaç olunca oluştur (rehberde: başlangıçta gerekmeyen işleri ertele).

### 4. Ses, efekt ve parçacıklar

- **Ses dosyaları hepsi aynı anda yüklenirse beklenmedik şekilde çok memory tutabilir**; Roblox bunları oyunun bölümlerine göre yüklemeyi öneriyor ([Memory Consumption](https://create.roblox.com/docs/projects/performance-optimization/memory)). Silah, patlama ve araç seslerini oyuncu o bölgedeyken yükle.
- **ParticleEmitter:** Özelliklerini çalışırken değiştirmek render performansını gözle görülür şekilde düşürebilir ve parçacıklar batch olmaz, draw call artırabilir.
- **Patlama, büyü ve namlu alevi** gibi client'ın kendi oluşturabileceği efektleri sunucudan replike etme ([Improve performance](https://create.roblox.com/docs/en-us/performance-optimization/improve)).
- **Ambient sesler:** Streaming açıkken sesler, parent'ı stream out olunca durur; Persistent bir modele ya da streaming'e tabi olmayan bir konteynere koy.

### 5. NPC'ler (devriye askeri, hedef, eskiçağ düşman)

Roblox'un NPC'ler için resmi önerileri ([Improve performance](https://create.roblox.com/docs/en-us/performance-optimization/improve)):

- Gereksiz `HumanoidStateType`'ları `SetStateEnabled()` ile kapat (tırmanışı olmayan NPC'de Climbing gibi).
- Hareket etmeyen NPC'lerden Humanoid'i kaldır, yerine `AnimationController` kullan.
- NPC animasyonlarını client'ta, yalnızca yakındaki NPC'ler için çalıştır.
- NPC modellerini silip yeniden yaratmak yerine havuzla; NPC'leri ancak oyuncular yakındayken doğurt.

Topluluk deneyiminden tekrar eden bulgular:

- **Pathfinding'i her NPC'de sürekli çalıştırma.** Yol hesabının (`ComputeAsync`) sayısını azalt; tek bir kontrolcü birkaç NPC'ye aynı rotayı versin ([DevForum](https://devforum.roblox.com/t/best-way-to-have-a-bunch-of-pathfinding-npcs-move-around/371130)).
- **Uzaktaki NPC'leri kapat, oyuncuyu görmeyen NPC'leri atla**; bir geliştirici bu yolla 65-70 “kafası çalışan” NPC'yi kabul edilebilir gecikmeyle yönettiğini yazıyor ([DevForum](https://devforum.roblox.com/t/any-tips-for-optimizing-smart-npcs/4730137)).
- **NPC'leri sunucuda render etme.** Sunucu sadece hesabı ve pozisyonu göndersin, model ve animasyonu client oluşturup oynatsın ([DevForum](https://devforum.roblox.com/t/parallel-luau-npcs/3812177)).
- **Her NPC için ayrı RunService bağlantısı yerine tek döngü** kullan.

### 6. Hazır kitler ve free model'ler

Roblox da, Creator Store'daki modellerin zararlı script'ler için denetlendiğini ancak bu sürecin tüm zararlı script'leri ayıklamayı garanti etmediğini söylüyor ([Third-party vulnerabilities](https://create.roblox.com/docs/scripting/security/third-party-vulnerabilities)). Yükleme süresi beklenenden uzunsa, Roblox bazı free model'lerin binlerce ekstra instance ürettiğini, bunun da oyuncu katılırken replike olan veriyi dramatik şekilde artırdığını belirtiyor ([Identify performance issues](https://create.roblox.com/docs/performance-optimization/identifying)). Askeri RP'de ACS, araç şasisi, kapı ve bina kitleri sık kullanıldığı için bunları doğrudan ilgilendiriyor:

- Explorer'da `Script` araması yap; bilmediğin, ismi anlamsız, çok iç içe klasörlerde saklanan script'leri incele.
- Önce InstanceCount ve PlaceScriptMemory'ye bak; başlangıçta beklenenden çok daha yüksekse bir kit çok objeyi üretiyor olabilir.
- Her kitin kendi `while true do` döngülerini ve `Heartbeat` bağlantılarını listele; çoğunu merkezi döngüye taşıyabilirsin.

## Sunucu otoritesi: kritik sistemleri sunucuya taşıma

Client'ta çalışan kodu gizlemenin yolu yok; çözüm, kritik mantığı sunucuda tutup client'a yalnızca girdi, arayüz ve görsel bırakmaktır. Roblox'un güvenlik rehberi, exploiter'ın replike edilen her LocalScript'i ve ModuleScript'i, client'ta hiç çalışmasa bile decompile edebildiğini ve mantık ile verinin baştan itibaren ServerScriptService'te tutulması gerektiğini söylüyor ([Security and cheat mitigation tactics](https://create.roblox.com/docs/en-us/scripting/security/security-tactics)). DevForum'da da obfuscation'ın işe yaramadığı, tek gerçek çözümün kritik mantığı sunucuya taşıyıp client'ı girdi, UI ve görselle sınırlamak olduğu söyleniyor ([DevForum](https://devforum.roblox.com/t/obfuscate-local-scripts-from-exploiters/4101302)).

Bu çözümün sınırları var: sunucuya taşıdıktan sonra da client'ta girdi kodu, UI, animasyon, ses ve modeller kalır ve bunlar kopyalanabilir. Hedef “hiç çalınamaz” değil, “çalınan kodun tek başına işe yaramaması”. Bir geliştirici ayrıca sunucunun aimbot, ESP gibi hileleri güvenilir şekilde tespit edemediğini yazıyor ([DevForum](https://devforum.roblox.com/t/help-with-anti-cheat-for-client-side/3346170)); bunlar sunucu otoritesiyle tamamen biten sorunlar değil.

### Hangi sistem nerede çalışmalı

| Sistem | Sunucuda kalması gerekenler | Client'a bırakılabilecekler |
| --- | --- | --- |
| Silah | Mermi, şarjör, atış hızı, yayılma, raycast, hasar, öldürme | Girdi, ses, namlu alevi, iz, HUD |
| Envanter ve yükleme | Hangi silahın var, hangisi elinde | Liste gösterimi |
| Rütbe ve yetki | Kim neyi yapabilir | Menü gösterimi |
| NPC | Karar, hasar | Model ve animasyon |
| Araç | Hasar, yakıt, binme izni, hız ve konum doğrulaması | Sürüş girdisi, kamera, motor sesi |
| Admin komutları, ekonomi, veri | Tamamı | Yalnızca arayüz |

&#91;embedded content: client ve sunucu sorumlulukları\]

Sol tarafın tamamı oyuncunun bilgisayarında durur ve kopyalanabilir; kararlar ve veriler sağ taraftadır.

Araçların fiziğini tamamen sunucuya almak giriş gecikmesi yaratıyor; forumda araç sahipliğini sürücüye vermenin akıcı sürüş verdiği ama sunucuda tutmanın doğru çarpışma için gecikme getirdiği anlatılıyor ([DevForum](https://devforum.roblox.com/t/render-lag-with-non-vision-lag-vehicles/3007223)). Araçlar için tam sunucu fiziği yerine hız ve konum doğrulaması daha dengeli bir başlangıç olur; bu ayrı bir çalışma konusu.

### “Tamamen sunucuda” ile lag arasındaki denge

Roblox'un kendi dokümanı, her oyuncu eylemini sunucuya gönderip sonucu bekleyen bir sistemin belirgin giriş gecikmesi yaşayacağını söylüyor; Server Authority modeli bunu client'ın sonucu önceden tahmin etmesiyle gizliyor ([Server authority](https://create.roblox.com/docs/en-us/projects/server-authority)). Üç yaklaşım var:

| Yaklaşım | Hile direnci | Hissedilen gecikme | Not |
| --- | --- | --- | --- |
| Client hakem (client hasar ve hedef bildirir) | Düşük | En düşük | Önerilmez; hasar remote'u sahtelenebilir |
| Hibrit: client girdi ve anlık görsel, sunucu hakem | Yüksek | Atış hissi anlık; isabet onayı yaklaşık ping kadar geç gelir | Önerilen başlangıç |
| Roblox Server Authority | En yüksek | Tahminle düşük | Ağır kurulum; aşağıya bak |

DevForum'daki ortak görüş de hibrit yönde: client anlık geri bildirim için sahte bir mermi üretsin, isabet ve hasar sunucuda kaydedilsin ([DevForum](https://devforum.roblox.com/t/how-do-you-keep-gun-fire-delay-minimal/307719)).

**Server Authority'yi neden ilk adım yapmadım.** Bu model için `Workspace.AuthorityMode` Server olmalı, StreamingEnabled açık olmalı ve birkaç ek ayar gerekiyor; Tool'lar tam desteklenmiyor, simülasyon içinde `Destroy()` ve `Parent` değiştirmek hata veriyor ([Server authority](https://create.roblox.com/docs/en-us/projects/server-authority)). Roblox bunu adil ve rekabetçi oyunlar (FPS, yarış, spor) için tarif ediyor. Bir Roblox mühendisinin DevForum yazısı da geri sarma ve yeniden simülasyonun client CPU yükünü artırdığını söylüyor ([DevForum](https://devforum.roblox.com/t/server-authority-tech-deep-dive-engineering-insights/4624565)). Araç, NPC, envanter, rol sistemi olan bir askeri RP için tüm oyunu bu modele geçirmek büyük bir yeniden yazım olur. Bu benim değerlendirmem; ileride rekabetçi bir mod eklersen o mod için tekrar bakılabilir.

**Ölçek notu.** “Günlük 200-400 oyuncu” bilgisini kullandım; sunucu başına eş zamanlı oyuncu sayısını bilmiyorum. Aşağıdaki mimari tipik sunucu büyüklüklerinde makul, ancak gerçek maliyeti Script Profiler ile kendi sunucunda ölçmelisin.

### Önerilen mimari: hibrit, sunucu hakemli

1. **Client:** Tuşa basılınca kamera ışınından hedef nokta bulunur, karakterin başından o noktaya bir yön hesaplanır ve `Fire` remote'una **yalnızca yön** gönderilir. Hasar, hedef, silah adı gönderilmez.
2. **Client (aynı kare):** Ses, namlu alevi ve mermi izi anında oynatılır.
3. **Sunucu:** Rate limit, tip ve NaN kontrolü, oyuncunun elindeki silah (sunucu tutar), atış hızı ve mermi kontrolü, yayılma, **başlangıcı sunucudaki karakterin başından alarak** raycast ve hasar.
4. **Sunucudan geri:** Atıcıya güvenilir remote ile isabet onayı; yalnızca yakındaki oyunculara görsel için unreliable remote.

Roblox'un rehberi, client'ın başlangıç noktasını ve vurduğu parçayı bildirmesini, sunucunun da başlangıcın karaktere yakın olduğunu, isabet noktasının parçaya yakın olduğunu ve aradaki sabit geometrinin hattı kesmediğini doğrulamasını öneriyor; ayrıca atış hızı, mermi sayısı ve hedefin düşman ve canlı olup olmadığının kontrolünü sıralıyor ([Securing the client-server boundary](https://create.roblox.com/docs/scripting/security/client-server-boundary)). Ben, client'ın kontrol ettiği şeyi daha da azaltmak için başlangıç noktasını sunucudan aldım; bedeli, kamera ile karakter başı arasındaki küçük paralaks farkıdır.

**Lag'i azaltan tasarım kararları:**

- Silah değerleri client'a hiç gönderilmez; client'ta kopyalanacak hasar tablosu kalmaz.
- Görsel efekt yalnızca 400 stud içindeki oyunculara gider; tüm sunucuya yayın yapılmaz. Bu benim tasarım kararım, kazancını ölçmedim.
- Görsel için `UnreliableRemoteEvent` kullanıldı; Roblox, sıra ve güvenilirlik gerekiyorsa normal RemoteEvent kullanılmasını söylüyor ([UnreliableRemoteEvent](https://create.roblox.com/docs/reference/engine/classes/UnreliableRemoteEvent)). Hasar ve isabet onayı güvenilir remote ile gider.
- Otomatik silahta client yalnızca atış başına bir `Vector3` gönderir. Remote sınırları konusunda kesin resmi rakam bulamadığım için sunucuda kendi rate limit'ini koydum.
- Her atış tek raycast; çok saçmalı silah ve çok NPC raycast yükü büyütürse Parallel Luau'nun “sunucu tarafı raycast doğrulaması” kullanımı var ([Parallel Luau](https://create.roblox.com/docs/en-us/scripting/multithreading)).

### ByteNet Max ile ağ katmanı

Oyunda ByteNet Max kullanıldığı için silah sistemini de onun paketleri üzerinden konuşturmak mantıklı. Mimari değişmiyor; RemoteEvent çağrıları paketlere dönüşüyor. Kullanım şekli şu: güvenilir paketler RemoteEvent, güvenilmez paketler UnreliableRemoteEvent üzerinden gidiyor ve yazmalar her Heartbeat'te toplu gönderiliyor ([Reliability and batching](https://elitriare.github.io/ByteNet-Max/guides/reliability/)).

&#91;embedded content: bir atışın paket yolu\]

Çizgilerin hangi kanaldan gittiği paket tanımlarından gelir. Silah paketlerini şöyle eşledim:

| Eski remote | ByteNet Max paketi | Kanal | Neden |
| --- | --- | --- | --- |
| Fire | `vec3` (yalnızca yön) | Güvenilir | Hasar kararlarına giden istek; belge hasar kararı için güvenilmez kanalı yasaklar |
| Reload, Equip | `uint8` (slot) | Güvenilir | Durum değişimi |
| AmmoUpdate | `struct` (Slot `uint8`, Ammo ve Reserve `uint16`, Interval `float32`) | Güvenilir | Sunucunun kesin durumu |
| HitConfirm | `struct` (Killed `bool`) | Güvenilir | Onaylanan eylem |
| ShotFx | `struct` (Origin `vec3`, Hit `vec3`, Slot `uint8`) | Güvenilmez | Yalnızca görsel; kaybolursa önemi yok |

Belge güvenilmez kanalı en yeni değerin önemli olduğu veriler, kozmetik efektler ve hızlı değişen görseller için öneriyor; satın alma, hasar kararı ve envanter değişikliği için kullanmayı yasaklıyor ([Reliability and batching](https://elitriare.github.io/ByteNet-Max/guides/reliability/)).

**Dikkat edilecekler:**

- **Tip doğrulaması yetki kontrolü değildir.** Kitaplık veriyi şemaya göre seri hale getiriyor; sayfa, mantığın ve yetkinin hâlâ sizde doğrulandığını ve hasar, ödül gibi değerleri sırf tipi uyuyor diye kabul etmemek gerektiğini söylüyor ([Security and limits](https://elitriare.github.io/ByteNet-Max/guides/security/)). Bu yüzden `WeaponService`'teki NaN kontrolü, mermi ve atış aralığı kontrolü ve rate limit aynı kalıyor. Rate limit'i bayt sınırından ayrı tutmak da sayfanın önerisi.
- **Bayt bütçesi.** Client'tan gelen buffer'lar `MAX_BUFFER_SIZE` ile sınırlı; varsayılan 8.192 bayt ve aynı değer saniyelik bütçe. Sayfa bütçe aşılınca ne olduğunu anlatmıyor, `vec3` boyutunu da vermiyor. Değeri artırmadan önce hızlı silahla tuşa basılı tutarak atışların düşmediğini test et.
- **Toplu gönderim.** `send` hemen göndermiyor, kuyruğa alıyor ve Heartbeat'te gönderiyor. Bunun atış gecikmesine etkisini ölçmedim; en fazla bir kare süreceğini varsayıyorum, bu benim çıkarımım.
- **Sıralama.** Belge paketler arası sıralamadan bahsetmiyor. Güvenilir ve güvenilmez paketler arasında sıra garantisi varsayma; `WeaponState` zaten durumu sunucuda tuttuğu için bu bir sorun yaratmıyor.
- **Query'yi atışta kullanma.** Query, cevap bekleyen ayrı bir taşıma; belge onu paket akışlarının yerine kullanmamayı söylüyor. Atış paket olarak kalıyor.
- **Dar tipler.** Belge en dar tipi seçmeyi (`uint8`, `uint16`, `float32`) ve büyük iç içe nesneler yerine ID kullanmayı öneriyor ([Choosing data types](https://elitriare.github.io/ByteNet-Max/guides/choosing-data-types/)). `auto` tipini üretim trafiği için önermiyor.
- **Kurulum sırası.** Ortak namespace modülü hem sunucuda hem client'ta require edilmeli ve sunucu önce başlamalı ([README](https://github.com/Elitriare/ByteNet-Max)). README, Wally sürümünü 0.2.7 gösteriyor; kullandığın sürümle API'nin aynı olduğunu kontrol et. Ayrı bir proje olan ByteNet (ffrostfall) ile karıştırılmasın.

**Lag'e etkisi (benim değerlendirmem):** ByteNet Max veriyi buffer'a çevirerek bant genişliğini ve serileştirme maliyetini düşürmeyi hedefliyor. Atışta hissedilen gecikmeyi ise asıl oyuncunun ping'i belirler; bu yüzden kütüphane tek başına silah lag'ini çözmez. Kazancını kendi sunucunda Script Profiler ve ağ trafiği ölçümleriyle gör.

### Lag compensation (isteğe bağlı, başlangıçta kapalı)

Hareket eden hedeflere hitscan atışlarında sunucu, hedefi client'ın gördüğünden biraz ilerde görür ve atışı kaçırabilir. Bir DevForum yanıtı, önce lag compensation olmadan başlayıp oyuncular şikayet ederse eklemeyi öneriyor ([DevForum](https://devforum.roblox.com/t/lag-compensation-with-hitscan-revisited/763848)). Eklersen yaklaşım, sunucuda oyuncu konumlarının kısa geçmişini tutup atış anında geri sarmak; Valve bu geçmişi varsayılan olarak en fazla 1 saniye tutuyor ([Valve](https://developer.valvesoftware.com/wiki/Lag_Compensation)), Unity ise 250-500 ms ile sınırlamayı öneriyor, aksi halde oyuncunun duvar arkasında vurulduğu durumlar çıkıyor ([Unity](https://docs.unity3d.com/Packages/com.unity.netcode@1.8/manual/server-rewind.html)). Roblox'un kendi ağ tamponu üzerinde kontrolün olmadığını söyleyen geliştiriciler de var ([DevForum](https://devforum.roblox.com/t/server-sided-hit-detection-with-lag-compensation/3322386)), yani sonuç kusursuz olmaz. Hazır çözüm olarak [Rewind](https://text21.github.io/Rewind) ve SecureCast adında topluluk kütüphaneleri var; ikisini de incelemedim.

### Hile türleri ve bu mimarideki karşılıkları

| Hile | Client hakem sistemde | Bu mimaride |
| --- | --- | --- |
| Sınırsız mermi | Client sayıyı tutar, değiştirilir | Mermi sunucuda `WeaponState` içinde |
| Hasar değeri veya hedef sahteleme | Client hasarı gönderir | Client hasar ve hedef göndermez |
| Atış spam'i | Remote sınırsız çağrılır | Token bucket ve sunucuda atış aralığı kontrolü |
| Yayılmasız atış | Client yayılmayı atlar | Yayılma sunucuda uygulanır (geri tepme görseli client'ta kalır) |
| Sahte yön (NaN, sonsuz) | Kontrol yok | `validDirection` reddeder |
| Başka silah adı söyleme | Client silah adı gönderir | Elindeki silah sunucuda tutulur |
| Duvar arkasından vurma | Client isabeti söyler | Sunucu raycast'i belirler |
| Aimbot, ESP | Tespit edilemez | Yine tespit edilemez; yalnızca davranışsal tespit ve rapor |

Uyarı: Roblox, client tarafı kontrollerün eninde sonunda aşılacağını da belirtiyor ([Security tactics](https://create.roblox.com/docs/en-us/scripting/security/security-tactics)); bu yüzden rate limit ve doğrulamanın sunucuda olması şart. Hareket doğrulaması (uçma, hızlandırma, ışınlanma) bu bölümün kapsamında değil; Roblox'un güvenlik rehberi onu ayrı bir sayfaya bağlıyor ve o sayfayı okumadım.

## DevForum derin araştırma: özel replikasyon, NPC ölçekleme ve fizik

Bu bölüm, ilk rapordan sonra DevForum'daki yaklaşık 37 sayfanın açılıp okunmasıyla eklendi (Chrono'nun 14 sayfalık konusu dahil). Forum yazıları resmi referans değil, topluluk deneyimidir; rakamların çoğu yazarın kendi testidir ve farklı sürümlerde alınmıştır. Her bölümde kaynak ve tarih belirtildi; “benim değerlendirmem” diyen yerler kaynakta yoktur.

### Roblox replikasyonu nasıl çalışır ve neden pahalı

Bant genişliği ve CPU maliyetinin çoğu, motorun iki varsayılan davranışından gelir: fiziksel parçaların CFrame'lerinin sürekli replike edilmesi ve her remote çağrısının sabit bir yük taşıması. Aşağıdaki değerler ffrostfall'un 26 Haziran 2022 tarihli (sonradan 2023'e kadar düzenlenmiş) açıklamasından gelir; yazar bunları "yaklaşık ve hatalı olabilir" diye işaretliyor, bu yüzden büyüklük sırası olarak oku ([DevForum](https://devforum.roblox.com/t/in-depth-explanation-of-robloxs-remoteevents-instance-replication-and-physics-replication-w-sources/1847340)).

| Veri türü | Boyut (bayt) | Ne yapmalı |
| --- | --- | --- |
| Boş remote çağrısı | \~9 | Her mesajda sabit yük var; çok küçük mesajları birleştir |
| `boolean` | 2 | Bayrakları tek sayıda birleştir |
| `number` | 9 | Tek sayı bile 9 bayt; `int16` veya buffer ile küçült |
| `string` | uzunluk + 2 | Uzun isim yerine kısa ID gönder |
| `Vector3` | 13 | Gerekirse `Vector3int16` kullan |
| `CFrame` (eksen hizalı) | 14 | Çoğu karakter için yalnızca konum ve yaw yeter |
| `CFrame` (rastgele dönüş) | 20 | Tam dönüşü yalnızca ragdoll gibi yerlerde gönder |
| `Instance` | 4 | Referans ucuz, ama instance'ı replike etmek pahalı |
| `EnumItem` | 4 | Küçük sabit kümeleri `uint8` ile gönder |
| `table` | 2 + elemanlar | Dizin başına ek yük yok; sözlük yerine dizi tercih et |

Aynı yazının diğer teknik iddiaları:

- **Fizik** güvenilmez ve sırasız gönderilir; yazı onu saniyede 20 kez replike edilip alıcıda 60 Hz'de interpole edilen bir sistem olarak anlatıyor. 13 Ekim 2025 tarihli bir özellik isteği ise `DFIntS2PhysicsSenderRate` hızlı bayrağının varsayılanının "saniyede 15" olduğunu söylüyor ([DevForum](https://devforum.roblox.com/t/allow-game-developers-to-configure-the-physics-replication-rate-for-their-games/4005498)). İki kaynak çelişiyor; güncel hızı kendi oyununda ölç.
- **Remote kuyruğu** her karede boşaltılır; çok hızlı ateşlenen remote'lar kısıtlanabilir ve dinleyicisiz çağrıların kuyruğu küçüktür, taşınca olaylar düşer.
- **Aynı karede aynı property birkaç kez değişirse** yalnızca son değer replike edilir.
- **Yazarın bant hedefi** istemci alımı için 100 kbps altı (\~12,5 KB/s) ve gönderim için 20 kbps altı (\~2,5 KB/s); yazı bunun oyuna ve oyuncu sayısına bağlı olduğunu belirtiyor.

Bu yazının iki öğüdü bugün de işe yarar: görsel efekti instance replike ederek değil, küçük bir remote ile her client'ta yerelde klonlayarak üret; ve çok sayıda parçanın CFrame'ini script ile sürekli değiştirme.

**Gerçek vaka: taretler.** 24 Aralık 2022'de bir geliştirici, yaklaşık 40 gemi, gemi başına yaklaşık 6 taret ve taret başına yaklaşık 2 namlu (hepsi Motor6D ile döndürülen) bir oyunda "100 bin ms üstü ping" bildirdi. Kare hızı normaldi; kasma sunucu bağlantısındaydı. Kök neden Motor6D'ler değildi: her taret için `RunService.Heartbeat` içinde `FireAllClients` ile remote ateşleniyordu ve kullanılmayan bir client denetleyicisini güncelliyordu. Çözüm, bu çağrıyı kaldırmak ve taretin hedef açısını yalnızca hedef noktası değiştiğinde güncellemekti. Yazar sorunu "büyük ölçüde çözüldü" diye işaretledi; Motor6D hareketi hâlâ biraz kesik ve titrekti ([DevForum](https://devforum.roblox.com/t/motor6d-turrets-causing-100k-ms-ping-lag/2086516)). Zırhlı araç, gemi veya helikopter taretleri olan bir askeri RP için bu doğrudan ilgili bir örnektir: taret ve silah dönüşü için **karede bir remote** genellikle gerekmez (bu vakada gereksizdi).

### Chrono ve benzeri özel replikasyon sistemleri

Chrono, Parihsz (ikinci bakımcı haotian2006) tarafından yazılmış, ücretsiz ve açık kaynaklı bir kütüphane. İlk konu 10 Ağustos 2025'te açıldı ve 14 sayfa sürdü; konuda anılan son sürüm Chrono@2.4.2 (28 Kasım 2026). Yazarın anlattığı sorunlar: Roblox fiziği sabit bir hızla replike ediyor (yazıda "varsayılan olarak 20 Hz"), karakterlerde ayarlanamayan büyük bir interpolasyon gecikmesi var ve bu gecikme düşük bant genişliği olan mobil cihazlar için tasarlanmış. Yazar ayrıca Roblox'un recv trafiğinin "10 kata kadar", send trafiğinin "100 kata kadar" fazla olabileceğini söylüyor; konuda bu iddiayı destekleyen bir ölçüm yok ([Chrono konusu](https://devforum.roblox.com/t/chrono-drop-in-custom-physics-replication-library/3873294)).

&#91;embedded content: varsayılan ve özel replikasyon yolu · kaynak: DevForum\]

**Chrono nasıl çalışıyor (konuda anlatıldığı kadar):**

- Her varlığın primary part CFrame'ini okuyup diğer client'lara kendisi gönderir ve ayarlanabilir, dinamik bir interpolasyon gecikmesi kullanır.
- **Batching:** snapshot'lar tek buffer'da birleştirilir. **Serdes:** veri buffer'a paketlenir. **Mesafeye göre replikasyon:** uzaktaki varlıkların hızı düşer ("yakının dışında tick hızı yarıya iner"). **Harekete duyarlı replikasyon:** oyuncu duruyorsa paket gönderilmez.
- Sunucuya ait varlıklar sunucuda bir kamera konteynerine konur; bu Roblox'un kendi replikasyonunu tamamen durdurur ve Chrono kendi sıkıştırılmış verisini gönderir.
- Varsayılan olarak yalnızca Y dönüşü gönderilir; tam dönüş için `SEND_FULL_ROTATION` ayarı var.
- Kurulum: hem sunucuda hem client'ta `require(ReplicatedStorage.Packages.chrono).Start()`; sunucuda `Start()` eksikse client hata verir.
- v2.2.0'dan itibaren interpolasyon modları var (`CFRAME`, `ALIGN`, `NONE`); v2.4.0 `BULK` (`workspace:BulkMoveTo`) ve özel fonksiyon modları ekledi.

**Sistemlerin karşılaştırması** (rakamlar yazarların kendi iddiaları veya kullanıcı testleridir):

| Sistem | Yaklaşım | Hile direnci | Ölçülen veya iddia edilen | Durum (Aralık 2026) |
| --- | --- | --- | --- | --- |
| [Chrono](https://devforum.roblox.com/t/chrono-drop-in-custom-physics-replication-library/3873294) | Oyuncu ve NPC; primary part CFrame, toplu buffer, mesafeye göre hız | Oyuncular client-authoritative; yazar: "kendi kontrollerini yazmalısın" (21 Temmuz 2026) | Kullanıcı testi: 100 pathfinding düşman \~50 KB/s (Ekim 2025, erken sürüm) | Aktif; v2 Nisan 2026'ya kadar deneyseldi; dokümantasyon eleştiriliyor |
| [BetterReplication](https://devforum.roblox.com/t/betterreplication-vastly-improve-your-combat-experience-by-fighting-lag/3260027) | Yalnızca oyuncu konumu; client → sunucu → client, buffer | "Anti-cheat yapmaz" (yazar) | V6.1'de paket %40 küçaldı (CFrame `i24` + `i16`); alıcı yükü oyuncu başına \~0,6 KB/s (yazar iddiası) | Chrono tarafından "superseded"; 256 oyuncu sınırı; R15 ragdoll hataları |
| [P2P Replication](https://devforum.roblox.com/t/stupid-simple-fast-character-position-replication/3162721) | 100 satırdan kısa; her client CFrame'ini unreliable remote ile Heartbeat'te gönderir | "0 anticheat" (yazar) | Bant ölçümü yok; \~20 oyuncu ve 5 FPS client ile denendi | Eylül 2024 örneği; araçları bozabilir |
| [Nerp](https://devforum.roblox.com/t/open-source-nerp-smooth-20hz-server-updates-on-a-60hz-client/4955859) | Yalnızca sunucu → client interpolasyonu (20 Hz → 60 Hz) | — | SMOOTH 100 ms, LOW\_LATENCY 75 ms gecikme | Yazar 7 Aralık 2026'da "kullanmayın, çok yavaş" diyor |
| [Chickynoid](https://devforum.roblox.com/t/chickynoid-server-authoritative-character-replacement/1660558) | Sunucu-otoriter karakter değiştirme; Humanoid fiziği kullanmaz | Yüksek | Tahmin davranışı konuda çelişkili | Konuyu açmadım; yalnızca arama özeti |
| Roblox Server Authority | Yerel; sunucu simüle eder, client tahmin eder | Yüksek | Roblox: sunucu maliyeti artar | Studio beta 9 Aralık 2025; genel çıkışı doğrulamadım |

**Chrono'da raporlanan sınırlar:**

| Konu | Rapor | Not |
| --- | --- | --- |
| Ragdoll | En çok raporlanan sorun: titreme, fırlama, kayma, uzuvların kaybolması (Kas 2025 - May 2026) | Yazar: "tüm ragdoll türlerini desteklemeyecek"; `ALIGN` modu ve özel ragdoll scripti önerildi |
| Kaynaklı (weld) karakterler | Taşıma veya tutma sisteminde iki karakter titrer | Geçici olarak interpolasyon kapatılır ya da replikasyon durdurulup sahiplik eşitlenir |
| Araç ve Seat | `NATIVE_WITH_LOCK` ile Seat/VehicleSeat çakışır; sürüş sonrası fırlama bildirildi | "CUSTOM bu sahiplik çakışmasını çözmez" (24 Temmuz 2026, kullanıcı) |
| Hız (velocity) | Varsayılan replikasyon kapalıyken HRP sabitlenir; `AssemblyLinearVelocity` 0 okunur | Hız için `entity.latestCFrame` veya snapshot kullan |
| Touched | `NATIVE_WITH_LOCK`'ta oyuncu sunucuda sabitlendiğinden `.Touched` tetiklenmez | Yazar, 15 Temmuz 2026 |
| Tek parça | Yalnızca primary part replike edilir | Parçayı `PrimaryPart` atanmış bir Model'e sar |
| Server Authority | Oyuncular için uyumsuz; NPC'ler için çalışır (Temmuz 2026) | Yazar: Server Authority interpolasyonu zaten iyileştiriyor |
| Dokümantasyon | Kullanıcılar örnek eksikliğinden şikayetçi (Aralık 2025 - Haziran 2026) | Yazar v2.3.0'da dokümanın yeniden yazıldığını söyledi |

**Askeri RP için ne anlama geliyor (benim değerlendirmem):**

- Chrono'nun en güçlü kanıtı NPC replikasyonunda. Sunucuya ait NPC'ler için bu daha düşük riskli bir adım; oyuncu hareketi client-authoritative olduğu için hile kontrolü ayrıca yazılmalı.
- Zırhlı araç, Seat ve ragdoll içeren sistemlerde raporlanan hatalar aynı alana denk geliyor; bu sistemlerde önce küçük bir test yap.
- Konuda bir kullanıcı arka kapı endişesi dile getirdi (14 Kasım 2026); cevapta kontrol edilebileceği söylendi ve konuda arka kapıyı doğrulayan bir şey yok. Ben GitHub deposunu açmadım; kullanmadan önce kodu kendin gözden geçir.
- Bu raporun ByteNet Max tabanlı silah ve ağ yapısı Chrono'dan bağımsız; Chrono yalnızca konum replikasyonunu (oyuncu, NPC) üstlenir, silah paketlerinin yerine geçmez.

### NPC ölçekleme: ölçülmüş rakamlar

DevForum'da NPC konularının ortak sonucu: Humanoid replikasyonu yüzlerce NPC'de darboğaz olur ve çözüm genelde sunucuda mantığı tutup görseli client'a bırakmaktır. Downrest 31 Aralık 2025'te kendi testlerini yayınladı ve Roblox'un replikasyonu yaklaşık 50 KB/s'de kıstığını söyledi; iki oyuncunun 50'şer birim kontrol etmesi bile bu sınıra yaklaşır ([DevForum](https://devforum.roblox.com/t/performance-tips-network-bandwidth-client-framerate-etc-for-custom-npc-replication/4202236)). Roblox'un kendi personelinin 2024 tarihli konuk makalesi de istemci alımı için 50 KB/s altını bütçe olarak veriyor ([DevForum](https://devforum.roblox.com/t/3127146)).

&#91;embedded content: NPC sayısına göre alım trafiği · Downrest (31 Aralık 2025), Lightweight NPCs (7 Ocak 2026)\]

Grafikteki iki seri ayrı testlerden geliyor; birebir karşılaştırma değil, büyüklük sırası göstergesi. Downrest kendi RemoteEvent sistemini 500 pozisyonda \~25 KB/s, 2.000 pozisyonda 120 KB/s olarak ölçtü. Başka bir kullanıcı (vantoanvh) 20 Hz'de 500 NPC için \~20 KB/s, delta-of-delta kodlamayla \~12 KB/s bildirdi; bu bir kullanıcı iddiası.

&#91;embedded content: önerilen NPC akışı · DevForum tekniklerinden derlendi\]

**Teknikler ve söylenen etkileri:**

| Teknik | Rakam veya etki | Kaynak ve not |
| --- | --- | --- |
| Humanoid'i bırak (AnimationController, attribute, özel hareket) | Bir MOBA geliştiricisi "büyük" iyileşme bildirdi, rakam vermedi | Lukaa\_Playz, Ağustos 2026 ([konu](https://devforum.roblox.com/t/humanoidenemy-optimisation/4804990)) |
| Replikasyonu seyrelt | \~10'da 1 sn (saniyede \~6 `FireAllClients`), yalnızca hareket edenler | Downrest, Aralık 2025 |
| Düşünme ve replikasyon hızını ayır | `thinkHzRate = 10`, `replicationHzRate = 2`; 300 NPC \~13 KB/s alım (500 birimlik culling) | MrChickenRocket, 7 Ocak 2026 ([konu](https://devforum.roblox.com/t/lightweight-npcs/4224897)) |
| Sıkıştır | CFrame \~20 bayt → `Vector3int16` \~6 bayt → `Vector2int16` \~4 bayt (Y yükseklik haritasından); yaw \~2 bayt | Downrest |
| Toplu render | `BulkMoveTo`; bir kullanıcıya göre \~%20 script activity, `Motor6D.Transform` \~%7 | vantoanvh; tek ve doğrulanmamış iddia |
| Render sınırlama | 1.000 NPC'de \~30 → \~60 FPS (kare başına \~333 NPC); hareket kesikleşir, son çare | Downrest |
| Render mesafesi | 250 stud ve 20 stud tampon | sydgyx, Temmuz 2026 |
| Kamera konteyneri hilesi | 120 sunucu zombisinde RECV \~100 KB/s; client sahipliğinde \~4 KB/s (exploit riski) | albizcan, Haziran 2025; konu bunu "çok tuhaf" bir hack olarak anıyor ([konu](https://devforum.roblox.com/t/npc-logic-on-client-vs-server/3686069)) |
| Humanoid durumlarını kapat | \~100 NPC'de sunucu bellek ortalaması \~1.000-1.100 MB (bu kurulumda); Freefall en pahalı durum olarak anılıyor | Virvek, Ağustos 2025 ([konu](https://devforum.roblox.com/t/stress-testing-multiple-npcs/3865003)) |
| Havuzla | Klonlamak en bellek-pahalı işlem (topluluk görüşü) | RocketSlither |
| Parallel Luau | Actor sayısı: ilk öneri 32-64, sonra 16-32; worker üst sınırı konuda 3 ve 16 diye çelişkili | Downrest; Outdoorrumble66 ([konu](https://devforum.roblox.com/t/parallel-luau-npcs/3812177)) |
| Flowfield pathfinding | Her NPC'de ayrı A\* yerine tek yol alanı | Downrest |

**Dikkat edilecekler:** Humanoid'siz NPC'ler gömlek ve pantolon giyemez (bir kullanıcı SurfaceAppearance kullandı); "bump" gibi olaylar RECV maliyeti ekler; Actor'lar bellek maliyeti getirir ve client'ta paralel thread sayısı 3 ile sınırlı anlatılıyor; render sınırlama motor hissini bozar. 2019'daki eski bir konu ise R15 yerine R6'ya geçmek 100 NPC'de fizik titremesini ortadan kaldırdığını söylüyor; bu eski bir gözlem ve güncel sürümde doğrulanmadı ([DevForum](https://devforum.roblox.com/t/methods-of-reducing-network-and-physics-lag-with-large-numbers-of-humanoids/371319)).

### Bant genişliği küçültme vakası: Astro Force (60 kat)

Bu konu 2021 tarihli, ama NPC ve konvoy gibi çok sayıda birimi olan bir askeri RP'ye en çok benzeyen örnek: bir RTS'te her birim için sunucuda bir parça saniyede \~60 kez CFrame ile hareket ettiriliyordu ve yazar bunu "muazzam bant genişliği" olarak anlatıyor. Ekip konumları script'te tutup kendi paketini göndererek bant genişliğini "yaklaşık 60 kat" düşürdü (ilk sürümün KB/s değeri yalnızca ekran görüntüsünde, metinde yok). Ölçüm için Shift+F3 kullanıldı; yazar "40-50 KB/s altı mükemmel", Phantom Forces ve Arsenal için ise 50-80 KB/s diyor ([DevForum, 3 Mayıs 2021](https://devforum.roblox.com/t/how-we-reduced-bandwidth-usage-by-60x-in-astro-force-roblox-rts/1202300)).

| Adım | Ne yapıldı | Yazarın bildirdiği etki |
| --- | --- | --- |
| 1 | Sunucu parçalarını kaldırıp konumları script'te tut, paketi elle gönder, özel çarpışma sistemi yaz | Toplam \~60 kat azalma (CPU da çok düştü) |
| 2 | Güncellemeyi saniyede 60'tan 10'a indir, client'ta doğrusal interpolasyon yap | Bant genişliği birincil kazanç |
| 3 | Y konumunu yükseklik haritasından client'ta hesapla (raycast'ten \~10 kat hızlı), yönelimi tek eksene indir | 6 sayı → 3 sayı, \~%50 |
| 4 | Yalnızca değişen birimleri gönder | Her 10 Hz turunda yalnızca işaretli birimler |
| 5 | Konum ve yönelimi çarpıp kesip `Vector2int16` olarak gönder | \~%70 azalma; 100 hareketli birimde 35 → 10 KB/s; doğruluk \~0,2 stud ve 0,01 radyan; geçerli aralık \~\[-6553, 6553) stud |
| 6 | Bit paketleme: 11 bit birim hash (2048 birim), 7 bit yönelim (\~2,8°), 6 bit X/Z (8x8 stud hücre, 0,125 stud) | Güncelleme 64 bit yerine 32 bit; "bir %50 daha" (ölçülmüş KB/s yok) |

**Aynı konunun pratik kuralları:** daha seyrek gönder ve client'ta interpole et; yalnızca değişenleri gönder; client'ın hesaplayabildiğini gönderme; doğruluk izin veriyorsa sayıyı küçük tamsayıya sıkıştır. Yazar bu yöntemlerin okunabilirliği düşürdüğünü ve sabit bir koordinat aralığına bağlı olduğunu da söylüyor. Aynı konuya yazılmış bir cevap, bir kart oyununda (RoKarts) gönderimin 60 KB/s'den 3 KB/s'ye, oyuncu başına alımın \~8 KB/s'ye indiğini ve kare başına en fazla 4 kartı mesafeye göre önceliklendirdiğini anlatıyor; bu bir okuyucu iddiası, yazar doğrulamadı.

### Fizik replikasyonu (IPR), araçlar ve network ownership

Araç ağırlıklı bir askeri RP için 2026'nın en önemli gelişmesi `Workspace.ImprovedPhysicsReplication` (IPR). Roblox personeli bunu "eventual consistency" sağlayan bir arka uç değişikliği olarak anlatıyor: bir parça uykuya dalmadan önce son güncelleme tüm client'lara mutlaka ulaşır; önceki sistemde son paket kaybolursa parça bir client'ta yanlış yerde duruyordu. Personelin ilk açıklaması "creator'lar için bir şey değişmesini beklemiyoruz" diyordu ve bant genişliği sınırlarının aynı kaldığını söylüyordu; etkinleşince fizik ağ istatistiklerinin 0 KB/s'ye düşeceği, yerine Instance State Replication istatistiklerine bakılması gerektiği belirtildi ([rollout](https://devforum.roblox.com/t/heads-up-upcoming-rollout-of-improved-physics-replication/4618365), [güncelleme konusu](https://devforum.roblox.com/t/upcoming-improvements-to-physics-replication/4675512)).

&#91;embedded content: IPR rollout takvimi · Roblox personeli, Mayıs-Aralık 2026\]

Pratikte ise sorunlar bildirildi. Armored Patrol geliştiricisi 19 Temmuz 2026'da, 14 oyunculu sunucularda (oyuncu başına 2 araç) uzaktaki oyuncuların yaklaşık bir saniye donup ışınlandığını bildirdi. IPR kapatılınca oyuncu ışınlanması durdu ama bu sefer araçlar ışınlandı; adaptive physics stepping sunucu CPU'sunu "çok" düşürdü ama sorunu çözmedi. Roblox personeli 24 Temmuz'da "tüm sorunları düzeltiyoruz" dedi ve repro dosyası istedi ([DevForum](https://devforum.roblox.com/t/players-freezingteleporting-when-walking-at-a-far-distance/4745256)). Diğer raporlar: top oyunlarında sahiplik değişiminde titreme, rastgele anti-cheat tetiklenmesi (10 Temmuz) ve bir kullanıcıdan "fizik takılıyor, sunucu yanıt vermiyor" (29 Temmuz). 14 Ağustos'ta sahiplik sorunu için bir düzeltme yayınlandı ve bir geliştirici "çok daha iyi" dedi.

**Bu oyun için yapılacak (benim değerlendirmem):** 11 Ocak'tan önce, araçların ve kalabalık oyuncu gruplarının olduğu bir sunucuda IPR'yi `Enabled` ve `Disabled` ile karşılaştır; sorun bulursan Roblox'a repro ile bildir. `Workspace.SignalBehavior = Deferred` bir kullanıcı grubunda kısmi rahatlama, başka bir oyunda ise animasyonların görünmemesine yol açtı; denemeden açma.

**Araç ağ kalıpları:**

| Kalıp | Ne zaman | Dikkat |
| --- | --- | --- |
| Sürücüyü network owner yap: `VehicleSeat` doluyken `SetNetworkOwner(player)`, boşaltınca `SetNetworkOwnershipAuto()` | Sürüş yanıtı önemliyse | Yolcu önce oturursa sahiplik yolcuya geçer ve sürücü "birkaç ağ döngüsü" bekler. Roblox client fiziğini doğrulayamaz; araç üzerindeki gevşek parçaları da aynı sürücüye ver ([resmi doküman](https://create.roblox.com/docs/en-us/physics/network-ownership)) |
| Sürücü sahipliği ve sunucu doğrulaması: hız ve konum kontrolü | Hile riskine karşı | `Touched` olayları da sahipliği izler; client sahip olduğu parçada olayı sunucunun görmediği bir temas için tetikleyebilir. 2020-2021 konuları da aynı yönde: sürücü owner, ek olarak sunucu kontrolü |
| Sunucuda tut: `SetNetworkOwner(nil)` | Gameplay açısından kritik objeler | Resmi doküman "temkinli" kullanılmasını söylüyor, titrek fizik yapabilir; bir forum yanıtı A-Chassis'te yeterince iyi çalışmadığını söylüyor |
| Boştaki aracı sabitle (anchor) veya uyutma | Kullanılmayan araçların süspansiyon yükü | Yük sunucuda kalır (önceki bölüm) |
| Büyük assembly'e oyuncu teması: sıfır kuvvetli `LinearVelocity` | \~10.000 parçalık gemi oyuncuya değince client FPS düştü; `LinearVelocity` (maks kuvvet 1) FPS'i "neredeyse iki katına" çıkardı | Roblox mühendisi (Şubat 2025): client temasında assembly "buffer zone"a girer ve client de simüle eder; belirli constraint'ler client simülasyonunu önler. Bu dokümanda yok, geçici çözüm ([konu](https://devforum.roblox.com/t/strange-physics-sleep-behaviour-causing-lag-involving-linearvelocity/3343719)) |
| Taret dönüşü için karede remote kullanma | Zırhlı araç, gemi taretleri | Yukarıdaki 100 bin ms vakası; açı yalnızca hedef değişince güncelle |

**Server Authority durumu.** Roblox personeli Studio beta'yı 9 Aralık 2025'te yayınladı: sunucu ana simülasyonu çalıştırır, client'lar girdi gönderir ve birkaç kare ileriyi tahmin eder, yanlış tahminde geri sarıp yeniden simüle eder. Gereksinimler: `NextGenerationReplication`, `UseFixedSimulation`, `StreamingEnabled`, `PlayerScriptsUseInputActionSystem` açık, `SignalBehavior = Deferred`, sonra `AuthorityMode = Server`. Bilinen sınırlar: Seat ve VehicleSeat mantığı "hâlâ client-authoritative remote'lar kullanıyor", tool'lar welding ile, ProximityPrompt ve ClickDetector yalnızca client-authoritative; Roblox "daha yüksek sunucu maliyeti" bekleyin diyor. Konu, 2026'nın başında genel çıkışı hedeflediklerini söylüyor; ben genel çıkışın gerçekleşip gerçekleşmediğini doğrulamadım ([DevForum](https://devforum.roblox.com/t/studio-beta-build-fair-responsive-games-with-server-authority/4139157)). Araç ağırlıklı bir askeri RP'de bu sınırlar, önceki bölümdeki "neden ilk adım yapmadım" değerlendirmesini güçlendiriyor.

### Ağ kütüphaneleri: karşılaştırmalara ne kadar güvenilir?

Blink, Zap, ByteNet, Packet, Jolt ve QuickNet gibi kütüphaneler veriyi buffer'a çevirerek bant genişliğini küçültür. DevForum'daki karşılaştırmaların çoğu kütüphane yazarlarının kendi testi ve yöntemleri birbirinden farklı; bu yüzden aşağıdaki tabloyu "kim ölçtü" sütunuyla birlikte oku.

| Kaynak | İddia veya sonuç | Kim ölçtü | Güvenilirlik notu |
| --- | --- | --- | --- |
| [Blink konusu](https://devforum.roblox.com/t/blink-an-idl-compiler-written-in-luau-for-roblox-buffer-networking-0185/2959671) | "Roblox'tan 1,6-3,7 kat hızlı", "1000 kat daha az bant genişliği" | Blink yazarı | Yazar, Kbps ölçümünün "gerçeğe istediğim kadar yakın olmadığını" söylüyor; hızlı çalışan kod daha çok paket gönderdiği için Kbps yükseliyor |
| [QuickNet benchmark](https://breadboardengineer1234.github.io/QuickNet/benchmarks) | Saniyede 1.000 olayın 10 sn gönderildiği doygunluk testinde (100 varlık): QuickNet 34,45 FPS, Blink 24,94, Zap 24,49, ByteNet 12,51 | QuickNet yazarı | Studio'da, donanım ve sürüm bilgisi yok; gerçek oyun yükü değil, aşırı yük testi |
| [Packet konusu, 4 Nisan 2025](https://devforum.roblox.com/t/packet-networking-library/3573907?page=5) | "Blink ve Zap kazanıyor, Blink biraz daha iyi gibi"; Packet, ByteNet ve NetRay'in önünde; NetRay her testte başarısız | Eternity\_Devs (forum kullanıcısı) | Bağımsıza en yakın kaynak; yazar farklı sonuçlar çıkabileceğini ve ByteNet 0.4.3'ün güncel olmadığını belirtti |
| Aynı konu, 5 Nisan 2025 | Temel tiplerde hepsi aynı: boolean dizisi için \~5 KB/s, sayılı struct dizisi için \~32 KB/s; en düşük CPU Blink'te | Packet yazarı | Sayılar görsel olarak paylaşılmış; metinden okunamadı |

**Öğrenilen üç şey:**

- **Bu testlerde Elitriare'in ByteNet Max'i yok.** Benchmark'lar ffrostfall'un ByteNet'ini (0.4.3 ve 1.0.0) ölçüyor; ByteNet Max ayrı bir proje. Bu raporun kullandığı kütüphane için yukarıdaki sıralamalardan sonuç çıkarma.
- **Buffer içeriği ölçümü etkiliyor.** Packet konusunda bir kullanıcı, tekrarlayan veya sıfır değerler gönderildiğinde \~8 KB/s, rastgele ve tam aralıklı değerlerde \~21 KB/s ölçtü ve benchmark'ın rastgele veriyle yapılması gerektiğini söyledi; neden doğrulanmadı. Başka bir kullanıcı `Vector3` bileşenleri 256'ya ulaşınca bant genişliği sivrilmesi gördü ve aynı sivrilme ByteNet'te de oluştu; yani sorun tek bir kütüphaneden değil, Roblox'un buffer işleyişinden gelebilir.
- **Fark en çok sık gönderimde görünür.** Arama özetinde bir ByteNet yanıtı, remote'ları çok sık ateşlemiyorsan bu kütüphanelerin çok şey kazandırmayacağını söylüyor; ben sayfayı açmadım. Bu yüzden önce paketlerin ne sıklıkta ve ne büyüklükte gittiğini düzeltmek (yukarıdaki NPC ve taret vakaları), kütüphane değiştirmekten önce gelir (benim değerlendirmem).

Güvenlik tarafında Packet konusunda bir kullanıcı, çoğu buffer kütüphanesinde buffer boyutu doğrulaması (büyük buffer ile sunucuyu çökertme) olmadığını iddia etti; bu doğrulanmamış bir kullanıcı iddiasıdır. ByteNet Max'in kendi dokümanları `MAX_BUFFER_SIZE` sınırı olduğunu söylüyor (yukarıdaki ByteNet Max bölümüne bak).

### Bütçe, culling ve bölge tabanlı aktivasyon

Roblox personelinden MrChickenRocket'in 20 Ağustos 2024 tarihli konuk makalesi, bir pet simülatöründe ölçülmüş bütçeler veriyor. Bunlar "2024 ortası" değerleri ve hızlı, parçalara ayrılmış bir oyun için seçilmiş; arazi ve ayrıntılı mesh'li bir askeri harita için kendi bütçeni çıkarmalısın (benim değerlendirmem). Bir yanıt da bütçenin hızlı monetizasyon oyunlarına göre olduğunu söyledi ([DevForum](https://devforum.roblox.com/t/3127146)).

| Ölçüt | Önerilen üst sınır | Not |
| --- | --- | --- |
| Sahne üçgeni | 500.000 | Draw: CTRL+F2'de okunur |
| Draw call | 500 | CPU ve GPU ms'den hangisi yüksekse darboğaz odur |
| Client memory | < 1,3 GB | 2 GB telefonları desteklemek için |
| Ağ alımı | < 50 KB/s | 40 KB/s üzerinde kısıtlama başlar |
| Hareketli fizik objesi | 0,4-0,9 KB/s (tanesi) | Yaklaşık 40-60 hareketli assembly bütçeye sığar |

**Makaledeki teknikler ve rakamlar:**

- **Mesh yeniden kullanımı ve baking:** bir kasaba evi "12 draw call ve 100 instance'tan 6 draw call ve 6 mesh instance'a" indi; ağaçlar dört mesh olsa da toplam 2 draw call.
- **Önceden hesaplanmış görünürlük:** \~100x100 stud bölgeler, her birinin 5-8 görünür komşusu vardır; oyuncu bölge değiştirince bölgeler client'ta `Parent = nil` ile gizlenir. Aynı anda çok sayıda parent değiştirmek CPU maliyetlidir.
- **Mesafe culling:** \~250 detay objesi 300 stud ötesinde gizlenir, kare başına en fazla 50 kontrol, kamera hızına göre.
- **Mekansal hash:** madeni paralarda 10 stud hücre ve oyuncunun çevresindeki 9 hücre (bu kısım makalenin özetinden, tam metni değil).
- Bir yanıt, yarı saydam parçaların decal veya texture ile birlikte batch olmadığını ve kaldırılmalarının 100'den fazla draw call azalttığını yazdı; bu bir kullanıcı raporu.

**Bölge tabanlı aktivasyon.** 1.000'den fazla düşmanı olan bir RPG'de geliştirici 50-100 aktif varlığa inmek istedi. Önerilen yapı "interest management": harita kare bölgelere bölünür, her NPC'nin bölgesi sınır geçince güncellenir, her oyuncunun bölgesi yalnızca bölge değişince kontrol edilir; oyuncunun bölgesi ve 3x3 komşusu aktif, geri kalanı beklemede olur (AI ve pathfinding durur). Başka bir yanıt spawn tetikleyicileri ve object pooling önerdi. Geliştirici 14 Mart 2026'da bölge ızgarasının çalıştığını yazdı ([DevForum](https://devforum.roblox.com/t/whats-the-best-approach-to-check-which-enemies-ai-should-be-put-on-standby-when-not-near-players-optimization-for-rpgs/4464612)).

&#91;embedded content: bölge tabanlı aktivasyon · Dfzoz konusu, Mart 2026\]

**Swarm modülü (mekansal hash ile en yakın düşman).** imagineerrx'in Mart 2024 konusu, birimleri 5 stud'luk hücrelere koyup arama yapınca bir örnekte 13 kontrolün 3'e indiğini ("%77") gösteriyor; bu tek bir örnek, benchmark değil. Konudaki kodu okurken ben şunları fark ettim (konuda tartışılmıyor, benim okumam): `deleteUnitFromCell`'de `indexToDelete` `local` değil, `RenderStepped` yalnızca client'ta çalışır ve ilk dolu halkada durmak köşe hücrelerindeki daha yakın bir birimi kaçırabilir. Kullanmadan önce bunları düzelt ([DevForum](https://devforum.roblox.com/t/optimizing-unit-targeting-in-roblox-with-a-swarm-module/2873098)).

**StreamingEnabled bedavaya gelmez:**

| Rapor | Rakam | Not |
| --- | --- | --- |
| Sunucu verimi düştü | \~10.000x10.000 haritalı bir tycoon'da compute efficiency streaming ve arazi sonrası %100-130'dan %20-40'a indi (26 Eylül 2024) | Neden doğrulanmadı; collision fidelity çoğunlukla Hull yapılınca sunucu bellek ortalaması 1.700 MB altına indi, client \~2.000 MB kaldı ([konu](https://devforum.roblox.com/t/does-streamingenabled-make-server-performance-worse/3173053)) |
| Düşük RAM'li cihazda çökme | 2 GB cihazda Roblox'a yalnızca \~800 MB kullanılıyor; stream-in, unload'u geçince client çöküyor (14 Aralık 2024) | Roblox personeli 13 Kasım 2025'te "düşük RAM senaryolarında bellek yönetiminde çok iyileştirme yaptık" dedi ve sorunun sürdüğünü sordu; raporu açanın cevabı yok ([konu](https://devforum.roblox.com/t/streaming-enabled-can-run-over-memory-management-to-crash-client/3305729)) |

Sonuç: streaming önerisi (ilk raporun harita bölümü) geçerli, ama sunucu CPU'sunu ve client belleğini her iki tarafıyla da ölç.

### Memory sızıntısı teşhisi: DevForum'dan öğrenilenler

Bu konuda DevForum'da kesin bir tarif bulamadım; açılan konular çoğunlukla cevapsız veya genel tavsiye. Aşağıdaki akış, bu konuların birleştirilmiş hali; önceki rapordaki Memory sekmesi ve Luau Heap adımlarının üzerine ekleniyor.

&#91;embedded content: sızıntı teşhisi karar akışı · DevForum 2018, 2021, 2024\]

| Belirti | Muhtemel yer | Kaynak |
| --- | --- | --- |
| Lag, oyuncu reset atınca düzeliyor | Client | Headless, 2018 ([konu](https://devforum.roblox.com/t/symptoms-of-a-memorydata-leak/161086)) |
| Sunucu zamanla yavaşlar, tüm oyuncuların pingi yükselir | Sunucu veri sızıntısı | Fm\_Trick, 2018 |
| Client FPS düşüşleri zamanla artar; Untracked ve Place bellekleri yükselir | Client | Fm\_Trick, 2018 |
| Sunucu belleği 6,2 GB'a yükseldi; büyüme 30+ dakikada görünüyor | Kod kaynaklı sızıntı (kesin neden bulunamadı) | 25 Ağustos 2021 ([konu](https://devforum.roblox.com/t/how-do-i-spot-and-avoid-memory-leak/1437729)); önerilen yöntem: sistemleri tek tek kapat |
| `UntrackedMemory` tırmanıyor, `PlaceScriptMemory` az | Belirsiz | 11 Temmuz 2024 konusu cevapsız kaldı; `debug.setmemorycategory` hatası yalnızca bir alt küme script'te uygulanıyor ([konu](https://devforum.roblox.com/t/how-can-i-decipher-what-makes-untrackedmemory-go-up-indefinitely/3064103)) |

Roblox'un 29 Ağustos 2020 tarihli haber yazısı ("Tracking Memory Leaks") oyun script'leriyle ilgili değil; Roblox'un kendi sunucu filosundaki Linux çekirdeği (cgroup birikimi) sızıntısını anlatıyor ([Roblox](https://about.roblox.com/newsroom/2020/08/improving-server-resource-usage-tracking-memory-leaks)). Bu yüzden oyun belleği için kullanılacak bir yöntem içermiyor. Resmi bellek dokümanının arama özeti, sunucu başına \~6 GB bellek bulunduğunu ve aşıldığında sunucunun çöktüğünü, çökme analitiklerini place sürümüne göre filtreleyerek sızıntıyı yereleştirebileceğini söylüyor; ben o sayfanın tamamını yeniden açmadım.

### Bu oyun için uygulama planı

Aşağıdaki sıralama ve öncelikler **benim değerlendirmem**; kaynaklar bir sıra vermiyor. Öncelik ve çaba hücrelerini açılan menüden kendi oyununa göre değiştirebilirsin. NPC sayısını, araç sayısını ve gerçek sunucu boşını bilmediğim için 5. ve 6. satırı ölçüm sonuçlarına göre yeniden sırala.

| # | İş | Neden (bu dokümandaki kanıt) | Öncelik | Çaba |
| --- | --- | --- | --- | --- |
| 1 | Ölç: Shift+F3 ile alım ve gönderim KB/s, F9 Server Memory, Script Profiler; sunucuyu 1-2 saat açık bırak | Tüm rakamlar başkalarının oyunundan; Roblox personeli bütçesi < 50 KB/s | Yüksek | Küçük |
| 2 | Karede çalışan remote ve `FireAllClients` döngülerini ara (taret, araç, HUD) | Taret vakası: 100 bin ms üstü ping, çözüm tek satır | Yüksek | Küçük |
| 3 | `Workspace.ImprovedPhysicsReplication`'ı kalabalık araç sunucusunda `Enabled` ve `Disabled` ile karşılaştır | Roblox opt-out'u 11 Ocak'ta kaldırmayı planlıyor; Armored Patrol raporu | Yüksek | Küçük |
| 4 | Araç: sürücüyü network owner yap, sunucuda hız ve konum doğrula, boştaki aracı sabitle | Resmi doküman; süspansiyon sunucu yükü | Yüksek | Orta |
| 5 | NPC: Humanoid'siz mantık, düşünme ve replikasyon hızını ayır, mesafe ve bölge aktivasyonu | 500 NPC'de \~160 KB/s ile \~25 KB/s farkı (farklı testler) | Orta | Büyük |
| 6 | Chrono pilotu: yalnızca sunucu NPC'leri; ragdoll, Seat ve araç ayrı test; kodu önce incele | Oyuncular client-authoritative, v2 Nisan 2026'da deneysel bitti, doküman zayıf | Düşük | Orta |
| 7 | Replikasyon paketlerini küçült: `Vector3int16`, `int16` açı, yalnızca değişenler (ByteNet Max zaten var) | Astro Force 35 → 10 KB/s; Downrest CFrame \~20 → \~4-6 bayt | Orta | Orta |
| 8 | Bütçe belirle: draw call, üçgen, client memory < 1,3 GB; telefonda test et | Roblox personeli makalesi; 2 GB cihazda \~800 MB kullanılabilir | Orta | Orta |
| 9 | Sızıntı avi: connection ve oyuncu tabloları, Luau Heap snapshot, karar akışı | Sunucu 6 GB civarında çökebilir (doküman özeti); ilk raporun Maid örneği hazır | Orta | Küçük |
| 10 | Server Authority'yi izle; Seat, Tool, ProximityPrompt hâlâ client-authoritative | Genel çıkış durumunu doğrulamadım; sunucu maliyeti artar | Düşük | Büyük |

## Araç, tutuklama ve diğer klasik sistemler için optimizasyon

Araç, tutuklama, kapı, siren, telsiz ve hapishane gibi klasik askeri RP sistemlerinin yükü üç yerden gelir: fizik (araç, kelepçeli oyuncuyu taşımak), oyuncu başına döngüler (mesafe kontrolü, hapis sayacı) ve replikasyon (sunucuda yapılan tween, efekt, ses). Tablodaki yöntemlerin dayanağı Roblox'un [Design for performance](https://create.roblox.com/docs/performance-optimization/design) ve [Improve performance](https://create.roblox.com/docs/performance-optimization/improve) sayfalarıdır; ikisini de açıp okudum (sayfa tarihi 4 Aralık 2026). Sayfalarda yazmayan çıkarımları **benim değerlendirmem** diye işaretledim.

| Sistem | Asıl maliyet | Yöntem | MicroProfiler'da nereye bakılır |
| --- | --- | --- | --- |
| Araç | Assembly başına parça ve constraint sayısı, çarpışma, ağ sahipliği | Dekor parçalarda `CanCollide`, `CanTouch`, `CanQuery` kapalı; mesh'lerde Box veya Hull fidelity; sahipsiz aracı garaja geri al; araç başına ayrı `Heartbeat` yerine tek yönetici döngü (benim değerlendirmem) | `physicsStepped`, `worldStep` |
| Tutuklama, kelepçe | Taşıma yöntemi ve oyuncu başına döngü | Durumu tek attribute'ta tut; assembly birleştirme yerine sınırlı kuvvetli constraint; tek sunucu döngüsü; animasyonu istemci oynatsın | `stepHumanoid`, `stepAnimation`, `ProcessPackets` |
| Hapishane | Her mahkum için ayrı sayaç thread'i, rejoin ile süre kaybı | Süreyi `os.time()` zaman damgası olarak sakla; tek döngü 1 sn aralıkla kontrol etsin | Developer Console: Script |
| Kapı, bariyer | Sunucuda `TweenService`: özellik her karede istemcilere gider | Sunucu yalnızca durumu bir attribute'a yazar; tween istemcide; çarpışma sunucuda tek seferde değişir | `ProcessPackets`, `Allocate Bandwidth and Run Senders` |
| Siren, ışık | Gölge atan ışık sayısı, sunucuda döngüyle yanıp sönme | Yanıp sönmeyi istemci yapsın, sunucu yalnızca `SirenOn` attribute'u yazsın; `Light.Shadows` kapalı; menzil ve açı kısık; uzaktaki araçlarda kapat | `computeLightingPerform`, `ShadowMapSystem` |
| Telsiz | Her mesajda herkese `FireAllClients`, remote spam | Kanal üyeliği tablosu; mesajı yalnızca kanal üyelerine `FireClient`; bas-konuş için sadece durum değişince gönder | `ProcessPackets` |
| Garaj, araç spawn | Pahalı `Clone`, süresiz kalan araçlar | Oyuncu başına araç limiti; AFK ve uzak araç despawn; tek `Clone` + tek `Parent` (benim değerlendirmem) | `updateInvalidatedFastClusters` |
| Tank, helikopter, uçak | Hız, çok constraint, fiziksel mermi | Ağ sahipliği sürücüde; mermi ve füze için raycast; fiziksel mermiyi Sentinel'in "flinging" kuralı yakalayabilir (aşağıdaki SpyCloud bölümüne bak) | `physicsStepped` |
| Medik, ragdoll | Humanoid state değişimi, uzuvların kendi aralarında çarpışması | Kullanılmayan `HumanoidStateType`'ları kapat; ragdoll uzuvlarında no-collision constraint; respawn yerine "yaralı" durumu | `stepHumanoid` |
| Kimlik, ehliyet kontrolü | Her karede UI güncelleme | Olay tabanlı güncelle; `ProximityPrompt`; kapalı UI'da `Enabled = false` | `PreRender` |

Genel kural, Roblox'un yazdığı gibi: mümkünse olay tabanlı yaz, kare başına hesap yapma; 60 FPS'te kare bütçesi 16,67 ms'dir. Sunucuda `TweenService` kullanırsan özellik her karede her istemciye gider ve hem titrer hem trafik üretir ([Improve performance](https://create.roblox.com/docs/performance-optimization/improve)).

### Araç sistemi: kontrol listesi

- **Parça ve constraint bütçesi.** Aracı hareket eden parça sayısı ve constraint sayısı açısından ölç. Hareket etmeyen iç detayı (koltuk, gösterge, kapı kolu) `CanCollide = false`, `CanTouch = false`, `CanQuery = false` yap. Küçük mesh'lerde `CollisionFidelity = Box`. Roblox, bu üç özelliği kapatmanın çarpışma belleğini azalttığını yazıyor.
- **Sahipsiz araç.** Kimse binmeyen aracı belli süre sonra garaja geri al. Anchor etmek de olur ama biniş sırasında `Anchored` ve sahiplik geçişini doğru yönetmek gerekir (benim değerlendirmem).
- **Sürücü girdisi.** Sahiplik sürücüdeyse fizik zaten ona göre replike olur; direksiyon girdisini her karede sunucuya yollama. Remote'u yalnızca olay için kullan: korna, silah, kapı, sirene basma.
- **Hasar.** Araç canını sunucuda tek bir attribute olarak tut ve değişince yaz; duman ve kıvılcım gibi görselleri istemcide üret. Roblox da patlama ve büyü efektleri gibi görsellerin istemcide oluşturulmasını öneriyor.
- **Tekerlek modeli.** Raycast tabanlı süspansiyonla fiziksel tekerlek-constraint arasındaki farkı kendi aracında ölç; hangisinin daha ucuz olduğu araç modeline göre değişir (benim değerlendirmem, ölçüm gerekli).
- **Fizik replikasyonu.** `ImprovedPhysicsReplication` takvimi, ışınlanma regresyonu ve Server Authority durumu için yukarıdaki "Fizik replikasyonu, araçlar ve Server Authority" başlığına bak.

### Tutuklama sistemi: taşıma yöntemleri

Tutuklama sisteminin en pahalı kısmı, kelepçeli oyuncuyu memurla birlikte taşımaktır. Dört yaklaşımı karşılaştırdım; fiziksel sonuçlar benim değerlendirmem, kendi oyununda ölç.

| Yöntem | Nasıl çalışır | Risk | Öneri |
| --- | --- | --- | --- |
| Karakterleri weld veya `RigidConstraint` ile birleştir | İki karakter tek assembly olur | İki oyuncunun fiziği tek ağ sahibine geçer; diğer oyuncuda takılma ve gecikme beklenir; animasyon ve ragdoll çakışmaları | Kaçın |
| Sunucuda her `Heartbeat`'te `CFrame` ata | Sunucu döngüsü tutukluyu memura yapıştırır | Her karede replikasyon, titreme, anti-teleport kontrolleriyle çatışma | Kaçın |
| Sınırlı kuvvetli constraint (`AlignPosition`, `RopeConstraint`) | Her karakter kendi ağ sahibinde kalır; ip gibi çeker | Constraint sayısı küçük; `MaxForce` ve mesafe sınırı gerekir | Önerilen |
| İstemci takibi + sunucu doğrulaması | Tutuklunun istemcisi memura doğru `MoveTo` yapar; sunucu mesafe aşılınca bırakır | En ucuzu; istemci hile yapabilir, o yüzden sunucu mesafe sınırı şart | Basit sistemler için |

Sistemin geri kalanı için şu kurallar yeterli:

1. **Durum makinesi sunucuda.** Free, Cuffed, Escorted, Jailed. Durum tek bir attribute'ta (`DetainState`) durur; istemci animasyonu ve UI'ı `GetAttributeChangedSignal` ile bu attribute'tan sürer.
2. **İsteği doğrula.** Mesafe, memurun yetkisi, hedefin mevcut durumu ve memur başına bekleme süresi. Tutuklunun "kendimi serbest bıraktım" gibi bir isteği hiç kabul edilmez.
3. **Tek döngü.** Oyuncu başına `while true` thread'i açma; Escorted ve Jailed oyuncuları tek döngü 1 sn aralıkla gezsin.
4. **Süre olarak zaman damgası sakla.** `jailUntil = os.time() + saniye`; sayaç tutma. Oyuncu çıkıp girse bile kalan süre doğru hesaplanır (kalıcı saklama için DataStore ya da MemoryStore kullan).
5. **Çıkışta temizle.** `PlayerRemoving` içinde tablo girişlerini sil; yoksa Roblox'un Improve performance sayfasında yazdığı gibi oyuncu başına tablolar sunucuda büyür.

Aşağıdaki örnek bu kuralları uygular. Söz dizimini Studio'da `loadstring` ile denedim; oyun içinde çalıştırıp test etmedim. `canDetain` içindeki `CanDetain` attribute'unu kendi rütbe sisteminle değiştir.

```lua
--!strict
-- DetainService: durum attribute'ta, karar sunucuda, tek döngü
local Players = game:GetService("Players")

local CUFF_RANGE = 8 -- stud: kelepçeleme mesafesi
local LEASH_RANGE = 25 -- stud: escort bu mesafeden sonra biter
local COOLDOWN = 1.5 -- sn: memur başına istek aralığı
local TICK = 1 -- sn: yönetim döngüsü

type Record = { state: string, officer: Player?, releaseAt: number? }
local records: { [Player]: Record } = {}
local lastRequest: { [Player]: number } = {}

local function rootOf(player: Player): BasePart?
	local character = player.Character
	local root = character and character:FindFirstChild("HumanoidRootPart")
	if root and root:IsA("BasePart") then
		return root
	end
	return nil
end

local function distance(a: Player, b: Player): number
	local rootA, rootB = rootOf(a), rootOf(b)
	if not rootA or not rootB then
		return math.huge
	end
	return (rootA.Position - rootB.Position).Magnitude
end

local function setState(target: Player, state: string, officer: Player?, releaseAt: number?)
	if state == "Free" then
		records[target] = nil
	else
		records[target] = { state = state, officer = officer, releaseAt = releaseAt }
	end
	target:SetAttribute("DetainState", state) -- istemci animasyon ve UI bunu okur
end

local function canDetain(officer: Player): boolean
	return officer:GetAttribute("CanDetain") == true -- kendi yetki sistemine bağla
end

local DetainService = {}

function DetainService.cuff(officer: Player, target: Player): boolean
	local now = os.clock()
	if now - (lastRequest[officer] or 0) < COOLDOWN then
		return false
	end
	lastRequest[officer] = now
	if officer == target or records[target] or not canDetain(officer) then
		return false
	end
	if distance(officer, target) > CUFF_RANGE then
		return false
	end
	setState(target, "Cuffed", officer, nil)
	return true
end

function DetainService.escort(officer: Player, target: Player, on: boolean): boolean
	local record = records[target]
	if not record or record.officer ~= officer or record.state == "Jailed" then
		return false
	end
	if on and distance(officer, target) > CUFF_RANGE then
		return false
	end
	setState(target, if on then "Escorted" else "Cuffed", officer, nil)
	return true
end

function DetainService.jail(officer: Player, target: Player, seconds: number): boolean
	local record = records[target]
	if not record or record.officer ~= officer or not canDetain(officer) then
		return false
	end
	setState(target, "Jailed", officer, os.time() + math.clamp(seconds, 30, 1800))
	return true
end

-- Tek döngü: hapis süresi dolanı bırakır, uzaklaşan escort'u çözer
task.spawn(function()
	while true do
		task.wait(TICK)
		local now = os.time()
		for target, record in records do
			if record.state == "Jailed" then
				if record.releaseAt and now >= record.releaseAt then
					setState(target, "Free", nil, nil)
				end
			elseif record.state == "Escorted" and record.officer then
				if distance(record.officer, target) > LEASH_RANGE then
					setState(target, "Cuffed", record.officer, nil)
				end
			end
		end
	end
end)

Players.PlayerRemoving:Connect(function(player: Player)
	records[player] = nil
	lastRequest[player] = nil
	for target, record in records do
		-- memur çıkarsa mahkum Jailed kalır, diğerleri serbest
		if record.officer == player and record.state ~= "Jailed" then
			setState(target, "Free", nil, nil)
		end
	end
end)

return DetainService
```

Bu örnekte hapis durumu yalnızca sunucu belleğinde durur; oyuncu çıkıp girerse kaybolur. Kalıcı hapis için `releaseAt` değerini oyuncu verisine yaz ve girişte oku. SpyCloud'un `PlayerDataService` profili bu iş için uygun bir yerdir. Ancak `normalize` fonksiyonu yalnızca bilinen alanları (version, coins, items, ledger, receipts) kopyalar; `jailUntil` gibi yeni bir alanı hem `Profile` tipine hem `normalize`'a eklemen gerekir, yoksa kaydedilmez (aşağıdaki SpyCloud bölümüne bak).

**Kaynaklar:** [Design for performance](https://create.roblox.com/docs/performance-optimization/design), [Improve performance](https://create.roblox.com/docs/performance-optimization/improve).

## SpyCloud incelemesi (Studio'dan)

SpyCloud (kodun içinde adı DeerLabs) `ServerScriptService.SpyCloud` altında tek bir Actor olarak duruyor: 164 alt öğe, 4 katman. Sunucu tarayıcısı, matchmaker ve teleport, şifreli paket katmanı, flood koruması, yük izleyicisi (Sentinel) ve telemetri tek pakette. 7 Aralık 2026'da Studio'da (Cloud Labs yeri) kodu okudum ve Edit modunda ölçüm çalıştırdım; yerde hiçbir şeyi değiştirmedim. Ölçümler tek çalıştırmadır ve canlı sunucuda değil Studio'da alındı. Bulgular koddan çıkarıldı, oyunda denenmedi.

| Katman | Ne yapıyor | Boyut (kaynak kodu) |
| --- | --- | --- |
| Bootstrap | Paketi `ReplicatedStorage.DeerLabsRuntime` altına kopyalar; her oyuncunun PlayerGui'sine istemci paketini yerleştirir; ikinci bir kurulum bulursa hata verir | tek script |
| Cloud | Sunucu kaydı (MemoryStore), matchmaker, teleport, tahliye, arkadaşın sunucusuna katılma | Server klasörü: 42 öğe, 199 KB |
| Network | `ByteNetMax` üstünde tek `Frame` paketi; her çerçeve AES-CTR-256 ile şifrelenir, HMAC-SHA256 ile doğrulanır | Shared klasörü: 63 öğe, 98 KB (ByteNetMax 56 KB) |
| Security | `RateLimiter` (token bucket), `FloodGuard`, `Sentinel`, `CloseLog` | Server içinde |
| Services | `PlayerDataService` (DataStore, kilitli oturum), `EconomyService`, `CombatService` | Server içinde |
| PerfKit | İstemci ve sunucu telemetrisi; 60 sn'de bir toplu gönderim | Shared ve Server içinde |
| İstemci | Sunucu listesi arayüzü, yükleme ekranı, ikon kütüphaneleri | Client klasörü: 50 öğe, 377 KB (Lucide ikonları 144 KB) |

&#91;embedded content: Sentinel basamakları · kaynak: SpyCloud Sentinel kodu, Studio'da okundu, 7 Aralık 2026\]

Sentinel yalnızca sunucunun kendi sağlığına bakar, remote'lara dokunmaz. Basamaklar, her sinyalin kendi taban değerine göre ölçülmesiyle ve yükselmek için bekleme süresiyle yumuşatılmış: bir anlık takılma hiçbir şeyi değiştirmez.

### Ölçümler

| Ne ölçtüm | Sonuç | Anlamı |
| --- | --- | --- |
| Şifreleme: bir paketi mühürle ve aç | 30 bayt: 10 µs; 64 bayt: 14 µs; 200 bayt: 32 µs; 700 bayt: 103 µs | Şifreleme darboğaz değil. Oturum sınırı 48 paket/sn olduğundan en kötü durum oyuncu başına yaklaşık 0,7 ms/sn (48 × 14 µs) |
| Sentinel taraması: 440 alt öğeli karakter, saniyede bir | 51 µs/oyuncu | 100 oyuncuda yaklaşık 5 ms/sn; tek başına sorun değil. Fizik taraması (`GetPartBoundsInRadius`) ölçülmedi |
| `FloodGuard.weigh`: küçük bir tablo | 0,86 µs | `GuardAllRemotes` açılsa bile mesaj başına maliyet ihmal edilebilir |
| MemoryStore (hesap, ölçüm değil) | Arkadaş varlığı yenilemesi 10 sn'de bir, oyuncu başına `UpdateAsync` (en az 2 birim): dakikada yaklaşık 12 birim/oyuncu | Kota 1000 + 120 × eşzamanlı oyuncu birim/dk; yenileme bunun yaklaşık %10'u. Büyürken izle ([kota](https://create.roblox.com/docs/cloud-services/memory-stores)) |

### Bulgular ve öneriler

Öncelik kolonunu sen değiştirebilirsin; sıralamayı koddan çıkardığım etkiye göre yaptım.

| Öncelik | Bulgu | Neden önemli | Öneri |
| --- | --- | --- | --- |
| Yüksek | Sentinel'in "flinging" kuralı oyuncunun sahip olduğu, saniyede 400 studdan hızlı ve çapasız assembly'lerden 3 tane bulursa sunucu bunların ağ sahipliğini alır (`FLING_SPEED`, `FLUNG_LIMIT`) | Hızlı füze, roket ve fiziksel mermi bu eşiği aşabilir. Kural yalnızca sunucu en az Congested iken çalışır; yani yük varken meşru bir oyuncunun mermisi donabilir | `inspect` içindeki assembly koşuluna `and not assembly:HasTag("SentinelIgnore")` ekle; araç ve mermi kök parçasına bu tag'i ver |
| Yüksek | `GuardAllRemotes = false`: oyunun kendi remote'ları (araç, tutuklama, telsiz) `FloodGuard`'ın dışında | Bu remote'lardan gelen spam korumasız kalır; paket yalnızca kendi ağ katmanını korur | SpyCloud Actor'ünde `GuardAllRemotes` attribute'unu `true` yap ve kendi handler'larının başında `if player:GetAttribute("SpyCloudMuted") then return end` yaz |
| Orta | `CombatHandler` her atışa, başarılı olsa bile, şifreli bir `ActionResponse` yolluyor | Atış başına iki paket: bir istek, bir yanıt. Otomatik silahta yük ikiye katlanır | Yanıtı yalnızca hata kodunda gönder; başarıda sessiz kal |
| Orta | Combat bucket'ı 20 kapasite, 20/sn dolum; oturum sınırı 48 paket/sn ve 8 KB/sn | Sürekli atış tavanı yaklaşık 1200 atış/dk; reload da aynı bucket'tan yer. Minigun gibi daha hızlı silahlar kısıtlanır | Silah tablosundaki `RoundsPerMinute` değerlerini bu tavana göre seç ya da `config.RateLimits.Combat` değerini artır |
| Orta | `CombatService.states[player][tool]` Tool anahtarlı; silah yok olunca kayıt oyuncu çıkana kadar kalır | Her ölümde yeni silah örnekleri eklenir; uzun oturumda tablo büyür (Roblox buna karşı uyarıyor, [Improve performance](https://create.roblox.com/docs/performance-optimization/improve)) | Tabloyu zayıf anahtarlı yap (`__mode = "k"`) ya da `tool.Destroying` olayında sil |
| Orta | Sentinel sabitleri genel oyuna göre: karakterde 800 alt öğe, saniyede 600 eklenen öğe, 1500 stud/sn hız, 150 sahip olunan assembly | Çok silahlı, zırhlı askerler ve araç sürücüleri bu sınırlara yaklaşabilir; Saturated'da skor 15'e çıkarsa karakter silinir (karantina) | Askeri karakterlerin gerçek değerlerini `Sentinel._watches()` ile ölç, sonra `tuning` seçeneğiyle sınırları ayarla |
| Düşük | İstemci paketi her PlayerGui'ye klonlanıyor; kaynak 377 KB, bunun 144 KB'ı `Lucide.Icons` | Her oyuncunun belleğine ve katılma süresine eklenir. İstemci belleğine etkisini ölçmedim | Kullanılan ikonları küçük bir tabloya çıkar; sunucu listesi arayüzünü ilk açılışta yükle. Önce `PlaceScriptMemory` ile bak |
| Düşük | `CloseLog` her sunucu için bir DataStore anahtarı (`<unix>_<jobId>`) açıyor ve silmiyor | Anahtarlar zamanla birikir; dakikada bir `SetAsync` yazılıyor | Yalnızca kapanış kaydını sakla ya da eski anahtarları süreli temizle |
| Düşük | PerfKit istemci örnekleme oranı 1 ve `ReplicatedStorage.SpyCloudSettings` yok | Dolu sunucuda her oyuncu rapor yollar; en az 20 sn aralıkla kabul edilir | `PerfKitSampleRate` değerini 0,25 yap (ayar `SpyCloudSettings` içinde) |

İlk iki satır askeri RP için en önemlileri. Birincisi oyunun doğruluğunu (mermi donması), ikincisi korumayı etkiliyor; ikisi de tek satırlık bir değişiklikle kapanır. Satır 4 için not: şu an `ItemDefinitions.Weapons` tablosu boş, yani `CombatService.fire` her zaman "Silah yok" döner; silah eklenince `Tool`'a `DeerLabsWeapon` attribute'u gerekir.

### İyi yapılmış olanlar

- `FloodGuard` varsayılanda kimseyi atmaz; fazla gönderen oyuncuyu susturur ve `SpyCloudMuted` attribute'u koyar. Sunucu takılırsa en ağır göndereni susturur.
- `Sentinel` sabit eşik yerine sunucunun kendi öğrendiği taban değerlere bakıyor; ilk 60 sn öğrenme süresi var ve her önlem otomatik geri alınıyor.
- `PlayerDataService` kilitli oturum, yeniden deneme ve `BindToClose` ile kaydediyor; `CloseLog` sunucunun neden kapandığını bellek etiketleriyle birlikte yazıyor.

### Askeri RP sistemlerini SpyCloud'a bağlarken

- Yüksek sıklıktaki veriyi (araç durumu, NPC konumu) SpyCloud'un `Frame` paketine koyma. Oturum başına 48 paket/sn ve 8 KB/sn sınırı, istemciden sunucuya paket başına 768 bayt sınırı var; paket sunucu listesi, ekonomi ve savaş gibi seyrek işlemler için tasarlanmış.
- Kalıcı hapis süresi için `jailUntil` alanını `Profile` tipine ve `normalize` fonksiyonuna ekle; `normalize` bilinmeyen alanları atıyor.
- `PerfKit.observe` yalnızca `Contract` içindeki izinli isimleri kabul ediyor; araç ya da tutuklama ölçümü için `Contract`'a ad eklemen gerekir (`Contract`'ı ayrıca okumadım).

## Örnek script'ler

Aşağıdaki sekiz örnek, yukarıdaki sorunların her biri için çalışır bir başlangıç noktası verir. Sözdizimi kontrolünden geçti ve Scheduler, Maid, Pool ile hizaçılma mantığı Roblox API'si olmadan stub'larla test edildi (19 kontrolün hepsi geçti). `game`, `workspace`, `RaycastParams` gibi Roblox API'leri bu ortamda çalıştırılamadı; bunları Studio'da kendin dene. Yollar (ReplicatedStorage.Modules vb.) örnektir, kendi klasör yapına göre değiştir.

### 1. Merkezi döngü: tek Heartbeat, çok görev

Her sistem kendi `Heartbeat` veya `while true` döngüsünü açmak yerine bu modülle görev kaydeder. Görevler kendi aralığında çalışır, bir görev hata verirse diğerleri etkilenmez ve her görev MicroProfiler'da kendi etiketiyle görünür.

```lua
-- ReplicatedStorage/Modules/Scheduler (ModuleScript)
-- Tüm sistemler tek bir Heartbeat bağlantısını paylaşır.
-- Her görev kendi aralığında (interval, saniye) çalışır.
local RunService = game:GetService("RunService")

local Scheduler = {}
local tasks = {} -- [isim] = { interval, elapsed, callback }
local connection

local function step(dt)
	for name, t in pairs(tasks) do
		t.elapsed = t.elapsed + dt
		if t.elapsed >= t.interval then
			local passed = t.elapsed
			t.elapsed = 0
			debug.profilebegin("Sched_" .. name) -- MicroProfiler'da görünür
			local ok, err = pcall(t.callback, passed)
			debug.profileend()
			if not ok then
				warn(("[Scheduler] %s hata verdi: %s"):format(name, tostring(err)))
			end
		end
	end
end

-- Not: Bir görevin callback'i içinden YENİ görev ekleme (pairs sırasında tabloya yeni anahtar eklemek güvenli değildir).
function Scheduler.add(name, interval, callback)
	tasks[name] = { interval = interval, elapsed = 0, callback = callback }
	if not connection then
		connection = RunService.Heartbeat:Connect(step)
	end
end

function Scheduler.remove(name)
	tasks[name] = nil
	if next(tasks) == nil and connection then
		connection:Disconnect()
		connection = nil
	end
end

return Scheduler
```

Kullanım örneği: `Scheduler.add("AracKontrol", 0.5, function(dt) ... end)` araç kontrolünü saniyede 2 kez, `Scheduler.add("HudGuncelle", 0.1, ...)` HUD güncellemesini saniyede 10 kez çalıştırır. Kamera gibi her karede çalışması gereken işler bunun dışında kalır.

### 2. Temizlik: Maid ve oyuncu yaşam döngüsü

Connection, Instance, fonksiyon ve iç içe Maid'leri toplu temizleyen hafif bir sınıf. Hazır kütüphane isteyenler için forumda en çok anılan seçenekler Maid ve Janitor ([DevForum](https://devforum.roblox.com/t/using-janitor-to-combat-memory-leaks/1601710)).

```lua
-- ReplicatedStorage/Modules/Maid (ModuleScript)
-- Connection, Instance, fonksiyon ve başka Maid'leri toplu temizleyen hafif sınıf.
local Maid = {}
Maid.__index = Maid

function Maid.new()
	return setmetatable({ _tasks = {} }, Maid)
end

function Maid:Give(item)
	table.insert(self._tasks, item)
	return item
end

function Maid:Clean()
	local tasks = self._tasks
	self._tasks = {}
	for _, item in ipairs(tasks) do
		local kind = typeof(item)
		if kind == "RBXScriptConnection" then
			item:Disconnect()
		elseif kind == "Instance" then
			item:Destroy()
		elseif kind == "function" then
			item()
		elseif kind == "table" and item.Destroy then
			item:Destroy()
		end
	end
end

Maid.Destroy = Maid.Clean -- iç içe Maid kullanabilmek için

return Maid
```

Oyuncu ve karakter olaylarını tek yerde yönetip oyuncu çıkınca hepsini temizleyen sunucu script'i:

```lua
-- ServerScriptService/PlayerLifecycle (Script)
-- Oyuncu ve karakter bağlantılarını tek yerden yönetir, oyuncu çıkınca hepsini temizler.
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Maid = require(ReplicatedStorage.Modules.Maid)

local playerMaids = {} -- [Player] = Maid

Players.PlayerAdded:Connect(function(player)
	local playerMaid = Maid.new()
	local charMaid = Maid.new()
	playerMaids[player] = playerMaid
	playerMaid:Give(charMaid)

	local function setupCharacter(character)
		charMaid:Clean() -- önceki karakterin bağlantılarını temizle
		local humanoid = character:WaitForChild("Humanoid")
		charMaid:Give(humanoid.Died:Connect(function()
			-- ölüm mantığı (ör. envanteri sıfırla, sayacı güncelle)
		end))
	end

	playerMaid:Give(player.CharacterAdded:Connect(setupCharacter))
	if player.Character then
		task.spawn(setupCharacter, player.Character)
	end
end)

Players.PlayerRemoving:Connect(function(player)
	local maid = playerMaids[player]
	if maid then
		playerMaids[player] = nil -- tablodan da sil
		maid:Clean()
	end
end)
```

Bununla birlikte Roblox'un önerisini de uygula: `Workspace.PlayerCharacterDestroyBehavior` ayarını aç ya da `CharacterRemoving` ve `PlayerRemoving` içinde `task.defer` ile karakteri ve oyuncuyu elle `Destroy()` et ([Improve performance](https://create.roblox.com/docs/en-us/performance-optimization/improve)).

### 3. Object pool: mermi izi, kıvılcım, hit efekti

Sık kullanılan görsel objeleri oluşturup silmek yerine yeniden kullanır. Sunucuda parent değişimi replike olduğu için bunu client'ta görsel objeler için kullan.

```lua
-- ReplicatedStorage/Modules/Pool (ModuleScript)
-- Mermi izi, kovan, hit efekti gibi sık kullanılan objeleri yeniden kullanır.
-- Client tarafında görsel objeler için kullan; sunucuda parent değişimi replike olur.
local Pool = {}
Pool.__index = Pool

function Pool.new(template, size, parent, maxFree)
	local self = setmetatable({}, Pool)
	self._template = template
	self._parent = parent
	self._maxFree = maxFree or size * 2
	self._free = {}
	for _ = 1, size do
		table.insert(self._free, template:Clone())
	end
	return self
end

function Pool:Get()
	local obj = table.remove(self._free) or self._template:Clone()
	obj.Parent = self._parent
	return obj
end

function Pool:Return(obj)
	obj.Parent = nil
	if #self._free >= self._maxFree then
		obj:Destroy() -- havuz şişmesin
	else
		table.insert(self._free, obj)
	end
end

return Pool
```

### 4. Client'ta görsel mermi izi: tek döngü, havuz, üst sınır

Mermi izleri yalnızca görseldir; hasarı sunucu hesaplar (örnek 5). Şablon parçada `Anchored = true` ve `CanCollide`, `CanTouch`, `CanQuery` kapalı olsun. Aynı anda çok fazla efekt üretilmemesi için üst sınır var.

```lua
-- StarterPlayerScripts/ClientTracers (ModuleScript)
-- Yalnızca GÖRSEL mermi izleri: tek Heartbeat, havuz, üst sınır.
-- Şablon parçada Anchored = true, CanCollide/CanTouch/CanQuery = false olsun.
local RunService = game:GetService("RunService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Pool = require(ReplicatedStorage.Modules.Pool)

local container = Instance.new("Folder")
container.Name = "Tracers"
container.Parent = workspace

local pool = Pool.new(ReplicatedStorage.Assets.Tracer, 50, container)
local active = {} -- { part, velocity, expires }
local MAX_ACTIVE = 80

RunService.Heartbeat:Connect(function(dt)
	local now = os.clock()
	for i = #active, 1, -1 do
		local b = active[i]
		if now >= b.expires then
			pool:Return(b.part)
			active[i] = active[#active] -- hızlı silme (sondakini öne al)
			active[#active] = nil
		else
			b.part.Position = b.part.Position + b.velocity * dt
		end
	end
end)

local function spawnTracer(origin, direction, speed, lifetime)
	if #active >= MAX_ACTIVE then
		return -- üst sınır: efekt uğruna FPS düşmesin
	end
	local part = pool:Get()
	part.CFrame = CFrame.lookAt(origin, origin + direction)
	table.insert(active, {
		part = part,
		velocity = direction.Unit * speed,
		expires = os.clock() + lifetime,
	})
end

return spawnTracer -- ya da bir BindableEvent/Remote dinleyicisine bağla
```

Hitscan silahlarda (anında isabet) bu görsel izi zaten kısa ömürlü tut; gerçek mermi yolu gerekiyorsa FastCast2 gibi hazır kütüphane de değerlendirilebilir.

### 5. Silah sunucusu: tek remote, rate limit, tek raycast

Bu basit bir örnektir; tam sunucu hakemli sürüm için Sunucu otoritesi bölümlerine bak. Sunucu client'a güvenmez: tipleri kontrol eder, atış sıklığını sınırlar, başlangıç noktasının karaktere yakın olduğunu doğrular ve hasarı kendi raycast'iyle verir. Oyuncu çıkınca tablodaki kaydı siler.

```lua
-- ServerScriptService/WeaponServer (Script)
-- Sunucu: tek remote, tip kontrolü, rate limit, mesafe kontrolü ve tek Raycast ile hasar.
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Players = game:GetService("Players")

local fireRemote = ReplicatedStorage.Remotes.FireWeapon

local MIN_INTERVAL = 0.05 -- en hızlı silahın atış aralığı (sn); silaha göre ayarla
local MAX_RANGE = 500
local MAX_ORIGIN_OFFSET = 15 -- origin karakterden en fazla bu kadar uzak olabilir
local lastFire = {} -- [Player] = os.clock()

fireRemote.OnServerEvent:Connect(function(player, origin, direction)
	if typeof(origin) ~= "Vector3" or typeof(direction) ~= "Vector3" then
		return
	end
	if direction.Magnitude < 0.001 then
		return
	end

	-- rate limit
	local now = os.clock()
	if now - (lastFire[player] or 0) < MIN_INTERVAL then
		return
	end
	lastFire[player] = now

	-- origin oyuncunun karakterine yakın mı?
	local character = player.Character
	local root = character and character:FindFirstChild("HumanoidRootPart")
	if not root or (root.Position - origin).Magnitude > MAX_ORIGIN_OFFSET then
		return
	end

	-- TODO: mermi sayısı ve şarjör durumunu burada sunucuda kontrol et

	local params = RaycastParams.new()
	params.FilterType = Enum.RaycastFilterType.Exclude
	params.FilterDescendantsInstances = { character }

	local result = workspace:Raycast(origin, direction.Unit * MAX_RANGE, params)
	if result then
		local model = result.Instance:FindFirstAncestorOfClass("Model")
		local humanoid = model and model:FindFirstChildOfClass("Humanoid")
		if humanoid and humanoid.Health > 0 then
			humanoid:TakeDamage(20) -- hasarı silah tablosundan al
		end
	end
end)

Players.PlayerRemoving:Connect(function(player)
	lastFire[player] = nil
end)
```

Bu örnekte `MIN_INTERVAL` silahın gerçek atış aralığından küçük tutulmalı; yoksa meşru oyuncu atışları düşer. Hasar değerini ve silah özelliklerini sunucudaki bir tablodan al, client'tan gelen değere güvenme.

### 6. NPC'ler: tek döngü, mesafeye göre seyrek güncelleme

Tüm devriye NPC'leri tek döngüde yönetir; oyuncuya yakın NPC'ler sık, uzak olanlar seyrek güncellenir. `CollectionService` etiketleriyle NPC listesi her döngüde yeniden üretilmez, sinyallerle güncel tutulur. Mesafe eşikleri (80, 200) ve aralıklar örnektir; kendi haritana göre ayarla.

```lua
-- ServerScriptService/NPCController (Script)
-- Tüm devriye NPC'lerini tek döngüde, oyuncuya uzaklığına göre seyrek güncelle.
local CollectionService = game:GetService("CollectionService")
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Scheduler = require(ReplicatedStorage.Modules.Scheduler)

local TAG = "PatrolNPC"
local npcs = {} -- [model] = true

for _, npc in ipairs(CollectionService:GetTagged(TAG)) do
	npcs[npc] = true
end
CollectionService:GetInstanceAddedSignal(TAG):Connect(function(npc)
	npcs[npc] = true
end)
CollectionService:GetInstanceRemovedSignal(TAG):Connect(function(npc)
	npcs[npc] = nil
end)

local function nearestPlayerDistance(position)
	local best = math.huge
	for _, player in ipairs(Players:GetPlayers()) do
		local character = player.Character
		local root = character and character:FindFirstChild("HumanoidRootPart")
		if root then
			local d = (root.Position - position).Magnitude
			if d < best then
				best = d
			end
		end
	end
	return best
end

local counter = 0
Scheduler.add("NPCAI", 0.1, function()
	counter = counter + 1
	for npc in pairs(npcs) do
		local root = npc.PrimaryPart
		if root then
			local dist = nearestPlayerDistance(root.Position)
			-- yakın: her çağrıda, orta: 5 çağrıda bir, uzak: 20 çağrıda bir (mesafeler örnektir)
			local every = dist < 80 and 1 or dist < 200 and 5 or 20
			if counter % every == 0 then
				-- NPC'nin düşünme ve hareket mantığı
			end
		end
	end
end)
```

NPC sayısı çok artıyorsa `nearestPlayerDistance` her NPC için tüm oyuncuları gezdiği için pahalılaşabilir; bu durumda oyuncu konumlarını döngü başında bir kez toplayıp kullan. Pathfinding'i de aynı döngüde sıraya koyup her çağrıda yalnızca birkaç NPC için yol hesapla.

### 7. UI: panelleri ihtiyaç olunca oluştur, yeniden kullan

Kapalı panelleri başlangıçta kurmak yerine ilk açılışta oluşturur, `ResetOnSpawn = false` yaparak her ölümde yeniden kurulmasını engeller. Forumda `ResetOnSpawn` ayarının bazen beklendiği gibi davranmadığına dair raporlar var, bu yüzden ölüm sonrasında panelin ve referanslarının gerçekten durdukça durmadığını test et ([DevForum](https://devforum.roblox.com/t/resetonspawn-set-to-false-is-not-being-honored/4776068)).

```lua
-- StarterPlayerScripts/UiManager (ModuleScript)
-- Paneller ilk açılışta oluşturulur, sonra yeniden kullanılır; her ölümde yeniden kurulmaz.
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local playerGui = Players.LocalPlayer:WaitForChild("PlayerGui")
local panels = {} -- [isim] = ScreenGui

local function getPanel(name)
	local panel = panels[name]
	if not panel then
		panel = ReplicatedStorage.UI[name]:Clone()
		panel.ResetOnSpawn = false
		panel.Enabled = false
		panel.Parent = playerGui
		panels[name] = panel
	end
	return panel
end

local function toggle(name)
	local panel = getPanel(name)
	panel.Enabled = not panel.Enabled
end

return { getPanel = getPanel, toggle = toggle }
```

Panel şablonları ReplicatedStorage'da durduğu için her client'a replike olur; Roblox ReplicatedStorage'ı kısıtlı tutmayı önerdiğinden çok büyük veya yalnızca belirli rütbeler için geçerli panelleri ServerStorage'da tut ve sunucudan yalnızca ilgili oyuncunun PlayerGui'sine kopyala.

### 8. Sistemleri Luau Heap'te ayırt etmek

Her sistemin memory'sini ayrı görmek için Luau Heap'in "Memory Categories" görünümü script adına göre gruplandırır; istersen `debug.setmemorycategory` ile özel isimler de verebilirsin ([Memory usage](https://create.roblox.com/docs/en-us/studio/optimization/memory-usage)). Önce hangi sistemin en çok memory tuttuğunu bu görünümle bul, sonra o sistemi optimize et.

### 9. Sunucu hakemli silah sistemi (5 dosya)

Bu bölüm yukarıdaki “Sunucu otoritesi” mimarisinin çalışan iskeletidir. Mermi, şarjör, atış aralığı, yayılma, raycast ve hasar sunucudadır; client yalnızca yön gönderir ve ses, iz, HUD gösterir. Kurulum:

- `ReplicatedStorage/Remotes` içinde RemoteEvent: `Fire`, `Reload`, `Equip`, `AmmoUpdate`, `HitConfirm`; **UnreliableRemoteEvent:** `ShotFx`.
- `ServerScriptService`: `WeaponData`, `WeaponService` (Script) ve `Modules` klasörü içinde `TokenBucket`, `WeaponState`.
- `StarterPlayerScripts`: `WeaponClient` (LocalScript) ve yanında 4. örnekteki `ClientTracers` (ModuleScript).

Bunları Roblox Studio'da çalıştıramadım; söz dizimi kontrol edildi ve `TokenBucket` ile `WeaponState` mantığı Roblox dışında 21 testle sınandı. Raycast, remote ve karakter kısımlarını kendi oyununda denemen gerekir. Elde silah modeli gösterme, animasyon ve açılışta silah başlatma kendi sistemine bağlı; örnek bunları içermiyor.

**WeaponData (sunucuda kalır, client hiç görmez)**

```lua
-- ServerScriptService/WeaponData (ModuleScript)
return {
	M4A1 = {
		damage = 28, headMult = 2,
		fireInterval = 60 / 750, -- dakikada 750 atış
		magSize = 30, reserveAmmo = 120, reloadTime = 2.2,
		range = 600, spreadDeg = 0.8, pellets = 1,
	},
	M9 = {
		damage = 18, headMult = 2,
		fireInterval = 0.2,
		magSize = 15, reserveAmmo = 60, reloadTime = 1.6,
		range = 300, spreadDeg = 1.2, pellets = 1,
	},
}
```

**TokenBucket (oyuncu başına hız sınırı)**

```lua
-- ServerScriptService/Modules/TokenBucket (ModuleScript)
local TokenBucket = {}
TokenBucket.__index = TokenBucket

function TokenBucket.new(capacity, windowSeconds)
	return setmetatable({
		capacity = capacity,
		rate = capacity / windowSeconds,
		buckets = {},
	}, TokenBucket)
end

function TokenBucket:allow(key, now)
	now = now or os.clock()
	local bucket = self.buckets[key]
	if not bucket then
		bucket = { tokens = self.capacity, last = now }
		self.buckets[key] = bucket
	end
	bucket.tokens = math.min(self.capacity, bucket.tokens + (now - bucket.last) * self.rate)
	bucket.last = now
	if bucket.tokens >= 1 then
		bucket.tokens = bucket.tokens - 1
		return true
	end
	return false
end

function TokenBucket:remove(key) -- PlayerRemoving içinde çağır
	self.buckets[key] = nil
end

return TokenBucket
```

**WeaponState (mermi, şarjör, atış aralığı)**

```lua
-- ServerScriptService/Modules/WeaponState (ModuleScript)
local WeaponState = {}
WeaponState.__index = WeaponState

local FIRE_INTERVAL_TOLERANCE = 0.9 -- ağ titreşimi için %10 pay

function WeaponState.new(def)
	return setmetatable({
		def = def, ammo = def.magSize, reserve = def.reserveAmmo,
		lastFire = -math.huge, reloading = false, reloadEnd = 0,
	}, WeaponState)
end

function WeaponState:Settle(now)
	if self.reloading and now >= self.reloadEnd then
		local take = math.min(self.def.magSize - self.ammo, self.reserve)
		self.ammo += take
		self.reserve -= take
		self.reloading = false
	end
end

function WeaponState:TryFire(now)
	self:Settle(now)
	if self.reloading then return false, "reloading" end
	if self.ammo <= 0 then return false, "empty" end
	if now - self.lastFire < self.def.fireInterval * FIRE_INTERVAL_TOLERANCE then
		return false, "too_fast"
	end
	self.lastFire = now
	self.ammo -= 1
	return true
end

function WeaponState:StartReload(now)
	self:Settle(now)
	if self.reloading then return false, "already" end
	if self.ammo >= self.def.magSize then return false, "full" end
	if self.reserve <= 0 then return false, "no_reserve" end
	self.reloading = true
	self.reloadEnd = now + self.def.reloadTime
	return true
end

return WeaponState
```

**WeaponService (sunucu, tüm kararlar burada)**

Aşağıdaki sürümde varsayılan donanım `DEFAULT_LOADOUT`; gerçekte bunu rütbe veya sınıfa göre sunucuda belirle.

```lua
-- ServerScriptService/WeaponService (Script)
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local ServerScriptService = game:GetService("ServerScriptService")

local WeaponData = require(ServerScriptService.WeaponData)
local WeaponState = require(ServerScriptService.Modules.WeaponState)
local TokenBucket = require(ServerScriptService.Modules.TokenBucket)

local remotes = ReplicatedStorage:WaitForChild("Remotes")
local fireRemote = remotes:WaitForChild("Fire")
local reloadRemote = remotes:WaitForChild("Reload")
local equipRemote = remotes:WaitForChild("Equip")
local ammoRemote = remotes:WaitForChild("AmmoUpdate")
local hitRemote = remotes:WaitForChild("HitConfirm")
local fxRemote = remotes:WaitForChild("ShotFx") -- UnreliableRemoteEvent

local FRIENDLY_FIRE = false
local FX_RADIUS = 400
local DEFAULT_LOADOUT = { "M4A1", "M9" }

local rng = Random.new()
local limiter = TokenBucket.new(20, 1)
local sessions = {} -- [Player] = { weapons, equipped, conn }

local function finite(n)
	return n == n and n ~= math.huge and n ~= -math.huge
end

local function validDirection(v)
	return typeof(v) == "Vector3" and finite(v.X) and finite(v.Y) and finite(v.Z) and v.Magnitude > 0.5
end

local function sendAmmo(player, session)
	local state = session.equipped and session.weapons[session.equipped]
	if state then
		ammoRemote:FireClient(player, session.equipped, state.ammo, state.reserve, state.def.fireInterval)
	else
		ammoRemote:FireClient(player, nil)
	end
end

local function applySpread(direction, spreadDeg)
	if spreadDeg <= 0 then return direction end
	local angle = math.rad(spreadDeg) * math.sqrt(rng:NextNumber())
	local roll = rng:NextNumber(0, 2 * math.pi)
	local cf = CFrame.lookAt(Vector3.zero, direction) * CFrame.Angles(0, 0, roll) * CFrame.Angles(angle, 0, 0)
	return cf.LookVector
end

local function applyHit(shooter, def, result)
	local model = result.Instance:FindFirstAncestorOfClass("Model")
	local humanoid = model and model:FindFirstChildOfClass("Humanoid")
	if not humanoid or humanoid.Health <= 0 then return end
	local victim = Players:GetPlayerFromCharacter(model)
	if victim and not FRIENDLY_FIRE and shooter.Team ~= nil and shooter.Team == victim.Team then
		return
	end
	local damage = def.damage
	if result.Instance.Name == "Head" then damage *= def.headMult end
	humanoid:TakeDamage(damage)
	hitRemote:FireClient(shooter, humanoid.Health <= 0)
end

local function broadcastFx(shooter, origin, hitPosition, slotId)
	for _, other in ipairs(Players:GetPlayers()) do
		if other ~= shooter then
			local root = other.Character and other.Character:FindFirstChild("HumanoidRootPart")
			if root and (root.Position - origin).Magnitude <= FX_RADIUS then
				fxRemote:FireClient(other, origin, hitPosition, slotId)
			end
		end
	end
end

fireRemote.OnServerEvent:Connect(function(player, direction)
	if not limiter:allow(player.UserId) then return end
	if not validDirection(direction) then return end

	local session = sessions[player]
	local state = session and session.equipped and session.weapons[session.equipped]
	if not state then return end

	local character = player.Character
	local humanoid = character and character:FindFirstChildOfClass("Humanoid")
	local head = character and character:FindFirstChild("Head")
	if not humanoid or humanoid.Health <= 0 or not head then return end

	local ok, reason = state:TryFire(os.clock())
	if not ok then
		if reason == "empty" then sendAmmo(player, session) end
		return
	end

	local def = state.def
	local origin = head.Position -- başlangıç sunucudaki karakterden
	local params = RaycastParams.new()
	params.FilterType = Enum.RaycastFilterType.Exclude
	params.FilterDescendantsInstances = { character }

	local lastHit = origin + direction.Unit * def.range
	for _ = 1, def.pellets do
		local dir = applySpread(direction.Unit, def.spreadDeg)
		local result = workspace:Raycast(origin, dir * def.range, params)
		lastHit = result and result.Position or origin + dir * def.range
		if result then applyHit(player, def, result) end
	end
	broadcastFx(player, origin, lastHit, session.equipped)
end)

reloadRemote.OnServerEvent:Connect(function(player)
	if not limiter:allow(player.UserId) then return end
	local session = sessions[player]
	local state = session and session.equipped and session.weapons[session.equipped]
	if not state then return end
	if state:StartReload(os.clock()) then
		task.delay(state.def.reloadTime, function()
			if sessions[player] == session then
				state:Settle(os.clock())
				sendAmmo(player, session)
			end
		end)
	end
end)

equipRemote.OnServerEvent:Connect(function(player, slot)
	if not limiter:allow(player.UserId) then return end
	local session = sessions[player]
	if not session or typeof(slot) ~= "number" or slot % 1 ~= 0 or not session.weapons[slot] then return end
	session.equipped = slot
	sendAmmo(player, session)
end)

local function onPlayerAdded(player)
	local weapons = {}
	for slot, name in ipairs(DEFAULT_LOADOUT) do
		weapons[slot] = WeaponState.new(WeaponData[name])
	end
	local session = { weapons = weapons, equipped = nil }
	session.conn = player.CharacterRemoving:Connect(function()
		session.equipped = nil
	end)
	sessions[player] = session
end

Players.PlayerAdded:Connect(onPlayerAdded)
for _, player in ipairs(Players:GetPlayers()) do
	task.spawn(onPlayerAdded, player)
end

Players.PlayerRemoving:Connect(function(player)
	local session = sessions[player]
	if session then
		session.conn:Disconnect()
		sessions[player] = nil
	end
	limiter:remove(player.UserId)
end)
```

Bu sürümde sunucu, atış anında istemcinin değil sunucudaki karakterin başını başlangıç alır; client'ın gönderdiği tek veri yön. Bilinen sınırlar: lag compensation yok (atışlar hareketli hedefi biraz kaçırabilir), duvar arkasından vurma yalnızca sunucu raycast'ine bağlı, hareket doğrulaması yok.

**WeaponClient (girdi, anlık geri bildirim, HUD)**

```lua
-- StarterPlayerScripts/WeaponClient (LocalScript)
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

local spawnTracer = require(script.Parent.ClientTracers)

local player = Players.LocalPlayer
local camera = workspace.CurrentCamera
local remotes = ReplicatedStorage:WaitForChild("Remotes")
local fireRemote = remotes:WaitForChild("Fire")
local reloadRemote = remotes:WaitForChild("Reload")
local equipRemote = remotes:WaitForChild("Equip")
local ammoRemote = remotes:WaitForChild("AmmoUpdate")
local hitRemote = remotes:WaitForChild("HitConfirm")
local fxRemote = remotes:WaitForChild("ShotFx")

local TRACER_SPEED = 800
local current = { slot = nil, ammo = 0, reserve = 0, interval = 0.1 }
local lastLocalShot = 0

local aimParams = RaycastParams.new()
aimParams.FilterType = Enum.RaycastFilterType.Exclude
player.CharacterAdded:Connect(function(character)
	aimParams.FilterDescendantsInstances = { character }
end)
if player.Character then
	aimParams.FilterDescendantsInstances = { player.Character }
end

-- Sunucudan gelen kesin durum
ammoRemote.OnClientEvent:Connect(function(slot, ammo, reserve, interval)
	current.slot = slot
	current.ammo = ammo or 0
	current.reserve = reserve or 0
	current.interval = interval or current.interval
	-- HUD'u burada güncelle
end)

hitRemote.OnClientEvent:Connect(function(killed)
	-- hit marker sesi ve görseli
end)

-- Başkalarının atışlarının görseli
fxRemote.OnClientEvent:Connect(function(origin, hitPosition)
	local delta = hitPosition - origin
	if delta.Magnitude > 0.1 then
		spawnTracer(origin, delta, TRACER_SPEED, delta.Magnitude / TRACER_SPEED)
	end
end)

local function aim()
	local character = player.Character
	local head = character and character:FindFirstChild("Head")
	if not head then return nil end
	local mouse = UserInputService:GetMouseLocation()
	local ray = camera:ViewportPointToRay(mouse.X, mouse.Y)
	local result = workspace:Raycast(ray.Origin, ray.Direction * 1000, aimParams)
	local target = result and result.Position or ray.Origin + ray.Direction * 1000
	return (target - head.Position).Unit, head.Position
end

local function tryFire()
	if not current.slot or current.ammo <= 0 then return end
	local now = os.clock()
	if now - lastLocalShot < current.interval then return end
	local direction, origin = aim()
	if not direction then return end
	lastLocalShot = now
	current.ammo -= 1 -- yerel tahmin; sunucu gerekirse düzeltir
	fireRemote:FireServer(direction) -- yalnızca yön gider
	spawnTracer(origin, direction, TRACER_SPEED, 0.15) -- anlık görsel
end

local fireConnection
local function startFiring()
	if not fireConnection then
		fireConnection = RunService.Heartbeat:Connect(tryFire)
	end
end
local function stopFiring()
	if fireConnection then
		fireConnection:Disconnect()
		fireConnection = nil
	end
end

UserInputService.InputBegan:Connect(function(input, processed)
	if processed then return end
	if input.UserInputType == Enum.UserInputType.MouseButton1 then
		startFiring()
	elseif input.KeyCode == Enum.KeyCode.R then
		reloadRemote:FireServer()
	elseif input.KeyCode == Enum.KeyCode.One then
		equipRemote:FireServer(1)
	elseif input.KeyCode == Enum.KeyCode.Two then
		equipRemote:FireServer(2)
	end
end)

UserInputService.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 then
		stopFiring()
	end
end)
```

Bu dosya çalınsa bile saldırgan hasar, mermi sayısı veya silah değiştiremez; yapabileceği en fazla sınır içinde yön göndermektir (aimbot sınıfı hileler hala mümkün). Mobil ve gamepad girdisi bu örnekte yok.

### 10. ByteNet Max sürümü

Örnek 9'daki RemoteEvent'ler paketlere döndü. Tam dosyaların söz dizimini denetledim; Studio'da çalıştıramadım ve API kullanımı (`definePacket`, `send`, `sendTo`, `listen`) ByteNet Max'in resmi sayfalarındaki örneklere göre yazıldı; kendi sürümünle denemen gerekir. `ReplicatedStorage/Remotes` klasörüne artık gerek yok.

**Network (ortak ModuleScript, hem sunucu hem client require eder)**

```lua
-- ReplicatedStorage/Network (ModuleScript)
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local ByteNetMax = require(ReplicatedStorage.Packages.ByteNetMax)

return ByteNetMax.defineNamespace("Weapons", function()
	return {
		packets = {
			-- client -> sunucu: hasar kararına giden istekler, güvenilir kanal
			Fire = ByteNetMax.definePacket({
				value = ByteNetMax.vec3, -- yalnızca atış yönü
				reliabilityType = "reliable",
			}),
			Reload = ByteNetMax.definePacket({
				value = ByteNetMax.uint8, -- client'ın elindeki slot
				reliabilityType = "reliable",
			}),
			Equip = ByteNetMax.definePacket({
				value = ByteNetMax.uint8, -- istenen slot
				reliabilityType = "reliable",
			}),

			-- sunucu -> client: kesin durum ve onay, güvenilir kanal
			AmmoUpdate = ByteNetMax.definePacket({
				value = ByteNetMax.struct({
					Slot = ByteNetMax.uint8, -- 0 = elde silah yok
					Ammo = ByteNetMax.uint16,
					Reserve = ByteNetMax.uint16,
					Interval = ByteNetMax.float32,
				}),
				reliabilityType = "reliable",
			}),
			HitConfirm = ByteNetMax.definePacket({
				value = ByteNetMax.struct({ Killed = ByteNetMax.bool }),
				reliabilityType = "reliable",
			}),

			-- sunucu -> yakındaki clientlar: yalnızca görsel, kaybolursa önemi yok
			ShotFx = ByteNetMax.definePacket({
				value = ByteNetMax.struct({
					Origin = ByteNetMax.vec3,
					Hit = ByteNetMax.vec3,
					Slot = ByteNetMax.uint8,
				}),
				reliabilityType = "unreliable",
			}),
		},
		queries = {},
	}
end)
```

**WeaponService'te değişen yerler** (NaN, rate limit, `WeaponState` ve raycast kontrolleri örnek 9'daki gibi kalır)

```lua
local Network = require(ReplicatedStorage.Network) -- sunucuda ilk require burada olmalı
local packets = Network.packets

-- ByteNet Max'te listen callback'i (veri, oyuncu) alır
packets.Fire.listen(function(direction, player)
	if not limiter:allow(player.UserId) then return end
	if not validDirection(direction) then return end -- tip Vector3 olsa da NaN gelebilir
	-- ... örnek 9'daki atış mantığı aynı ...
end)

packets.Reload.listen(function(slot, player)
	if not limiter:allow(player.UserId) then return end
	local session = sessions[player]
	local state = session and session.equipped and session.weapons[session.equipped]
	if not state or slot ~= session.equipped then return end -- slot uyuşmazsa yok say
	-- ... şarjör değiştirme aynı ...
end)

packets.Equip.listen(function(slot, player)
	if not limiter:allow(player.UserId) then return end
	local session = sessions[player]
	if not session or not session.weapons[slot] then return end
	session.equipped = slot
	sendAmmo(player, session)
end)

-- sunucu -> client
packets.AmmoUpdate.sendTo({
	Slot = session.equipped, Ammo = state.ammo,
	Reserve = state.reserve, Interval = state.def.fireInterval,
}, player)
packets.HitConfirm.sendTo({ Killed = humanoid.Health <= 0 }, shooter)
packets.ShotFx.sendTo({ Origin = origin, Hit = hitPosition, Slot = slotId }, other)
```

**WeaponClient'ta değişen yerler**

```lua
local packets = require(ReplicatedStorage.Network).packets

packets.AmmoUpdate.listen(function(data)
	current.slot = data.Slot ~= 0 and data.Slot or nil
	current.ammo = data.Ammo
	current.reserve = data.Reserve
	if data.Interval > 0 then current.interval = data.Interval end
end)

packets.HitConfirm.listen(function(data) -- data.Killed
	-- hit marker
end)

packets.ShotFx.listen(function(data)
	local delta = data.Hit - data.Origin
	if delta.Magnitude > 0.1 then
		spawnTracer(data.Origin, delta, TRACER_SPEED, delta.Magnitude / TRACER_SPEED)
	end
end)

-- gönderim
packets.Fire.send(direction)
packets.Reload.send(current.slot or 0)
packets.Equip.send(1)
```

`Fire` ve `ShotFx` aynı kareye düşerse toplu gönderim sayesinde ortak transport çağrısı kullanabilir; yine de belge, gereksiz sık gönderimden kaçınmayı öneriyor. Otomatik silahta client'ın atış aralığını kendi tarafında sınırlaması (`lastLocalShot`) bunu zaten sağlıyor.

## Kontrol listesi

Sistemleri tek tek optimize etmeye başlamadan önce bu sırayla ilerle; her madde bir ölçüm veya küçük bir değişiklik:

- Developer Console > Memory: 10-15 dakika oynarken `PlaceScriptMemory` ve `LuaHeap` sürekli büyüyor mu bak
- Script Profiler ile en çok CPU harcayan 5 script'i bul
- Telefonda MicroProfiler aç; turuncu (script, fizik) ve mavi/kırmızı (render) kareleri say
- StreamingEnabled'ı aç; ProximityPrompt, ClickDetector ve `Touched` kullanan sistemleri uzak mesafede test et
- 512x512'den büyük texture, tekrar yüklenen mesh ve Precise CollisionFidelity'yi tara
- Her `:Connect` için bir `Disconnect` ya da Maid karşılığı olduğunu kontrol et
- Tüm `while true do` ve `Heartbeat` döngülerini listele, uygun olanları merkezi Scheduler'a taşı
- Silah sisteminde görselleri client'a; mermi, atış hızı, yayılma, raycast ve hasarı sunucuya taşı (örnek 9); client'tan yalnızca yön kabul et, rate limit ekle; ağ katmanında ByteNet Max paketlerini güvenilir ve güvenilmez diye ayır (örnek 10)
- Free model ve hazır kitlerdeki bilinmeyen script'leri incele
- Sunucuyu 1-2 saat açık bırak; `LuaHeap` ve `InstanceCount` eğrisini kontrol et

**DevForum araştırmasından eklenen kontroller:**

- [ ] Shift+F3 ile alım KB/s'ye bak; hedef < 50 KB/s (Roblox personeli bütçesi)
- [ ] Karede çalışan `FireAllClients` ve `FireServer` döngülerini ara (taret ve araç sistemleri)
- [ ] `Workspace.ImprovedPhysicsReplication` değerini `Enabled` ve `Disabled` ile kalabalık araç sunucusunda karşılaştır
- [ ] Araçlarda sürücüyü network owner yap, sunucuda hız ve konum doğrula, boştaki aracı sabitle
- [ ] NPC'lerde Humanoid'i kaldırmayı, düşünme ve replikasyon hızını ayırmayı dene; 100, 300 ve 500 NPC'de KB/s ölç
- [ ] Büyük NPC gruplarında bölge tabanlı aktivasyon kur (oyuncunun bölgesi ve 3x3 komşu)
- [ ] 2 GB'lık bir telefonda client belleğini ve streaming'i test et (\~800 MB kullanılabilir olabilir)
- [ ] Chrono'yu kullanacaksan yalnızca sunucu NPC'leriyle küçük bir pilot yap ve kodunu önce incele

## Kaynaklar

Bu bölümün sonunda hangi kaynakların tam sayfasını açıp okuduğumu, hangilerinin yalnızca arama sonucundaki özetini gördüğümü ayırdım.

**Roblox resmi dokümanları (sayfayı açıp okudum)**

- [Improve performance](https://create.roblox.com/docs/en-us/performance-optimization/improve)
- [Memory Consumption](https://create.roblox.com/docs/projects/performance-optimization/memory)
- [Memory usage (Developer Console)](https://create.roblox.com/docs/en-us/studio/optimization/memory-usage)
- [Instance streaming](https://create.roblox.com/docs/en-us/workspace/streaming)
- [Techniques and conversion (streaming)](https://create.roblox.com/docs/workspace/streaming/techniques)

**Roblox resmi dokümanları (yalnızca arama sonucu özetini gördüm)**

- [MicroProfiler](https://create.roblox.com/docs/en-us/performance-optimization/microprofiler)
- [Script Profiler](https://create.roblox.com/docs/en-us/studio/optimization/scriptprofiler)
- [Parallel Luau](https://create.roblox.com/docs/en-us/scripting/multithreading)
- [Design for performance](https://create.roblox.com/docs/en-us/performance-optimization/design)
- [Identify performance issues](https://create.roblox.com/docs/performance-optimization/identifying)
- [Vulnerabilities from third-party assets](https://create.roblox.com/docs/scripting/security/third-party-vulnerabilities)

**Topluluk kaynakları (DevForum ve proje sayfaları; görüş ve deneyim, resmi başvuru değil; arama özetinden okudum)**

- Silah ve mermi: [Weapon server lag](https://devforum.roblox.com/t/weapon-server-lag/741326), [How to make non-laggy guns](https://devforum.roblox.com/t/how-to-make-non-laggy-guns/629880), [Is fast-cast worth it?](https://devforum.roblox.com/t/is-fast-cast-worth-it/962489), [Lag spikes whenever gun is shot](https://devforum.roblox.com/t/lag-spikes-whenever-gun-is-shot/2082226), [How to optimize this script](https://devforum.roblox.com/t/how-to-optimize-this-script-its-currently-very-laggy/1762885), [FastCast2 API](https://weenachuangkud.github.io/FastCast2/docs/api-reference), [Pooler](https://devforum.roblox.com/t/pooler-lets-go-for-a-swim/1677672)
- Araçlar: [Car network owner and passengers](https://devforum.roblox.com/t/if-cars-network-owner-is-set-to-driver-it-makes-every-moving-object-laggy-on-passengers-screen/4732327), [Non-vision lag vehicles](https://devforum.roblox.com/t/render-lag-with-non-vision-lag-vehicles/3007223), [Scripted suspension server load](https://devforum.roblox.com/t/minimising-load-on-server-with-scripted-suspension/479791)
- UI: [ResetOnSpawn Gui memory](https://devforum.roblox.com/t/guis-in-startergui-with-resetonspawn-do-not-get-garbage-collected/747852), [ResetOnSpawn not honored](https://devforum.roblox.com/t/resetonspawn-set-to-false-is-not-being-honored/4776068), [Static UI Performance Improvements](https://devforum.roblox.com/t/static-ui-performance-improvements/222557), [Large amounts of UI objects](https://devforum.roblox.com/t/best-way-to-handle-large-amounts-of-ui-objects-while-maintaining-decent-memory/2293586)
- NPC: [Pathfinding NPCs](https://devforum.roblox.com/t/best-way-to-have-a-bunch-of-pathfinding-npcs-move-around/371130), [Smart NPCs](https://devforum.roblox.com/t/any-tips-for-optimizing-smart-npcs/4730137), [Parallel Luau NPCs](https://devforum.roblox.com/t/parallel-luau-npcs/3812177), [Optimal way to handle NPCs](https://devforum.roblox.com/t/optimal-way-to-handle-npcs/3128365)
- Memory ve kitler: [Using Janitor](https://devforum.roblox.com/t/using-janitor-to-combat-memory-leaks/1601710), [Do anti-lag scripts work?](https://devforum.roblox.com/t/do-anti-lag-scripts-actually-work/1685514), [ACS thread](https://devforum.roblox.com/t/acs-advanced-combat-system-robloxs-1-fps-combat-system/1285741/16)

**Daha fazla okuma**

- [Real world building and scripting optimization for Roblox](https://devforum.roblox.com/t/real-world-building-and-scripting-optimization-for-roblox/3127146): Roblox'un düşük seviyeli mobil cihazlar için optimizasyon örneği olarak gösterdiği topluluk makalesi; tam metnini açmadım.

**Sunucu otoritesi ve güvenlik (resmi sayfalar; tam sayfalarını açıp okudum)**

- [Securing the client-server boundary](https://create.roblox.com/docs/scripting/security/client-server-boundary)
- [Security and cheat mitigation tactics](https://create.roblox.com/docs/en-us/scripting/security/security-tactics)
- [Server authority](https://create.roblox.com/docs/en-us/projects/server-authority)

**Sunucu otoritesi ve güvenlik (yalnızca arama sonucu özetini gördüm)**

- Roblox: [UnreliableRemoteEvent](https://create.roblox.com/docs/reference/engine/classes/UnreliableRemoteEvent)
- DevForum: [Obfuscate local scripts](https://devforum.roblox.com/t/obfuscate-local-scripts-from-exploiters/4101302), [Anti-cheat for client-side](https://devforum.roblox.com/t/help-with-anti-cheat-for-client-side/3346170), [Gun fire delay](https://devforum.roblox.com/t/how-do-you-keep-gun-fire-delay-minimal/307719), [Lag compensation with hitscan](https://devforum.roblox.com/t/lag-compensation-with-hitscan-revisited/763848), [Server-sided hit detection](https://devforum.roblox.com/t/server-sided-hit-detection-with-lag-compensation/3322386), [Server Authority tech deep dive](https://devforum.roblox.com/t/server-authority-tech-deep-dive-engineering-insights/4624565)
- Lag compensation (Roblox dışı): [Valve](https://developer.valvesoftware.com/wiki/Lag_Compensation), [Unity Netcode](https://docs.unity3d.com/Packages/com.unity.netcode@1.8/manual/server-rewind.html), [Rewind](https://text21.github.io/Rewind)

**ByteNet Max (resmi dokümantasyon; sayfalarını açıp okudum)**

- [ByteNet Max README](https://github.com/Elitriare/ByteNet-Max)
- [Packets](https://elitriare.github.io/ByteNet-Max/guides/packets/)
- [Reliability and batching](https://elitriare.github.io/ByteNet-Max/guides/reliability/)
- [Security and limits](https://elitriare.github.io/ByteNet-Max/guides/security/)
- [Choosing data types](https://elitriare.github.io/ByteNet-Max/guides/choosing-data-types/)

**ByteNet Max (yalnızca arama sonucu özetini gördüm)**

- DevForum: [ByteNet Max duyurusu](https://devforum.roblox.com/t/bytenet-max-upgraded-networking-library-w-buffer-serialisation-strict-luau-and-remotefunction-support-v021/3268469), [ByteNet (orijinal)](https://devforum.roblox.com/t/bytenet-an-advanced-modern-networking-library-for-roblox/2733365)

Not: Bulabildiğim benchmark'lar kütüphane yazarlarının kendi paylaşımları olduğu için rapora performans rakamı almadım.

Açık nokta: RemoteEvent saniyedeki çağrı sınırı için Roblox'un güncel dokümanlarında kesin bir sayı bulamadım; forumda 15, 20 ve 30 gibi tutarsız rakamlar geçiyor, bu yüzden raporda kesin bir rakam vermedim.

**DevForum derin araştırma (7 Aralık 2026): sayfayı açıp okudum**

- Özel replikasyon: [Chrono](https://devforum.roblox.com/t/chrono-drop-in-custom-physics-replication-library/3873294) (14 sayfa), [BetterReplication](https://devforum.roblox.com/t/betterreplication-vastly-improve-your-combat-experience-by-fighting-lag/3260027) (sayfa 1, 2 ve 5), [P2P Replication](https://devforum.roblox.com/t/stupid-simple-fast-character-position-replication/3162721), [Nerp](https://devforum.roblox.com/t/open-source-nerp-smooth-20hz-server-updates-on-a-60hz-client/4955859)
- NPC: [Performance tips for custom NPC replication](https://devforum.roblox.com/t/performance-tips-network-bandwidth-client-framerate-etc-for-custom-npc-replication/4202236), [Lightweight NPCs](https://devforum.roblox.com/t/lightweight-npcs/4224897), [Humanoid/Enemy Optimisation](https://devforum.roblox.com/t/humanoidenemy-optimisation/4804990), [Stress testing multiple NPCs](https://devforum.roblox.com/t/stress-testing-multiple-npcs/3865003), [NPC Logic on Client vs Server](https://devforum.roblox.com/t/npc-logic-on-client-vs-server/3686069), [Parallel luau NPCs](https://devforum.roblox.com/t/parallel-luau-npcs/3812177), [Methods of reducing lag with many humanoids (2019)](https://devforum.roblox.com/t/methods-of-reducing-network-and-physics-lag-with-large-numbers-of-humanoids/371319)
- Replikasyon temelleri ve vakalar: [In-Depth Information about RemoteEvents, Instance Replication and Physics Replication](https://devforum.roblox.com/t/in-depth-explanation-of-robloxs-remoteevents-instance-replication-and-physics-replication-w-sources/1847340), [Astro Force 60x bandwidth](https://devforum.roblox.com/t/how-we-reduced-bandwidth-usage-by-60x-in-astro-force-roblox-rts/1202300), [Motor6D turrets 100k ms ping](https://devforum.roblox.com/t/motor6d-turrets-causing-100k-ms-ping-lag/2086516)
- Fizik ve araçlar: [IPR rollout](https://devforum.roblox.com/t/heads-up-upcoming-rollout-of-improved-physics-replication/4618365), [Upcoming Improvements to Physics Replication](https://devforum.roblox.com/t/upcoming-improvements-to-physics-replication/4675512) (sayfa 1 ve 5), [Humanoid Replication Bottlenecking](https://devforum.roblox.com/t/humanoid-replication-bottlenecking/4656117), [Players freezing/teleporting](https://devforum.roblox.com/t/players-freezingteleporting-when-walking-at-a-far-distance/4745256), [Physics replication rate request](https://devforum.roblox.com/t/allow-game-developers-to-configure-the-physics-replication-rate-for-their-games/4005498), [Ideal network ownership for vehicles](https://devforum.roblox.com/t/ideal-network-ownership-client-stuff-for-vehicles/1289193), [Authoritarian server model for a vehicle](https://devforum.roblox.com/t/authoritarian-server-model-for-a-locally-controlled-constraint-vehicle/759759), [LinearVelocity sleep lag](https://devforum.roblox.com/t/strange-physics-sleep-behaviour-causing-lag-involving-linearvelocity/3343719), [Network ownership (resmi)](https://create.roblox.com/docs/en-us/physics/network-ownership)
- Server Authority: [Early Access](https://devforum.roblox.com/t/early-access-server-authority/3983188) ve [Studio Beta](https://devforum.roblox.com/t/studio-beta-build-fair-responsive-games-with-server-authority/4139157) (her ikisinin yalnızca 1. sayfası)
- Ağ kütüphaneleri: [Blink](https://devforum.roblox.com/t/blink-an-idl-compiler-written-in-luau-for-roblox-buffer-networking-0185/2959671) (yalnızca ilk gönderi), [QuickNet benchmarks](https://breadboardengineer1234.github.io/QuickNet/benchmarks), [Packet, sayfa 5](https://devforum.roblox.com/t/packet-networking-library/3573907?page=5)
- Bütçe, culling, streaming: [Real world building and scripting optimization](https://devforum.roblox.com/t/3127146) (metnin bir kısmı kesildi, kalanı özetten), [Swarm module](https://devforum.roblox.com/t/optimizing-unit-targeting-in-roblox-with-a-swarm-module/2873098), [Enemy AI standby](https://devforum.roblox.com/t/whats-the-best-approach-to-check-which-enemies-ai-should-be-put-on-standby-when-not-near-players-optimization-for-rpgs/4464612), [Does StreamingEnabled make server performance worse?](https://devforum.roblox.com/t/does-streamingenabled-make-server-performance-worse/3173053), [Streaming memory crash](https://devforum.roblox.com/t/streaming-enabled-can-run-over-memory-management-to-crash-client/3305729)
- Memory sızıntıları: [Symptoms of a leak](https://devforum.roblox.com/t/symptoms-of-a-memorydata-leak/161086), [How do I spot and avoid memory leak](https://devforum.roblox.com/t/how-do-i-spot-and-avoid-memory-leak/1437729), [UntrackedMemory thread](https://devforum.roblox.com/t/how-can-i-decipher-what-makes-untrackedmemory-go-up-indefinitely/3064103), [Roblox newsroom, 2020](https://about.roblox.com/newsroom/2020/08/improving-server-resource-usage-tracking-memory-leaks)

**DevForum derin araştırma: yalnızca arama özetini gördüm**

- [Chickynoid](https://devforum.roblox.com/t/chickynoid-server-authoritative-character-replacement/1660558), [ParallelPath](https://devforum.roblox.com/t/parallelpath-parallel-luau-pathfinding/4773768), [Feedback on Spatial Hash Grid](https://devforum.roblox.com/t/feedback-on-spatial-hash-grid/3191942), [Advanced Modular Dynamic Culling System](https://devforum.roblox.com/t/advanced-modular-dynamic-culling-system/4322958), [Memory Consumption (resmi)](https://create.roblox.com/docs/projects/performance-optimization/memory) ve ağ kütüphanesi konuları (ByteNet yanıtı, NetRay, Warp)

**Açmadığım kaynaklar:** Chrono'nun [GitHub deposu](https://github.com/Parihsz/Chrono), [dokümanı](https://parihsz.github.io/Chrono/) ve [v2 benchmark dosyası](https://github.com/Parihsz/Chrono/blob/master/benchmarks/EntityBench.md); Blink ve QuickNet'in GitHub benchmark dosyaları; Chrono konusundaki rakamları yalnızca forum yazılarından aktardım.

**Klasik sistemler ve SpyCloud incelemesi (7 Aralık 2026)**

- [Design for performance](https://create.roblox.com/docs/performance-optimization/design): açıp okudum.
- [Improve performance](https://create.roblox.com/docs/performance-optimization/improve): açıp okudum.
- [Memory Stores](https://create.roblox.com/docs/cloud-services/memory-stores): istek birimi kotası kısmını açıp okudum.
- SpyCloud paketi: Cloud Labs yerinde Studio'dan kodu okudum ve Edit modunda ölçüm çalıştırdım; yerde değişiklik yapmadım.

## Eklemeler

Bu bölüm, orijinal rapora birlikte ekleyeceğimiz yeni içerik için ayırıldı.
