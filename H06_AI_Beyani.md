# Yapay Zekâ Kullanım Beyanı – H06

**Öğrenci:** Eray Çocuk – 23020021023
**Ders:** Dijital Oyun Geliştirme Projesi IV
**Proje:** ThirdPersonForClaude (UE 5.8) – `Content/23020021023/H06/`
**Level'lar:** `H06/Maps/L_H06_Iletisim` (lab), `H06/Maps/L_H06_ClaudeDene` ("Claude ile Dene")
**Araçlar:** Gemini (Bölüm 1), Claude (sohbet, Bölüm 2 yönlendirme ve kontrol), Claude Code + Unreal MCP (Debug alıştırması ve "Claude ile Dene")
**Lab'ın teslim edilen hali:** `h06-lab` git etiketi

---

## Kim neyi yaptı?

| Bölüm | Yapan | Yapay zekânın rolü |
|---|---|---|
| **Bölüm 1** (slayt 1–39): BP_PressurePlate, BP_Lamp, BP_Door, level kurulumu, Test 1 | **Ben (elle)** | **Gemini** adımları açıkladı. Node'ları ben kurdum. |
| **Bölüm 2** (slayt 39–65): BPI_Interact, BP_InteractableBase, BP_Lever, BP_Chest, BP_MessageBoard, BP_H06GameMode, BP_H06PlayerController (TryInteract), Test 2 | **Ben (elle)** | **Claude (sohbet)** slaytlara bakarak adımları verdi ve her adımdan sonra gönderdiğim ekran görüntülerini kontrol etti. |
| **Debug alıştırması** (slayt 66) | **Claude Code** hataları kurdu ve geri aldı, **gözlemleri ben yaptım** | Her maddede önce plan, sonra onayım, sonra değişiklik. Play'i ben oynadım, Message Log'u ben okudum. |
| **Claude ile Dene** (slayt 67) | **Claude Code** | 3 odalı level'ı kurdu, Cast sorusunu cevapladı. Play testi ve hata tespiti benim. |

---

## Bölüm 2'de yakalanan hatalar (Claude sohbet ile)

| Hata | Nasıl fark edildi | Düzeltme |
|---|---|---|
| BP_InteractableBase'te `DisplayName` değişkeni yerine Unreal'ın hazır **Get Display Name** fonksiyonu kullanılmıştı | Ekran görüntüsünde düğümün `Object` girişi vardı | Değişkenin getter'ı ile değiştirdim |
| GameMode değişince **karakter hareket etmedi** | Play testi | UE 5.8 şablonunda girdi eşlemeleri (`IMC_Default`, `IMC_MouseLook`) `BP_ThirdPersonPlayerController`'da ekleniyor. `BP_H06PlayerController`'ın parent'ını ona çevirdim (**reparent**). Bu, bu haftanın kalıtım konusunun bir örneği oldu. |

---

## Debug alıştırması (slayt 66)

**Çalışma şekli:** Claude Code'a "her maddeyi tek tek yap, önce planı anlat, onay bekle, değişiklikten sonra Play'e basmamı bekle, gözlemimi al, sonra `git restore` ile geri al ve MCP ile doğrula, commit atma" dedim.

| # | Ne bozuldu | Gözlemim | Neden |
|---|---|---|---|
| 1 | Level'da `BP_Lamp` → **Plate = None** | Soldaki lamba plakaya çıkınca yanmadı, diğeri yandı. Oyun çökmedi. Message Log: **"Accessed None trying to read property Plate in BP_Lamp_C"** ×2 (Bind Event to On Plate Pressed / Released) | Lamba BeginPlay'de boş bir nesnenin dispatcher'ına abone olmaya çalıştı. Hata yalnızca o instance'ı etkiledi. |
| 2 | `BP_PressurePlate › UpdateState`: **!= silindi** | Küp sağ plakadayken sağ plakaya çıkınca kapı **tek plakayla** açıldı. İnince açık kaldı. Sol plakadan inince lamba **sönmedi**. | != "durum değişti mi?" kontrolüydü. Onsuz plaka değişiklik olmadan tekrar "Pressed" yayınladı (sayaç şişti). Plaka boşalınca Branch False koluna gittiği için **OnPlateReleased hiç çağrılmadı**. |
| 3 | `BP_Door › PlateReleased`: **Set PressedCount (−1) silindi** | Kapı ilk basışta açıldı, inince kapandı. Sonra **bir daha hiç açılmadı**. Lambalar normal çalıştı. | Sayaç yalnızca arttı (1→2→2→3→3→4). Açılma koşulu `PressedCount == Plates.Length` olduğu için 2 geçilince bir daha sağlanmadı. Kapanma `bOpen`'a baktığı için çalışmaya devam etti. |
| 4 | `BP_Lever`: **Call to Parent silindi** | Kola E: "Etkilesim: Kol" yazısı **çıkmadı**, kapı açıldı. Sandığa E: yazı çıktı. | Child'daki override parent'ın Interact kodunu ezdi. BP_Chest'te Call to Parent durduğu için o etkilenmedi. |
| 5 | `BP_MessageBoard`: **Bind Event to On Opened silindi** | Kapı açıldı, tabela **değişmedi**. Message Log'da **hiç hata yok**. | Tabela kapıya abone olmadı. Dinleyicisiz dispatcher çağrısı hata değildir, bu yüzden Madde 1'in aksine log'da iz bırakmadı. En zor bulunan hata türü. |

### Süreçte ortaya çıkanlar
- **Bölüm 1'de gizli hata:** Madde 2'yi planlarken Claude Code, `UpdateState`'teki ikinci Branch'in **Condition pininin bağlı olmadığını** (sabit true) tespit etti. Bu yüzden plaka boşalınca da `OnPlatePressed` çağrılıyordu ve `OnPlateReleased` hiç çalışmıyordu. Bölüm 1'i Gemini yardımıyla yaparken bu bağlantıyı atlamışım; Test 1'de inme durumunu tam test etmemiştim. **`Set bPressed` çıkışını Branch #2'ye elle bağladım**, Test 1'i (çık–in, lamba söner, kapı iner) tekrar yaptım. Claude Code dosyayı doğruladıktan sonra benim açık iznimle commit attı: `3f3d4ab`.
- **Reload referansları kopardı:** Madde 2'yi geri alırken `BP_PressurePlate` asset'ini Reload etmek, level'daki plaka instance'larını yeniden oluşturdu ve lamba/kapı referansları bellekte None oldu. Madde 3'ün ilk Play'i boşa gitti. Message Log'daki hataların **hangi BP'den** geldiğine bakarak sebebi bulduk, level'ı yeniden açınca düzeldi.
- **Dosya kilidi:** Madde 3'ü geri alırken `git restore`, Unreal `BP_Door.uasset`'i kilitlediği için iki kez başarısız oldu. Sonraki maddelerde **Unreal'ı tamamen kapat → restore → projeyi aç** yöntemine geçtik. Bu yöntemle hiç referans kopmadı.

---

## Claude ile Dene (slayt 67)

### Prompt (özet)
> Yeni bir level oluştur (`L_H06_ClaudeDene`), `L_H06_Iletisim`'e dokunma. X ekseni boyunca 1500 cm aralıklı 3 oda kur. Her odada 2 BP_PressurePlate, 2 BP_Lamp, 1 BP_Door, 1 küp (Simulate Physics açık). Her lambanın Plate'ine kendi plakasını, her kapının Plates dizisine kendi odasındaki 2 plakayı ata. Room1/2/3 klasörleri. Hiçbir Blueprint'in grafiğine dokunma. Önce planı anlat, onay bekle. Commit atma.

### Sonuç ve yakaladığım hatalar

| # | Claude'un dediği | Play testinde gördüğüm | Sebep / düzeltme |
|---|---|---|---|
| — | Konumları planlarken benim verdiğim sayıların `L_H06_Iletisim`'deki gerçek düzenle uyuşmadığını fark edip sordu | — | Slayttaki düzenli koordinatları seçtim. |
| 1 | "Zemin 8000×8000, 3 odayı kaplıyor" | Karakter **boşluğa düştü** | Zemini taşırken ölçek (8,8,8)'den (1,1,1)'e sıfırlanmış, Claude bunu geri okumadan "kaplıyor" demişti. Ölçek düzeltildi. |
| 2 | "Bütün referanslar doğru" (tablo) | Referanslar doğruydu ama **küpler plakaları basmıyordu**, B lambaları yanmadı, kapılar açılmadı | Place Actors → Shapes → Cube ile konan StaticMeshActor'de **Generate Overlap Events** varsayılan olarak kapalı. Benim `L_H06_Iletisim`'deki BP Cube'umda açık. Sadece 3 küp instance'ında açıldı. |

**Son test:** Oyun başında 3 B lambası yandı. Her odada A plakasına çıkınca **yalnızca o odanın kapısı** açıldı.

### Cast sorusu
> "Bu sistemde Event Dispatcher yerine Cast kullansaydım hangi class'lar birbirine bağımlı olurdu?"

Claude'un cevabının özü: Dispatcher'da bağımlılık **dinleyiciden yayıncıya** doğru (lamba plakayı bilir, plaka lambayı bilmez). Cast'te yön tersine döner: **BP_PressurePlate hem BP_Lamp'ı hem BP_Door'u, BP_Door da BP_MessageBoard'u bilmek zorunda kalır.** Yeni bir dinleyici eklemek için yayıncının kodu değişir ve "dinleyicisiz çağrı hata değildir" esnekliği kaybolur.

**Kendi grafiklerimle karşılaştırma:** Doğru. Slayttaki "dispatcher ile interface mesajını karıştırabilir" uyarısına düşmedi. Bir ekleme: Kol kapıyı dispatcher ile değil **doğrudan referansla** açıyor. E tuşu etkileşimi ise **Interface** (`Interact (Message)`) ile çalışıyor. Bu derste referans, Interface ve Event Dispatcher kullanıldı; Cast yalnızca karşılaştırıldı.

---

## Genel Değerlendirme
- **Claude'un "doğrulandı" demesi kanıt değil, Play testi kanıt.** "Claude ile Dene"de iki kez (zemin, overlap) Claude'un tablosu doğru görünüyordu ama oyun çalışmıyordu.
- Yapay zekâ **benim** hatamı da buldu: Bölüm 1'deki Branch #2 bağlantısı. Düzeltmeyi elle yapıp test ettim.
- Debug alıştırmasında hataları Claude Code kurdu, ama **gözlemleri ve yorumları ben yaptım**. Madde 1 (log'da hata) ile Madde 5 (log'da hiçbir şey yok) arasındaki farkı kendim gördüm.
