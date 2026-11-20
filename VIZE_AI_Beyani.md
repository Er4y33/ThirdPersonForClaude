# Vize Ödevi #1 – Yapay Zekâ Kullanım Beyanı

**Öğrenci:** Eray Çocuk – 23020021023
**Ders:** Dijital Oyun Geliştirme Projesi IV
**Proje:** ThirdPersonForClaude (UE 5.8) – Level: `Content/23020021023/Vize/Maps/L_Vize_Bulmaca`
**Blueprint'ler:** `Content/23020021023/Vize/Blueprints/` (BP_VirusGrid, BP_VirusBlock, BP_VirusController, BP_VirusGameMode, W_VirusHUD)
**Araç:** Claude Code + Unreal MCP (Blueprint okuma/yazma araçları). Claude Code'un planlarını ve prompt'larımı ayrıca Claude (sohbet) ile değerlendirdim.
**Teslim edilen hali:** `vize` git etiketi
**Antigravity (Claude Opus 5.5):** vize/vize-v1 etiketleri ve teslim öncesi kontrol.

---

## Fikir

| | |
|---|---|
| **Ana mekanik: Virüs** | Her 6 sn'de rastgele bir blok virüslenir (mor, "V"). Virüs her 3 sn'de bir sağ/sol/üst/alt komşusuna yayılır. Virüslü blok tıklanamaz ve rastgele değişime girmez. Bir eşleşme kırılınca, kırılan blokların komşusundaki virüsler temizlenir (+10 puan). Virüs sayısı 8'e ulaşırsa "VİRÜS KAZANDI" ile oyun biter. |
| **Yan mekanik: Aşı** | E tuşu aşı modunu açar ("Aşı: N  HEDEF SEÇ"). Oyuncu bir karta tıklar: kart virüslüyse temizlenir (+10), her durumda 5 sn bağışık olur (yeşil çerçeve) ve virüs ona bulaşamaz. Oyun başına 2 hak, sağ tık iptal eder (hak harcanmaz). *(İlk sürümde aşı 4 sn yayılmayı durduruyordu; aşağıda neden değiştiğini anlattım.)* |
| **Bitiş** | 8 virüs → "VİRÜS KAZANDI". Süre biter ve virüs 8'in altındaysa → "HAYATTA KALDIN!" + puan. |

**Mekanik mi, kural mı?** Virüs kaldırılırsa oyunun hedefi ("virüsü temizle, 8'e ulaştırma") ortadan kalkar ve oyun başka bir oyuna dönüşür; bu yüzden mekanik. Aşı, oyuncuya yeni bir eylem (E tuşu) kazandırır ve ana mekaniği destekler.

---

## Kim neyi yaptı?

| Parça | Yapan | Ne yapıyor? |
|---|---|---|
| `MI_Virus`, `bInfected`, `SetInfected`, tıklama/değişim kilidi | **Ben (elle)** | Bloğu virüslü/temiz yapar; virüslüyse tıklanmaz ve 2 sn'lik değişime girmez |
| `InfectRandom` + timer (6 sn) | **Ben (elle)** | Rastgele bir blok seçer; seçimi `Pick` yerel değişkenine kaydeder (pure Random node tuzağı) ve uygunsa virüsler |
| `GetNeighbor`, `SpreadVirus`, `SpreadTimer` | **Claude** | `GetNeighbor`: Satır = Index / Size, Sütun = Index % Size ile 4 komşunun index'ini bulur, grid dışıysa −1 döner. `SpreadVirus`: virüslü bloklardan birini ve bir yönü rastgele seçip komşuyu virüsler |
| SpreadVirus timer (3 sn), EndGame'e timer temizleme | **Ben (elle)** | |
| `CountInfected`, `CureNeighbors`, `CheckVirusLimit`, BreakMatched/CountdownTick bağlantıları | **Claude** | Virüsleri sayar; kırılan bloğun 4 komşusundaki virüsü temizler (+10); 8 virüste oyunu bitirir |
| HUD `txtVirus` + UpdateHud satırı | **Ben (elle)** | "Virüs: X/8" |
| Aşı (ilk sürüm): `VaccineCharges`, `bVaccinated`, `UseVaccine`, E tuşu, `txtVaccine` | **Claude** | E → hak > 0 ve aşı aktif değilse: hak −1, 4 sn boyunca `SpreadVirus` çalışmaz *(sonradan değiştirildi)* |
| Aşı (son sürüm): `bVaccineMode`, `ApplyVaccine`, `CancelVaccineMode`, Block'ta `bImmune` / `MakeImmune` | **Claude** (tasarım benim) | E → aşı modu; tıklanan kart temizlenir ve 5 sn bağışık olur |

---

## Claude ile çalışma şekli

Her seferinde aynı düzeni uyguladım:
1. Unreal'da **Save All**, ilgili Blueprint sekmelerini kapat (açık sekmedeki eski kopyanın diske yazılmasını önlemek için; H03'te Event Tick'in kaybolması bu yüzdendi).
2. Prompt'ta: "Mevcut node'lara dokunma, önce planı anlat, onayımı bekle, bitince compile et, kaydet, commit at, *Ne yaptım* listesi yaz."
3. Planı okuyup kendi tasarımımla karşılaştırdım, sonra onayladım.
4. Sonucu Play ile test ettim.

### Örnek prompt (GetNeighbor + SpreadVirus)
> GetNeighbor(Index, Dir) → Neighbor: Row = Index / Size, Col = Index % Size. Dir 0 sağ, 1 sol, 2 alt, 3 üst; grid dışıysa −1. SpreadVirus: bGameOver veya bBreaking ise çık; virüslü blokların index'lerini topla; rastgele bir tanesini ve rastgele bir yönü seç (Random node'ları pure olduğu için sonuçlarını yerel değişkene kaydet); komşu geçerli, virüssüz ve seçili değilse SetInfected **fonksiyonunu** çağır (değişkeni doğrudan set etme).

---

## Doğrulama

| Test | Sonuç |
|---|---|
| Her 6 sn'de rastgele bir blok morarıyor, "V" yazıyor | ✅ |
| Virüslü blok tıklanmıyor, rastgele değişime girmiyor | ✅ |
| Virüs yalnızca sağ/sol/üst/alt komşulara yayılıyor (çapraz yok, kenardan karşıya atlamıyor) | ✅ |
| Virüslü bloğun yanında eşleşme kırınca virüs temizleniyor, puan artıyor | ✅ |
| "Virüs: X/8" sayacı canlı güncelleniyor; 8'de "VİRÜS KAZANDI" | ✅ |
| *(İlk sürüm)* E → "Aşı: 1  AKTİF"; 4 sn boyunca yayılma olmuyor | ✅ |
| *(Son sürüm)* E → "HEDEF SEÇ"; tıklanan virüslü kart temizleniyor, 5 sn yeşil çerçeveyle bağışık kalıyor; sağ tık iptal ediyor | ✅ |
| 2 hak bitince E hiçbir şey yapmıyor | ✅ |
| Süre bitince ya da "VİRÜS KAZANDI"da bütün timer'lar duruyor | ✅ |

---

## Claude'un yaptığı hatalar ve sınırları (kendi raporlarından)

- **Paralel çağrı:** CLAUDE.md'deki "araç çağrılarını tek tek yap" kuralına iki kez uymadı; bunu "Ne yaptım" listesinde kendisi belirtti. Sorun çıkmadı.
- **Pure bayrağı:** GetNeighbor'ı pure yapamadı (araç bu ayarı değiştiremiyor). Fonksiyon exec'li bırakıldı; davranış aynı.
- **Okuma aracı yanıltıcı:** `read_graph_dsl` bazı pinleri (örn. AND'in 3. girişi) göstermedi. Claude bunu fark edip bağlantıları `get_node_infos` ile tek tek doğruladı.
- **Node önbelleği:** PlayerController, BP_PuzzleGrid'deki yeni `UseVaccine` event'ini ilk başta göremedi; Claude farklı bir arama yoluyla çözdü.
- **Benim fark ettiğim:** Claude'un bir uyarısı sayesinde EndGame'e InfectTimer/SpreadTimer temizleme adımını eklemeyi unuttuğumu gördüm (oyun bitince virüs çıkmaya devam ediyordu); düzelttim.

---

## Vize ile H05 lab'ının ayrılması

**Sorun:** Vize mekaniklerini H05 lab'ının Blueprint'lerine (BP_PuzzleGrid, BP_PuzzleBlock vb.) eklediğim için L_H05_Bulmaca da virüslü açılıyordu. H05 lab'ını gösterirken vizeyi göstermek istemedim.

| Adım | Yapan | Ne yapıldı? |
|---|---|---|
| Yedek commit (`9ccad86`) | **Ben** | Ayırmadan önceki çalışan hali kaydettim |
| 5 asset'in kopyalanması ve referansların çevrilmesi | **Claude** | H05 BP'lerini `Vize/Blueprints` altına `BP_Virus*` adıyla kopyaladı. Spawn class'ı, değişken tipleri, fonksiyon parametreleri, Cast/Get Actor Of Class node'ları, Create Widget ve GameMode'un Controller class'ı yeni asset'lere çevrildi. L_Vize_Bulmaca'da Grid actor'ü ve GameMode Override değiştirildi. |
| Test ve commit | **Ben** | Vize level'ını Play ile test edip commit attım |
| H05'in geri alınması | **Ben** | Unreal kapalıyken `git checkout h05-lab -- Content/23020021023/H05`; geri gelen NewMap.umap'i `git rm` ile sildim |

**Claude'un karşılaştığı engel:** Unreal MCP'de değişken tipini değiştiren bir araç yoktu. Tek yol değişkeni silip yeni tiple yeniden eklemekti, ama bu o değişkeni kullanan tüm node'ları da sildi. Claude durdu ve bana üç seçenek sundu (script ile yeniden kur / editör UI otomasyonu / elle yap). Ben script'i seçtim ve şu şartı koydum: "Kaydetmeden önce her BP'yi H05 orijinaliyle bağlantı bağlantı karşılaştır, compile hatası/uyarısı sıfır olmadan kaydetme."

**Sonuç:**
- Yaklaşık 50 node orijinal konumlarına yeniden kuruldu. Grid'in 17, Block'un 5 graph'ında bağlantılar H05 ile birebir aynı çıktı.
- **Tek yapısal fark:** Block'taki `Grid` değişkeninin "Expose on Spawn" ayarı silinip yeniden eklemede kayboldu. Bunun yerine CreateBlock'ta spawn'dan sonra bir **Set Grid** node'u eklendi. Davranış aynı.
- Claude yolda iki yan etkiyi kendisi fark edip düzeltti: yeniden eklenen parametrenin `Block1` adını alması ve "A/B/C/V" metinlerinin H05'in localization anahtarlarını kopyalaması.
- Vize asset'lerinden H05'e kalan tek referans 4 H05 materyali (MI_Copper vb.).

**Doğrulama:** L_H05_Bulmaca'da Virüs/Aşı satırı ve mor blok yok. L_Vize_Bulmaca'da virüs, temizleme ve aşı çalışıyor.

**Öğrendiğim:** Bir haftanın lab'ını vize için doğrudan değiştirmek yerine baştan ayrı bir kopya üzerinde çalışmalıydım. Git etiketi (`h05-lab`) sayesinde lab'ı tek komutla geri alabildim.

---

## Kural değişikliği ve görsel iyileştirmeler (ayırmadan sonra)

### Kural değişikliği: seçili kart da virüs kapabilir
Test sırasında virüsün **seçili kartlara hiç bulaşmadığını** fark ettim. Oyuncu iki kartı seçip bekleterek onları koruyabiliyordu. Kuralı değiştirdim: **virüs seçili karta da bulaşır ve o kartın seçimi düşer.**
- Claude, `DeselectBlock` fonksiyonunu eklerken önemli bir şey buldu: kart tıklaması bir **DoOnce** ile kilitleniyor. Sadece `SetSelected(false)` çağrılsaydı, temizlenen kart bir daha seçilemezdi. Bu yüzden DoOnce'ı da sıfırlayan `MakeSelectable` kullanıldı.

### Görsel aşamalar (hepsi yalnızca `Vize` klasöründe)

| Aşama | Ne yapıldı | Benim kararım / düzeltmem |
|---|---|---|
| Kart görünümü | `M_Card`: yuvarlak köşeli kart, çerçeve, materyal içinde çizilen semboller (daire/üçgen/kare/virüs), alt şerit. Unlit. 5 renk instance'ı | İlk sürümde daire oval ve üçgen yan çıktı, renkler soluktu. Eksen hatasını ve renk paletini ben bildirdim |
| Virüs efekti | Virüslü kart nabız gibi parlıyor. Bulaşınca büyüyüp, temizlenince küçülüp geri dönen "pop" animasyonu | İki hatayı plan aşamasında yakaladım: (1) Grid'in `bBreaking` koşulu yüzünden temizlenme animasyonu hiç oynamayacaktı, kartın kendi `bDying` bayrağı kullanıldı; (2) fare kartın üstündeyken kart büyük kalabilirdi, `bHovered` eklendi |
| Seçim ve flip | Seçili kart kendi rengini ve sembolünü koruyor, çerçevesi parlıyor (Dynamic Material Instance). Kırılan kartlar kendi sembolleriyle parlayıp küçülüyor. Kartlar soldan sağa dönerek açılıyor | Kırılma görünümünün yeni seçim görünümüyle tutarlı olmasını ve flip'in X yerine Y ekseninde olmasını ben istedim |
| Arka plan + HUD | Koyu lacivert arka plan, yarı saydam HUD panelleri, oyun sonu karartması, aşı aktifken camgöbeği yazı. Debug "OYUN BİTTİ" yazısı kaldırıldı | Karanlık arka plan otomatik pozlamayı bozup her şeyi soldurdu. Sabit pozlama (PostProcessVolume) önerdim |

### Aşının yeniden tasarımı ve kazanma ekranı
Projeyi bitirince objektif bir değerlendirme yaptım ve iki zayıflık buldum:
1. **Aşı pasifti.** 2 × 4 sn, 60 saniyelik oyunun sadece 8 saniyesiydi ve oyuncuya bir karar vermiyordu ("bas ve bekle").
2. **Kazanma durumu yoktu.** Süre bitince sadece "OYUN BİTTİ" yazıyordu.

**Çözüm:** Aşıyı **hedefli** yaptım. Artık oyuncu **hangi karta** aşı yapacağına karar veriyor: virüslü kartı hemen mi temizlesin, yoksa virüsün önündeki temiz kartı mı korusun? Süre bitince de virüs 8'in altındaysa "HAYATTA KALDIN!" ve puan gösteriliyor.

- Plan aşamasında Claude, bağışık kartın her 2 sn'deki rastgele değişimde yeşil görünümünü kaybedeceğini fark etti ve RandomizeBlocks'un da bağışık kartı atlamasını ekledi.
- Ben de oyun aşı modu açıkken biterse HUD'da "HEDEF SEÇ" yazısının kalacağını fark ettim; EndGame'e modu kapatma adımı eklendi.
- Eski `bVaccinated` değişkeni ve 4 sn'lik bekleme mantığı tamamen silindi.

**Doğrulama:** E ile mod açılıyor; virüslü kart temizlenip yeşil çerçeve alıyor; virüslerin ortasındaki bağışık kart enfekte olmadı; "HAYATTA KALDIN!" ve "VİRÜS KAZANDI" ekranları doğru çıkıyor.

### Claude'un bulduğu hatalar
- **H05'ten gelen bir hata:** Fare karttan çekilince kart eski boyutuna dönmüyordu (OnEndCursorOver yanlış ölçeğe set ediyordu). Vize kopyasında düzeltildi; H05 lab teslim haliyle bırakıldı.
- **InfectTimer:** EndGame'de InfectTimer temizlenmiyordu (kopyalama sırasında kaybolmuş olabilir). Ben "daha önce eklemiştik, kontrol et" deyince Claude eksikliği doğruladı ve ekledi.

### Sınırlar
- Unreal MCP'de Timeline'ın kendi değişkenine erişim olmadığı için Claude Timeline'ı sadece "her kare tetikleyici" olarak kullandı ve süreyi elle hesapladı.
- Claude PIE ekran görüntüsünü çoğu zaman alamadı; görsel kontrollerin hepsini ben oyunda yaptım.
- Bir kez editör grafik katmanında (D3D12) çöktü. Claude çökmeden önce kaydetmişti, iş kaybı olmadı.

## Hoca geri bildirimi sonrası güncelleme (16 Kasım)

**Geri bildirim:** Ders sırasında hocama gösterdim. "Seviye sistemi gibi değil ama süre azalabilir, farklı zorluklar eklenebilir; aşının akıcılığı hakkında bir şeyler yapılabilir" dedi.

**Tasarım kararlarım:** Oyunu durduran bir tur/seviye sistemi yerine **kesintisiz zorlaşma** seçtim. Sayıları ben belirledim: oyun 60 sn kalıyor, her 10 sn'de virüs çıkma süresi 0,5 sn azalıyor (6 → 5,5 → … → 3,5), en düşük sınır 3 sn, yayılma 3 sn'de sabit. İlk önerim "6 → 5 → 5 → 4 → 4 → 3" idi; bu durumda bazı 10 saniyelerde hızlanma olmadan "hızlandı" yazısı çıkacağını fark edince her seferinde 0,5 azalmaya geçtim. Aşı için: zaten yeşil çerçeve aşının işe yaradığını gösteriyordu; eksik olan **hedef seçerken** geri bildirimdi.

**Bu bölümü Claude Code kullanmadan, elle yaptım.** Claude'u (sohbet) "öğretmen modu"nda kullandım: önce bana soru sordu, ben cevapladım, yanlışlarımı düzeltti, sonra node node yönlendirdi.

| Parça | Ne yapıyor? |
|---|---|
| `InfectInterval` (Float, 6,0) | Virüs çıkma süresi. BeginPlay'deki timer artık sabit 6 yerine bunu kullanıyor |
| `SpeedUp` | InfectTimer'ı durdurur → `InfectInterval = Max(InfectInterval − 0,5, 3)` → timer'ı yeni süreyle yeniden kurar → yeni handle'ı **InfectTimer'a kaydeder** → HUD'da uyarıyı gösterir |
| CountdownTick bağlantısı | `TimeLeft <= 0` Branch'inin **False** kolunda: `TimeLeft % 10 == 0` ise SpeedUp, sonra Check Virus Limit |
| W_VirusHUD: `txtSpeedUp` + `SpeedUpShake` animasyonu + `ShowSpeedUp` event'i | Virüs renginde "VİRÜS HIZLANDI!" yazısı görünür olur, titrer, 1,5 sn sonra gizlenir |
| BP_VirusBlock hover | Aşı modundaysa (`Grid → bVaccineMode`) fare üstündeki kartın `EmissiveStrength` parametresi 0,6 olur; fare çıkınca **koşulsuz** 0'a döner |

**Öğrendiklerim ve düzelttiğim hatalar:**
- Çalışan bir timer'ın süresi değiştirilemiyor; durdurup yeniden kurmak gerekiyor. İlk denememde yeni handle'ı InfectTimer'a **bağlamamıştım**; bu halde EndGame eski handle'ı durduracak ve oyun bitince virüs çıkmaya devam edecekti.
- `SET InfectInterval` kutusuna önce 0,5 yazmıştım ("0,5 yap"); doğrusu eski değerden 0,5 çıkarmak.
- Alt sınır için **Max**, üst sınır için **Min** kullanılır (ilk cevabım Min'di).
- SpeedUp'ı önce yanlışlıkla "süre bitti" yolundaki Check Virus Limit'in önüne bağladım; doğru yer "süre devam ediyor" (False) kolu. Sıra da önemli: önce SpeedUp, sonra Check Virus Limit, böylece virüs 8'e ulaşırsa EndGame **en son** çalışıp timer'ı kesin durduruyor. False kolunda `TimeLeft > 0` zaten garanti olduğu için ayrıca kontrol gerekmiyor.
- Parlama için çerçeve rengi veya `Selected` yerine `EmissiveStrength`'i seçtim, çünkü ona başka hiçbir sistem (seçim, virüs, bağışıklık) dokunmuyor; fare çıkınca güvenle 0'a dönülebiliyor. Söndürmede Branch kullanmadım: tıklayınca aşı modu kapandığı için Branch olsaydı kart parlak kalırdı.
- `Delay` latent bir düğüm olduğu için fonksiyon içinde kullanılamıyor; bu yüzden uyarıyı HUD'da bir Custom Event (`ShowSpeedUp`) ile yaptım.

**Doğrulama (Play):** Süre 50, 40, 30, 20, 10'da "VİRÜS HIZLANDI!" çıkıp titriyor; virüsler giderek sıklaşıyor; HAYATTA KALDIN / VİRÜS KAZANDI sonrası yeni virüs çıkmıyor; Message Log'da hata yok. Normal oyunda karta gelince kart sadece büyüyor, aşı modunda ayrıca parlıyor, fare çekilince ya da tıklandıktan sonra sönüyor.

**Commit'ler:** `250ebe8` (zorluk artışı), `c263c4f` ("VİRÜS HIZLANDI!" uyarısı), `d6a782d` (kart parlaması).

## Blueprint yorumları (20 Kasım)

BP_VirusGrid fonksiyonlarına (GetNeighbor, SpreadVirus, CureNeighbors, DeselectBlock, ApplyVaccine, SpeedUp, EndGame, CountdownTick'teki hızlanma bölümü) ve W_VirusHUD'daki ShowSpeedUp'a renkli Comment kutuları ekledim (mor: virüs, yeşil: aşı, turuncu: zorluk, siyah: oyun sonu).
- **Yorum metinlerini** Claude (sohbet) yazdı; içerikleri önceden birlikte doğruladığımız fonksiyon açıklamalarına dayanıyor.
- **Claude Code + Unreal MCP** ile yerleştirmeyi denedim. Araçlar Comment kutusu oluşturabiliyor ama başlık metnini yazamıyordu; Claude Code hiçbir şeyi değiştirmeden durdu ve bunu bildirdi.
- Bu yüzden **kutuları elle ekledim** (node'ları seç → C → başlık, renk, Font Size 18, Show Bubble When Zoomed). Node'ların mantığına, bağlantılarına ve konumlarına dokunulmadı.

## Kendi değerlendirmem
Fikri, tasarım tablosunu ve virüs görünümü/ortaya çıkışı kısmını kendim kurdum. Satır/sütun hesabı gerektiren ve çok node tutan fonksiyonları (slaytta AreInLine için önerildiği gibi) Claude'a kurdurdum, ardından node'ları okuyup ne yaptıklarını yukarıdaki tabloda açıkladım. Claude'un tablosunu ve "yaptım" demesini değil, Play testini kanıt olarak kabul ettim.
