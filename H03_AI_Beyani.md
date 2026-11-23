# Yapay Zekâ Kullanım Beyanı – H03

**Öğrenci:** Eray Çocuk – 23020021023
**Ders:** Dijital Oyun Geliştirme Projesi IV
**Proje:** ThirdPersonForClaude (UE 5.8) – `Content/23020021023/H03/`
**Araç:** Claude Code + Unreal MCP (unreal-mcp, 127.0.0.1:8000)

Lab 1 ve Lab 2'deki tüm Blueprint'leri **elle** kurdum ve test ettim. Claude'u yalnızca açıklama, kontrol ve sandık yerleştirme adımlarında kullandım.

---

## Lab 1 – Akış Kontrolü Parkuru

| | |
|---|---|
| **Adım** | Parkur elle tamamlandıktan sonra `BP_HealthStation` Claude'a açıklatıldı. |
| **Prompt** | "BP_HealthStation Blueprint'inin Event Graph'ını ve Heal fonksiyonunu oku. Hiçbir şeyi değiştirme. Gate node'u burada ne işe yarıyor, Open/Close/Enter pinlerine ne bağlı ve can neden 100'ü geçmiyor?" |
| **Sonuç** | Claude Gate'in görevini, Open/Close bağlantılarını ve Min ile 100 sınırını doğru açıkladı. Ayrıca **Event Tick'in Gate Enter'a bağlı olmadığını ve Heal'in DeltaSeconds girişinin 0 olduğunu** tespit etti. |
| **Doğrulama** | İlk başta itiraz ettim, çünkü editörde bağlantıyı görüyordum. Ancak değişiklikler **kaydedilmemişti**; kaydedilmiş asset'te bağlantı gerçekten yoktu. Event Tick'i yeniden ekleyip kaydettim ve Play ile can dolumunu (50 → 100) test ettim. |
| **Not** | Claude hiçbir dosyayı değiştirmedi ve bunu "Ne yaptım" listesinde belirtti. Bir aracının (read_graph_dsl) yanıltıcı sonuç verdiğini, diğer araçla kontrol ettiğini de açıkça yazdı. **Ders:** Claude'a sormadan önce Save All yapılmalı. |

## Lab 2 – Ganimet Sandığı

### a) 10 sandık yerleştirme

| | |
|---|---|
| **Prompt** | "L_H03_GanimetSandigi level'ına BP_LootChest'ten 10 instance yerleştir. X = 800, Y ekseninde -1350'den başlayarak 300 cm aralıkla. Seed 1–10, label'lar LootChest_Seed1 … LootChest_Seed10, Outliner'da 'Sandiklar' klasörü. Önce ne yapacağını anlat, onayımı bekle." |
| **Sonuç** | Claude önce yalnızca okuma yaptı ve level'daki mevcut 5 sandığı fark etti. Onlara dokunmadan bir plan sundu, onay aldıktan sonra tek bir script ile 10 sandığı yerleştirdi, ikinci bir script ile doğruladı ve yalnızca level'ı kaydetti. Commit: `150f58b`. |
| **Doğrulama** | Elle koyduğum Seed 3 sandığını iki ayrı oyunda açtım; ikisinde de sonuç aynı: **Balta (Common) 14 → Kılıç (Common) 11 → Balta (Rare) 20**. Bu sonuç slayttaki Seed 3 örneğiyle de birebir aynı. Claude'un yerleştirdiği LootChest_Seed3 de aynı sonucu verdi. |

### b) RollRarity açıklaması

| | |
|---|---|
| **Prompt** | "RollRarity fonksiyonunu oku. Hiçbir şeyi değiştirme. Şanslar gerçekten %60/%30/%10 mu? R yerel değişkeni neden var; Random Float'ı iki karşılaştırmaya doğrudan bağlasaydık ne olurdu?" |
| **Sonuç** | Claude aralık hesabıyla oranları doğruladı. R olmasaydı pure node iki kez hesaplanacağı için oranların **Common %60 / Rare %36 / Legendary %4** olacağını ve stream kaydığı için eşya seçiminin de değişeceğini açıkladı. |
| **Doğrulama** | Hesabı kendim kontrol ettim (0,4 × 0,9 = 0,36; 0,4 × 0,1 = 0,04). Bu değişikliği oyunda denemedim; Claude da denemediğini belirtti. |

---

## Teslim öncesi ek (23 Kasım): İstasyon tabelaları

PDF'te isteğe bağlı olan ("İsterseniz Text Render ile istasyonun adını yazın") istasyon tabelalarını ekledim.

| | |
|---|---|
| **Prompt (özet)** | "Sadece L_H03_AkisParkuru level'ına Text Render Actor ekle; hiçbir Blueprint'e ve mevcut actor'e dokunma. Metinler: CAN ISTASYONU, MATERYAL VITRINI (E), MAYIN (R: yeniden kur), ZORLUK PANELI (1-4), KALKAN (Q) / SILAH (F). Türkçe İ/Ş/Ğ kullanma. Önce planı göster, onayımı bekle." |
| **Sonuç** | Claude Code istasyonların konum ve bounds'larını okuyup plan sundu. Oyuncunun -X'ten +X'e baktığını hesaplayıp Yaw 180 seçti; emin olmadığını söyleyip önce tek tabela ekledi. Ben Play'de düz okunduğunu doğruladıktan sonra kalan 4 tabelayı "Tabelalar" klasörüne ekleyip yalnızca level'ı kaydetti. |
| **Doğrulama** | 5 tabelanın da viewport'ta ve Play'de okunduğunu, istasyonların eskisi gibi çalıştığını kontrol ettim. |
| **Not** | Can İstasyonu'nda mesajın pede basmadan biraz önce çıktığını fark ettim. Claude Code'a yalnızca okuma yaptırdım: Box, pedden sadece 2,5–4 cm büyüktü; asıl sebep karakter kapsülünün yarıçapı. Teslim edilmiş Blueprint'i değiştirmemeye karar verdim. Claude Code 4 MCP çağrısını aynı mesajda gönderdiğini (CLAUDE.md'deki "tek tek" kuralına aykırı) kendisi bildirdi; sonuç etkilenmedi. |

---

## Genel Değerlendirme
- Claude'un açıklamaları büyük ölçüde doğruydu ve iki kez **benim gözden kaçırdığım bir hatayı** yakaladı.
- Bazı MCP araçları (read_graph_dsl) yanıltıcı sonuç verebiliyor. Claude bunu fark edip başka araçla kontrol etti.
- Claude'un her iddiasını **Play testi** ve **git status** ile doğruladım.
- Claude hiçbir asset'i silmedi; yaptığı her değişikliği "Ne yaptım" listesinde yazdı.
