# ThirdPersonForClaude

Ogrenci: Eray Cocuk - 23020021023
Ders: Dijital Oyun Gelistirme Projesi IV

## Proje
- Unreal Engine 5.8, Third Person sablonu, sadece Blueprint. C++ kodu yazma.
- Donem boyunca tek proje. Her hafta Content/23020021023/HXX/ klasoru (Blueprints, Data, Materials, Maps).
- Yeni asset'leri /Game/23020021023/ altinda, o haftanin klasorunde olustur.
- Isimler: BP_, M_, MI_, E_, L_, IA_, IMC_, W_

## Kurallar
- Degisiklikten once kullaniciya ne yapacagini anlat ve onay al.
- Her degisiklikten once ve sonra git commit yapilir.
- Bir asset'i silmeden veya tasimadan once sor.
- Commit mesajlari kisa ve net olsun: "Claude: 5x5 kup grid eklendi".
- Binaries, Intermediate, Saved, DerivedDataCache klasorlerine dokunma.
- Her gorevin sonunda "Ne yaptim" listesi yaz: hangi araclari kullandin, neyi degistirdin veya degistirmedin.

## Calisma dongusu
1. Unreal'da Save All
2. Claude oncesi commit
3. Claude'a iste, onayla
4. Compile, Play, Output Log ile kontrol
5. Begendiysen commit, begenmediysen geri al

## Unreal MCP ipuclari
- Sik kullanilan toolset'ler: SceneTools (level, find_actors, actor ekleme/silme), ActorTools (transform, etiket, component), ObjectTools (property okuma/yazma, once list_properties cagir), BlueprintTools.
- Cok sayida actor uzerinde islem yaparken ProgrammaticToolset.execute_tool_script kullan, once get_execution_environment cagir.
- find_actors ile Outliner sayisi farklidir: Outliner motorun yonettigi actor'leri gizler (ChaosDebugDrawActor, GameplayDebuggerPlayerManager, BuoyancyManager, AbstractNavData, DefaultPhysicsVolume, Brush, WorldDataLayers). Outliner sayisi sorulursa hangilerini cikardigini belirt.
- Arac cagrilarini paralel degil tek tek yap.