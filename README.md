# DodgeDPI — sürümler

DodgeDPI, Android'de DPI (derin paket incelemesi) engellemesini aşmaya yardım eden bir uygulamadır. Bu depo yalnızca uygulamanın **imzalı sürümlerini** barındırır; kaynak kod ayrı bir depodadır.

## Kurulum

1. [Son sürüm](../../releases/latest) sayfasından `DodgeDPI-<sürüm>.apk` dosyasını telefona indir.
2. Dosyayı aç; Android "bilinmeyen kaynaklardan yükleme" izni isterse bu kaynak için izin ver.
3. Uygulamayı aç ve ilk açılış adımlarını izle.

Önceki deneme sürümü ("Geçit") kuruluysa önce onu kaldır: farklı bir anahtarla imzalandığı için üzerine kurulamaz.

## Güncellemeler

Uygulama açılışta `releases/latest/download/update.json` dosyasına bakar. Yeni sürüm varsa bir güncelleme kartı gösterir; APK indirilir, SHA-256 özeti ve imza sertifikası doğrulandıktan sonra kurulur.

İmza sertifikasının SHA-256 parmak izi:

```
A2:96:C1:50:3C:9B:05:5C:73:4C:44:7A:7C:D6:A6:C6:62:50:E7:D5:B2:5F:C2:66:CF:59:4A:A3:04:B4:18:00
```
