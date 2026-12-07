# Yapay Zekâ Kullanım Beyanı – H10

**Öğrenci:** Eray Çocuk – 23020021023
**Ders:** Dijital Oyun Geliştirme Projesi IV
**Proje:** ThirdPersonForClaude (UE 5.8) – `Content/23020021023/H10/`
**Level:** `H10/Maps/L_H10_Chaos`
**Araçlar:** Claude Code (Claude Opus 5.5) + Unreal MCP (sahne ve Blueprint kurulumu, commit'ler), Claude (sohbet: planı PDF'e karşı kontrol, adım rehberliği)
**Kapsam:** Bölüm 1–4. Bölüm 5 (pelerin) yapılmadı.

---

## Kim neyi yaptı?

| İş | Yapan | Yapay zekânın rolü |
|---|---|---|
| Klasörler, `L_H10_Chaos`, `PM_H10_Ziplak` | **Ben (elle)** | — |
| 5 malzeme (`M_H10_Turuncu/Mavi/Sari/Yesil/Kirmizi`) | **Claude Code** | Base Color = Constant3Vector, Roughness 0.5. Renk adları slayttan (slayt 18); RGB değerleri Claude'un önerisi, ben onayladım. |
| Sahne: piramit (10 küp), zıplayan top, sarkaç (tavan + top + Physics Constraint), duvar | **Claude Code** | Ölçekler, sarkaç ve top konumları slayttan (slayt 20–28); piramit koordinatları ve duvar konumu Claude'un önerisi, ben onayladım. Claude her actor'ün değerlerini geri okudu. |
| Fracture Mode: `GC_Duvar` (Uniform 20), Damage Threshold | **Ben (elle)** | — |
| `BP_H10Top` (slayt 36–39) | **Claude Code** | Bileşenler, BeginPlay (Life Span + Impulse), On Component Hit → Cast → Crumble Active Clusters → Falloff Radial Force |
| `BP_H10Karakter`, `BP_H10GameMode`, World Settings (slayt 43–50) | **Claude Code** | TopAt (F), RagdollAc (R), Default Pawn Class, GameMode Override |
| Bütün Play/Simulate testleri | **Ben** | — |
| Planı PDF'e karşı kontrol, adım rehberliği | **Claude (sohbet)** | Claude Code'a verdiğim prompt'ları slaytlarla karşılaştırdı. |

**Commit'ler** (Claude Code, benim açık iznimle): `390c3da` Bölüm 1–3, `5e27295` debug temizliği, `48cb6c6` Bölüm 4.

---

## Hata ayıklama: duvar kırılmıyordu

| Belirti | Teşhis | Sebep / çözüm |
|---|---|---|
| Play'de top duvara çarpıp sekiyordu, `GC_Duvar` kırılmıyordu | Claude Code ayarları geri okudu: Hit düğümü `Top` bileşenine bağlıydı, Hit Events açıktı, GC Dynamic ve Simulate Physics açıktı; ayarlarda hata yoktu. Hit'in arkasına, Cast'in başarısız pinine ve Crumble'ın sonrasına geçici **Print String** ekledi. | Output Log'da hiç HIT yazısı çıkmadı. Claude (sohbet) Outliner'a bakmamı önerdi; **BP_H10Top level'da yoktu.** Level'a koyunca duvar kırıldı. Debug düğümleri sonra silindi, bağlantılar eski haline getirildi (`5e27295`). |

---

## Süreçte ortaya çıkanlar
- **Vector × Float:** Unreal MCP, Multiply düğümünün B pinini Float'a çeviremedi. Claude `× 2500` ve `× 120` işlemlerini Vector × (2500, 2500, 2500) ve Vector × (120, 120, 120) olarak kurdu; sonuç aynı.
- **F çakışması:** Claude, Bölüm 4'ü planlarken parent `BP_ThirdPersonCharacter`'da (H03, Silah) zaten bir **Keyboard F** olayı olduğunu tespit etti. F'yi korumayı seçtim; Play'de top atma çalıştı.
- **Pitch işareti:** Kapsam dışı domino denemesinde ilk taş için "Pitch 15°, devrilme +X" istedim. Claude, Unreal'da +15'in taşı −X'e yatıracağını söyledi ve −15 kullandı; yönü yatay iz (trace) ile ölçerek doğruladı. Domino kapsam dışı olduğu için 20 taşı sonra sildirdim.
- **Şablon dosyası:** Domino silindikten sonra `git status`'ta `BP_ThirdPersonCharacter.uasset` değişmiş görünüyordu. Bu oturumda Claude o dosyayı yalnızca okumuştu. Büyük ihtimalle Save All, child BP derlenince kirlenen parent'ı da kaydetti. Unreal'ı kapattım, Claude `git restore` ile hem bu dosyayı hem level'ı commit haline döndürdü.

---

## Genel Değerlendirme
- Claude Code'a her adımda önce plan yazdırdım ve onay verdim. Renk adları, ölçekler, sarkaç ve top konumları slayttan; RGB değerleri, piramit koordinatları ve duvar konumu Claude'un önerisiydi, ben onayladım.
- Claude Code ayarları geri okuyup "doğru" dedi, ama duvar yine kırılmadı. Output Log'da HIT yazısı çıkmayınca Claude (sohbet) Outliner'a bakmamı önerdi ve BP_H10Top'un level'da olmadığını gördüm. **Play testi kanıt, tablo değil.**
- Fracture (GC_Duvar) ve fizik ayarlarının oyundaki etkisini Simulate/Play ile kendim test ettim.
