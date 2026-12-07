# DOGP4 – Eray Çocuk (23020021023)

Unreal Engine 5.8 · Sadece Blueprint · Tüm çalışmalar `Content/23020021023/` altında.
Proje açılınca **Vize Ödevi** level'ı (`L_Vize_Bulmaca`) açılır.

## Vize Ödevi #1 – `Vize/Maps/L_Vize_Bulmaca`
| Tuş | İşlev |
|---|---|
| Sol tık | Kart seç (3 aynı kart, aynı hat → kırılır) |
| E | Aşı modu (hedef seç) |
| Sağ tık | Aşı modunu iptal (hak harcanmaz) |

- **Ana mekanik – Virüs:** Kartlar virüslenir, 3 sn'de bir komşuya yayılır; yanında eşleşme kırılınca temizlenir (+10). 8 virüs → "VİRÜS KAZANDI".
- **Yan mekanik – Aşı:** 2 hak. Tıklanan kart virüslüyse temizlenir (+10); her durumda 5 sn bağışık olur.
- **Zorluk:** Her 10 sn'de virüs daha sık çıkar ("VİRÜS HIZLANDI!").
- Ayrıntılar: `VIZE_FIKIR.md`, `VIZE_AI_Beyani.md`

## Lab'lar
| Hafta | Level | İçerik |
|---|---|---|
| H02 | `ThirdPerson/Lvl_ThirdPerson` | Elle yerleştirilen 3 küp (materyaller `H02/Materials`) |
| H03 | `H03/Maps/L_H03_AkisParkuru` | Akış kontrolü parkuru (Istasyonlar klasörü; kalkan/silah karakterde: Q, F) |
| H03 | `H03/Maps/L_H03_GanimetSandigi` | Seed'li ganimet sandıkları + Claude ile 10 sandık (Sandiklar) |
| H04 | `H04/Maps/L_H04_GozcuMiknatis` | Gözcü, mıknatıslı coin'ler + Claude ile 8 gözcü (Watchers) |
| H05 | `H05/Maps/L_H05_Bulmaca` | Bulmaca oyunu (lab hali, `h05-lab` etiketi) |
| H06 | `H06/Maps/L_H06_Iletisim` | Basınç plakası odası, kol/sandık (E), tabela |
| H06 | `H06/Maps/L_H06_ClaudeDene` | Claude ile kurulan 3 oda |
| H10 | `H10/Maps/L_H10_Chaos` | Chaos simülasyon alanı: piramit, zıplayan top (PM_H10_Ziplak), sarkaç (Physics Constraint), kırılabilir duvar (GC_Duvar), BP_H10Top, BP_H10Karakter (F: top at, R: ragdoll). Bölüm 5 (pelerin) yapılmadı. |

Her haftanın yapay zekâ kullanım beyanı kök klasörde: `H02_AI_Beyani.md` … `H10_AI_Beyani.md`.
