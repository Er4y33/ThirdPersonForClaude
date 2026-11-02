# Vize Ödevi #1 – Yapay Zekâ Kullanım Beyanı

**Öğrenci:** Eray Çocuk – 23020021023
**Ders:** Dijital Oyun Geliştirme Projesi IV
**Proje:** ThirdPersonForClaude (UE 5.8) – Level: `Content/23020021023/Vize/Maps/L_Vize_Bulmaca`
**Blueprint'ler:** `Content/23020021023/Vize/Blueprints/` (BP_VirusGrid, BP_VirusBlock, BP_VirusController, BP_VirusGameMode, W_VirusHUD)
**Araç:** Claude Code + Unreal MCP (Blueprint okuma/yazma araçları)
**Lab'ın teslim edilen hali:** `h05-lab` git etiketi

---

## Fikir

| | |
|---|---|
| **Ana mekanik: Virüs** | Her 6 sn'de rastgele bir blok virüslenir (mor, "V"). Virüs her 3 sn'de bir sağ/sol/üst/alt komşusuna yayılır. Virüslü blok tıklanamaz ve rastgele değişime girmez. Bir eşleşme kırılınca, kırılan blokların komşusundaki virüsler temizlenir (+10 puan). Virüs sayısı 8'e ulaşırsa "VİRÜS KAZANDI" ile oyun biter. |
| **Yan mekanik: Aşı** | E tuşu virüsün yayılmasını 4 sn durdurur. Oyun başına 2 hak. HUD'da "Aşı: 1  AKTİF" olarak görünür. |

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
| Aşı: `VaccineCharges`, `bVaccinated`, `UseVaccine`, E tuşu, `txtVaccine` | **Claude** | E → hak > 0 ve aşı aktif değilse: hak −1, 4 sn boyunca `SpreadVirus` çalışmaz |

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
| E → "Aşı: 1  AKTİF"; 4 sn boyunca mevcut virüslerin yanına yayılma olmuyor (yalnızca rastgele yeni virüs çıkabiliyor); 4 sn sonra "AKTİF" kalkıyor | ✅ |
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

## Kendi değerlendirmem
Fikri, tasarım tablosunu ve virüs görünümü/ortaya çıkışı kısmını kendim kurdum. Satır/sütun hesabı gerektiren ve çok node tutan fonksiyonları (slaytta AreInLine için önerildiği gibi) Claude'a kurdurdum, ardından node'ları okuyup ne yaptıklarını yukarıdaki tabloda açıkladım. Claude'un tablosunu ve "yaptım" demesini değil, Play testini kanıt olarak kabul ettim.
