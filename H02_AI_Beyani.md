# Yapay Zekâ Kullanım Beyanı – H02

**Öğrenci:** Eray Çocuk – 23020021023
**Ders:** Dijital Oyun Geliştirme Projesi IV
**Proje:** ThirdPersonForClaude (UE 5.8) – Level: `Content/ThirdPerson/Lvl_ThirdPerson`, materyaller: `Content/23020021023/H02/Materials/`
**Araç:** Claude Code + Unreal MCP

Lab 0 kurulumunu (Claude Code + Unreal MCP, Git/LFS, .gitignore, CLAUDE.md, GitHub), H02 dosyalarının taşınmasını ve Lab 2'deki 3 küpü/materyalleri elle yaptım; claude.ai sohbetinden adım adım yönlendirme aldım. Lab 1'de sahne sorgulama, Lab 2'de 5x5 grid ve Lab 3'te açıklatma için Claude Code + Unreal MCP kullandım.

---

## Repodaki H02 izleri (git log'dan)

| Commit | İçerik | Yapan |
|---|---|---|
| `0254408` | "Elle 3 kup": Lvl_ThirdPerson'a 3 küp ve MI_Cube_Red/Green/Blue | Ben (elle) |
| `424f137` | M_Master_Cube | Ben (elle) |
| `6570c7d` | CLAUDE.md'ye Unreal MCP ipuçları | Claude (Co-Authored-By) |
| `90b1974` | H02 materyalleri `Content/23020021023/H02/Materials/` klasörüne taşındı, CLAUDE.md güncellendi | Ben (elle) |

## Lab 1 / Lab 2

Lab 1 — Araç: Claude Code + Unreal MCP (manual mode). Adım: sahnedeki actor'leri sınıflarına göre saydırmak ve PlayerStart konumunu sormak. Prompt: tam metin kayıtlı değil; kısaca "sahnedeki actor'leri say, PlayerStart nerede". Sonuç: 74 actor saydı (SceneTools.find_actors, ActorTools.get_actor_transform); araç adını önce yanlış yazıp "Unknown tool" aldı, sonra kendisi düzeltti. Doğrulama: Outliner 64 gösterdi, fark motorun gizli/sistem actor'lerinden; PlayerStart (0, 0, ≈302) Details ile aynı. Hiçbir şey değiştirilmedi, commit gerekmedi.

Lab 2 — Adım: 3 küp ve Material Instance'ları elle yaptım (0254408, 424f137); ardından Claude'a 5x5 grid kurdurdum. Prompt: tam metin kayıtlı değil; kısaca "5x5 grid oluştur". Sonuç: grid kuruldu, git ile geri aldım. Doğrulama: git status; Unreal'ın Revision Control'ü dosyaları otomatik stage ettiği için ayrıca git restore --staged . gerektiğini fark ettim.

## H02 Lab 3 – Saatli Bomba

DOGP3'te Saatli Bomba projesi yapılmadığı için bu lab uygulanamadı. Bunun yerine aynı soruyu (macro ve function farkı) kendi Blueprint'im üzerinde (H03'teki BP_HealthStation) sordum.

| | |
|---|---|
| **Prompt** | "BP_HealthStation'ı oku. Hiçbir şeyi değiştirme. Gate bir macro, Heal bir function. Gate'i function olarak yazsaydık ne değişirdi, Heal'i macro yapsaydık ne değişirdi?" |
| **Sonuç** | Gate function olamaz: function'ın tek exec girişi vardır ve çağrılar arasında durum (açık/kapalı) tutamaz. Heal macro olabilirdi ve davranışı değişmezdi; ancak macro her kullanıldığı yere kopyalanır, başka Blueprint'lerden çağrılamaz, override edilemez ve debug etmek zorlaşır. |
| **Doğrulama** | Claude bu sırada BP_HealthStation'da yine **kaydedilmemiş bir değişiklik** olduğunu ve Event Tick'in eksik olduğunu bildirdi. Editörde kontrol ettim, uyarı doğruydu. Bağlantıyı düzeltip kaydettim ve Play ile tekrar test ettim. |

---

## Genel Değerlendirme

Claude Code'u sahne sorgulama ve tekrar eden yerleştirme işlerinde kullandım; sonuçlarını her seferinde Outliner, Details ve git status ile kendim kontrol ettim. Kurulum ve elle yapılan adımlar Unreal ve Git'i anlamamı sağladı.
