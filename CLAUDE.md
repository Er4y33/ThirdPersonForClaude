# ThirdPersonForClaude

Ogrenci: Eray Cocuk - 23020021023
Ders: Dijital Oyun Gelistirme Projesi IV

## Proje
- Unreal Engine 5.8, Third Person sablonu
- Claude Code + Unreal MCP ile calisma laboratuvari

## Kurallar
- Degisiklikten once kullaniciya ne yapacagini anlat ve onay al.
- Her degisiklikten once ve sonra git commit yapilir.
- Content/ altindaki asset'leri silme veya tasima, once sor.
- Commit mesajlari kisa ve net olsun: "Claude: 5x5 kup grid eklendi".
- Binaries, Intermediate, Saved, DerivedDataCache klasorlerine dokunma.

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
