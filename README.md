# Minimal Puzzle — ilk modül

Kaynak dosyaları için [minimal-puzzle.zip](./minimal-puzzle.zip) arşivini indirip çıkarın.

Unity 6000.6.7f1 ile hazırlanan yerel 2D mobil bulmaca iskeleti.

## Açılış

Unity Hub'dan bu klasörü açın. `Assets/_Project/Scenes/Game.unity` sahnesini açıp Play'e basın.
İlk içe aktarmada ProjectSetup, sahne ve prefab henüz yoksa otomatik oluşturur.
Var olan Game sahnesini sonraki açılışlarda değiştirmez.

## Hazır olanlar

- ScriptableObject ile 5×5 başlangıç verisi ve 6×6 teknik test verisi.
- GameManager, GridView, CellView sorumluluk ayrımı.
- UI tabanlı tahta, fare/dokunma seçimi, sıfırlama ve boyut değiştirme.
- Dikey ekran, Canvas ölçekleme ve Screen.safeArea uyumu.
- Inspector referansları bağlı sahne ve hücre prefab'ı.
- İnternet veya üçüncü taraf SDK gerektirmeyen ilk modül.

`GridTest_6x6` gerçek ikinci bulmaca değildir; tahta oluşturma testidir.
Seçim yapmak çözüm/başarı anlamına gelmez. Renk bağlama, 100 çözülebilir bölüm,
kayıt, ekonomi, reklam, günlük ödül ve kutlamalar henüz uygulanmadı.

## Kontrol

Play sırasında `Minimal Puzzle > Run Grid Checks (Play Mode)` seçeneği
5×5/6×6 üretimini, tıklama zincirini, tek seçimi, sıfırlamayı, tekrar oluşturmayı
ve hücrelerin alana sığmasını kontrol eder. Sonuç `Logs/GridChecks.txt` dosyasına yazılır.
Telefon build'i ve gerçek cihaz testi ayrı aşamadır.

## Klasörler

- `Assets/_Project/Scripts`: çalışma zamanı C# kodları
- `Assets/_Project/Editor`: ilk kurulum ve editör kontrolleri
- `Assets/_Project/Data/Levels`: bölüm verileri
- `Assets/_Project/Prefabs/Grid`: hücre prefab'ı
- `Assets/_Project/Scenes`: Game sahnesi
- `Assets/_Project/Art/UI`: küçük, tekrar kullanılan arayüz sprite'ı

Bu sürüm geçici minimalist arayüz içerir; gönderilen tasarım görsellerinin birebir uygulaması değildir.
İleriki modülde oynanış netleşince bölüm verisi genişletilecektir.

## Adım 1 — gerçek bölüm verileri

100 doğrulanmış bölüm `Assets/_Project/Data/Levels/Generated` altında, veritabanı
`Assets/_Project/Data/Levels/LevelDatabase.asset` içindedir. Üretim/doğrulama menüsü
`Tools > Puzzle` altındadır. Kurulum, algoritma, testler ve eksiksiz kaynaklar:
[Adım 1](Documentation/Adim_1.md). Önceki prototipin sahnesi henüz yeni oynanışa bağlanmadı.
