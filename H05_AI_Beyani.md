# Yapay Zekâ Kullanım Beyanı – H05

**Öğrenci:** Eray Çocuk – 23020021023
**Ders:** Dijital Oyun Geliştirme Projesi IV
**Proje:** ThirdPersonForClaude (UE 5.8) – `Content/23020021023/H05/` (Level: `L_H05_Bulmaca`)
**Teslim edilen hali:** `h05-lab` git etiketi (`c960f37`)
**Araç:** Claude Code (Claude Opus 5.5) + Unreal MCP

Bölüm 1'i ve Bölüm 2'yi, Claude Code'un yazdığı üç fonksiyon dışında, elle kurdum; lab boyunca claude.ai sohbetinden adım adım yönlendirme aldım. Claude Code'u yalnızca AreSameType, AreInLine ve RefillBlocks fonksiyonları için kullandım.

---

## Elle yapılan adımlar (git log'dan)

| Commit | İçerik |
|---|---|
| `eb4b772` | Bulmaca kurulumu (adım 1–5 kısmi) |
| `ae6ff2e` | BP_PuzzleBlock AssignBlockType |
| `64becdd` | Blok tıklama ve hover |
| `1837dd9` | Bölüm 1 tamam, 4x4 grid |
| `1df6a43` | HUD widget ve BreakBlock |
| `34da04d` | Adım 10: UpdateHud, ClearSelection, EndGame, CreateGrid |

## Claude ile: AreSameType, AreInLine, RefillBlocks

| | |
|---|---|
| **Araç** | Claude Code + Unreal MCP (BlueprintTools) |
| **Adım** | Claude öncesi kayıt (`187b5c6`) → Claude 3 fonksiyonu `BP_PuzzleGrid`'e ekledi (`8ad9dce`) → Bölüm 2'yi tamamladım (`c960f37`: BP_PuzzleGrid ve BP_PuzzlePlayerController değişti) |
| **Prompt** | Slayttaki prompt'u kullandım: "BP_PuzzleGrid'e üç fonksiyon ekle: AreSameType(A,B,C int) → Same bool; AreInLine(A,B,C int) → InLine bool (lo=Min, hi=Max; yatay: index/Size aynı ve hi−lo=2; dikey: index%Size aynı ve hi−lo=2×Size; yatay OR dikey); RefillBlocks() (ActiveBlocks'taki her index için CreateBlock(index/Size, index%Size), sonra ActiveBlocks'ı temizle, bBreaking=false, RandomizeTimer'ı Unpause). Mevcut node'lara dokunma, önce planı anlat, onayımı bekle. Bitince compile et, kaydet, 'Ne yaptım' listesi yaz." |
| **Ne üretti** | `BP_PuzzleGrid` içinde üç fonksiyon: `AreSameType`, `AreInLine`, `RefillBlocks`. AreSameType: üç bloğun BlockType'ı eşit mi (A=B ve B=C). AreInLine: üç index aynı satırda ardışık mı (index/Size aynı, hi−lo=2) ya da aynı sütunda alt alta mı (index%Size aynı, hi−lo=2×Size). RefillBlocks: kırılan blokların yerine aynı konumlara yeni blok oluşturur, seçim listesini temizler, kırılma kilidini kaldırır ve rastgele değişim zamanlayıcısını devam ettirir. Claude bir yöntem işe yaramayınca (return node, % operatörü) başka yoldan çözdü ve bölmenin tamsayı bölmesi olduğunu ayrıca kontrol etti; parametreleri bir kez kurala aykırı şekilde paralel gönderdiğini kendisi belirtti. |
| **Neyi ben düzelttim** | Claude'un üç fonksiyonunda düzeltme gerekmedi; slayttakiyle karşılaştırdım. Bölüm 2'nin geri kalanını (CheckMatch, BreakMatched, BlockSelected güncellemesi, CountdownTick, BeginPlay timer'ları, sağ tık) claude.ai sohbetinden adım adım yönlendirmeyle elle kurdum. Test sırasında bulunan hataları düzelttim: AddUnique'e Block Type yerine Grid Index; BreakMatched'te GET index'ine Array Element; ClearSelection'da CLEAR'a Blocks yerine ActiveBlocks; Set Timer Return Value'larının SET RandomizeTimer/CountdownTimer'a bağlanması; HUD widget'ının SET Hud'a bağlanması. |
| **Nasıl doğruladım** | Claude'un planını slaytla karşılaştırıp onayladım, üç fonksiyonu Unreal'da açıp okudum, compile hatasızdı. Play testleri: HUD'da puan ve süre görünüyor ✅; yatay ve dikey üçlü kırılıyor, puan 30 ✅; çapraz üçlü kırılmıyor ✅; araya bir blok atlayan üçlü kırılmıyor ✅. Sağ tıkın yalnızca ilk seferde çalışması ve sürenin eksiye düşmesi testte ortaya çıktı, yukarıdaki düzeltmelerle giderildi. |

---

## Genel Değerlendirme

- Satır/sütun hesabı gerektiren ve çok node tutan fonksiyonları (slaytta AreInLine için önerildiği gibi) Claude'a kurdurdum.
- Claude'un kurduğu fonksiyonları okuyup slaytla karşılaştırmak ve kendi kurduğum kısımlardaki bağlantı hatalarını testle bulmak, akışın nasıl çalıştığını anlamamı sağladı.
