# ThirdPersonForClaude

Ogrenci: Eray Cocuk - 23020021023
Ders: Dijital Oyun Gelistirme Projesi IV (DOGP4)
Motor: Unreal Engine 5.8, Third Person sablonu. Windows.

## Proje
- Donem boyunca tek proje. Lab'lar (H02-H06, Vize) Blueprint ile yapildi.
- Final: C++ + Blueprint (hocanin kurali). Temel mantik C++'ta; Blueprint'in kolay oldugu yerlerde Blueprint. Ayrinti: "C++ ve Blueprint" bolumu.
- Ogrenci isi: `Content/23020021023/` altinda, her hafta ayri klasor: H02 ... H06, Vize.
- Haftalik klasor icinde ihtiyaca gore: `Blueprints/`, `Maps/`, `Materials/`, `Data/`, `UI/`.
- Yeni asset'leri `/Game/23020021023/<o haftanin klasoru>/` altinda olustur. Baska haftanin klasorune dokunma.
- Isimler: BP_, BPI_, M_, MI_, E_, L_, IA_, IMC_, W_
- Proje acilisinda `Vize/Maps/L_Vize_Bulmaca` acilir.
- Sablon dosyalari (`ThirdPerson/`, `Characters/`, `Input/`, `LevelPrototyping/`): sadece oku, degistirmeden once sor.

## C++ ve Blueprint
- Hangisi nerede:
  - C++: oyun kurallari, hesap, durum yonetimi, cok yerde kullanilan temel siniflar (base class), performans isteyen donguler.
  - Blueprint: mesh/materyal/ses secimi, level'a ozel baglantilar, UI (W_), Timeline, ince ayar degerleri, hizli prototip.
  - Kalip: C++ base class -> Blueprint child (BP_). Degerler BP'den ayarlanir.
  - Emin degilsen once bana sor, iki secenegi kisaca karsilastir.
- Kaynak kod: `Source/ThirdPersonForClaude/`. Haftaya gore alt klasor ac (ornek: `Source/ThirdPersonForClaude/Final/`).
- Ilk C++ sinifi eklenirken proje C++ projesine donusur (`Source/`, `.uproject` Modules, `.Build.cs`). Bunu yapmadan once sor.
- Sinif onekleri: A (Actor), U (UObject/Component), F (struct), E (enum), I (interface). Dosya adi onek olmadan: `VirusGrid.h` -> `AVirusGrid`.
- Blueprint'e acilacaklar: `UPROPERTY(EditAnywhere, BlueprintReadWrite, Category="...")`, `UFUNCTION(BlueprintCallable)`; BP'de override icin `BlueprintImplementableEvent` / `BlueprintNativeEvent`.
- Derleme:
  - Sadece .cpp icinde fonksiyon govdesi degistiyse: Live Coding (Ctrl+Alt+F11) yeterli.
  - .h degistiyse (yeni UPROPERTY/UFUNCTION, yeni sinif): Unreal'i kapat, IDE'den derle, projeyi ac.
  - Derlemeyi ben yaparim; hata ciktisini sana getiririm. Hata cozerken ilk hatadan basla.
- Mevcut Blueprint'i C++'a tasimadan once sor; once C++ parent yazilir, BP reparent edilir, Play ile test edilir.
- Yorumlar ve degisken adlari Ingilizce, commit mesajlari Turkce (ASCII).

## Belgeler (kok klasor)
- `OKUBENI.md`: level listesi ve tuslar. Yeni level eklenince tabloyu guncelle.
- `HXX_AI_Beyani.md`, `VIZE_AI_Beyani.md`: haftalik yapay zeka beyani. Ben yazarim; sen sadece istenirse taslak cikar.
- `VIZE_FIKIR.md`: vize oyununun kurallari.
- Teslim edilen lab hali git etiketiyle isaretlenir: `h05-lab`, `h06-lab` gibi. Etiketleri tasima veya silme.

## Kurallar
- Degisiklikten once ne yapacagini anlat ve onay al.
- Commit'i ben atarim. Sen ancak acik iznimle commit at. Mesaj kisa: "Claude: 5x5 kup grid eklendi".
- Asset silmeden, tasimadan veya yeniden adlandirmadan once sor.
- "Claude ile Dene" gibi yeni bir gorevde yeni level olustur, mevcut haftalik level'lara dokunma.
- Dokunma: `Binaries/`, `.vs/`, `*.sln`, `Intermediate/`, `Saved/`, `DerivedDataCache/`, `Content/Developers/`, `Content/Collections/`.
- Her gorevin sonunda "Ne yaptim" listesi yaz: hangi araclari kullandin, neyi degistirdin, neyi degistirmedin.

## Dogrulama
- "Dogrulandi" deme; Play testini ben yaparim. Play testi kanittir, senin tablon degil.
- Bir degeri yazdiktan sonra geri oku (transform, olcek, property). Ornek: zemin tasinirken olcek (1,1,1)'e sifirlanmisti.
- Shapes > Cube ile konan StaticMeshActor'de Generate Overlap Events varsayilan olarak kapali. Plaka/tetik varsa ac.
- Hata ararken Message Log'a ve hatanin hangi BP'den geldigine bak. Dinleyicisiz dispatcher cagrisi log'a dusmez.

## Calisma dongusu
1. Unreal'da Save All
2. Claude oncesi commit (ben)
3. Claude'a iste, planini onayla
4. Compile, Play, Output Log / Message Log ile kontrol
5. Begendiysem commit, begenmediysem geri al

## Geri alma (onemli)
- Unreal acikken `git restore` .uasset dosyalarinda kilit yuzunden basarisiz olur.
- Yontem: Unreal'i tamamen kapat -> `git restore` -> projeyi ac.
- Asset'i editorde Reload etme: level'daki instance referanslari bellekte None olur. Gerekirse level'i yeniden ac.

## Unreal MCP ipuclari
- Sunucu: `.mcp.json` -> `http://127.0.0.1:8000/mcp`. Unreal editor acik degilse araclar calismaz; once bunu soyle.
- Sik kullanilan toolset'ler: SceneTools (level, find_actors, actor ekleme/silme), ActorTools (transform, etiket, component), ObjectTools (property okuma/yazma, once list_properties cagir), BlueprintTools.
- Cok sayida actor uzerinde islem yaparken ProgrammaticToolset.execute_tool_script kullan, once get_execution_environment cagir.
- find_actors ile Outliner sayisi farklidir: Outliner motorun yonettigi actor'leri gizler (ChaosDebugDrawActor, GameplayDebuggerPlayerManager, BuoyancyManager, AbstractNavData, DefaultPhysicsVolume, Brush, WorldDataLayers). Outliner sayisi sorulursa hangilerini cikardigini belirt.
- Arac cagrilarini paralel degil tek tek yap.
- Yeni GameMode/PlayerController yaparken parent'i `BP_ThirdPersonPlayerController` olsun; girdi eslemeleri (IMC_Default, IMC_MouseLook) orada ekleniyor.
