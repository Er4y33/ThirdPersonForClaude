# Yapay Zekâ Kullanım Beyanı – H04

**Öğrenci:** Eray Çocuk – 23020021023
**Ders:** Dijital Oyun Geliştirme Projesi IV
**Proje:** ThirdPersonForClaude (UE 5.8) – `Content/23020021023/H04/`
**Araç:** Claude Code + Unreal MCP

BP_Watcher, BP_MagnetCoin ve debug alıştırmasını **elle** yaptım. Claude'u yalnızca "Claude ile Dene" adımında kullandım.

---

## Debug alıştırması (Claude kullanılmadı)

CanSeePlayer'daki SET DotValue node'una breakpoint koydum, Dot Product ve Get Distance To çıkışlarına Watch ekledim ve Blueprint Debugger'dan değerleri okudum.

| Konum | Beklenen Dot | Ölçülen Dot | Mesafe | Seen |
|---|---|---|---|---|
| Önden (uzak) | ~1.0 | 0.996 | 1054 cm | False |
| Önden (yakın) | ~1.0 | 0.990 | < 1000 cm | True ("GÖRÜLDÜN!") |
| Yandan | ~0.0 | ~0 | – | False |
| Arkadan | ~−1.0 | −0.891 | – | False |

**Gözlem:** Oyuncu tam önde olsa bile mesafe ViewDistance (1000 cm) değerini aştığında gözcü onu görmedi. Bu, iki koşulun **AND** ile bağlandığını Execution Trace üzerinden gösterdi.

## Claude ile Dene

### 1. ConeDot sorusu (yalnızca okuma)

| | |
|---|---|
| **Prompt** | "Hiçbir şeyi değiştirme. BP_Watcher içindeki ConeDot = 0.707 değeri nereden geliyor? 60°'lik bir görüş konisi için hangi değeri kullanmalıyım? Hesabı adım adım göster." |
| **Sonuç** | Claude, iki birim vektörün Dot değerinin cos θ olduğunu, 0.707'nin cos 45° olduğunu (toplam 90° koni) açıkladı. 60° koni için **cos 30° = 0.866** dedi. Ayrıca "60°" ifadesinin belirsiz olduğunu belirtti: toplam açı 60° ise 0.866, her iki yana 60° ise 0.5. |
| **Doğrulama** | Hesap makinesiyle cos(30°) = 0.8660 ve cos(45°) = 0.7071 değerlerini kontrol ettim. Claude, Get Unit Direction'ın From/To yönünü doğrulamadığını belirtti; bağlantıyı ben kurdum ve doğru (From = gözcü, To = oyuncu). |

### 2. Çembere 8 gözcü yerleştirme

| | |
|---|---|
| **Prompt** | "Açık level'da (0,0) merkezli, 1500 cm yarıçaplı bir çemberin üzerine eşit aralıklarla 8 adet BP_Watcher yerleştir. Gözcüler zeminin üstünde dursun (Z = 0). Her biri çemberin merkezine baksın. 'Watchers' klasörüne koy. Mevcut actor'lere dokunma. Önce planı anlat, onayımı bekle. Bitince level'ı kaydet ve konum/Yaw tablosunu yaz." |
| **Sonuç** | Claude önce yalnızca okuma yaptı ve plan sundu (Yaw = θ + 180°). Pivotun nerede olduğunu bilmediğini söyleyip sordu; ben pivotun tabanda olduğunu bildirdim. Onaydan sonra 8 gözcüyü yerleştirdi, transformları tek tek geri okuyarak doğruladı, yalnızca level'ı kaydetti ve commit attı (`19c76f1`). |
| **Doğrulama** | 8 Yaw değerini kendim hesapladım: 180, −135, −90, −45, 0, 45, 90, 135. Tablo birebir aynıydı. Play + F8 ile yukarıdan baktım: 8 gözcü çemberin üzerinde ve zeminde, burunları ve konileri merkeze dönük. Oyuncuyu gören iki gözcü kırmızıya döndü. |
| **Not** | Claude, klasör taşıma çağrılarını CLAUDE.md'deki "tek tek çağır" kuralına aykırı olarak paralel gönderdiğini kendisi belirtti. Mevcut gözcüye ve diğer klasörlere dokunmadı. |

---

## Teslim öncesi ek (23 Kasım): "GOZCU" yazısı

PDF'teki örnek görüntüde gözcünün üstünde "GOZCU" yazısı vardı. BP_Watcher'a eklemek çemberdeki 8 gözcüde de yazı çıkaracağı ve teslim edilmiş Blueprint'i değiştireceği için yazıyı Claude Code + Unreal MCP ile **level'a ayrı bir Text Render Actor** olarak ekledim (Tabela_Gozcu, "Gozcu" klasörü).
- Claude Code PlayerStart'a göre Yaw 0 önerdi. Viewport'ta gözcünün önünden (PDF'teki görünüm) baktığımda yazı **ayna gibi ters** çıktı; Yaw 180 yaptırdım.
- Rotasyonu değiştirirken araç tabelanın konumunu (0,0,0)'a sıfırladı; Claude Code bunu geri okumada kendisi fark edip konumu düzeltti.
- Hiçbir Blueprint'e dokunulmadı; yalnızca level kaydedildi.

---

## Genel Değerlendirme
- Slayttaki ders bu haftada da geçerliydi: **Claude'un tablosu bir iddia, level ise kanıt.** Tabloyu kendi hesabımla ve yukarıdan çektiğim görüntüyle karşılaştırdım.
- Prompt'a "zeminin üstüne (Z = 0)" ekleyerek slayttaki örnekte yaşanan "gözcüler havada kaldı" sorununu önledim.
- Claude, emin olmadığı noktaları (pivot, From/To yönü) açıkça belirtti.
