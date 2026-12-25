# Reims-Go Türkçe dil paketi

[Reims-Go](https://github.com/Nwflower/Reims-Go) için topluluk tarafından hazırlanan Türkçe (tr-TR) dil paketi. Ana pencereyi, sistem tepsisini, macOS yükleme rehberini ve komut satırını Türkçeleştirir.

> Community Turkish (tr-TR) language pack for Reims-Go: main window, system tray, macOS install guide and CLI. Locale-only L1 plugin; it contains no executable code and requests no permissions.

## Kurulum

1. Bu deponun Releases sayfasından `.zip` dosyasını indirin.
2. Reims-Go’da **Plugins › Import plugin** ile dosyayı seçin ve eklentiyi etkinleştirin.
3. **Preferences › Language** altından **Türkçe**’yi seçin.

Reims-Go 0.3.0 veya üzeri gerekir. Pakette bulunmayan yeni metinler İngilizce görünür.

## Çeviri kuralları

- macOS menü adları Apple’ın Türkçe belgelerini izler: Disk İzlencesi, Ayarlama Yardımcısı, Görüntü › Tüm Aygıtları Göster, GUID Bölüntü Haritası.
- “Host” ana makine, “guest” konuk, “runtime” çalışma zamanı, “image” imaj olarak çevrilir.
- Reims, Guest Tools, OpenCore, QEMU, komutlar ve dosya adları çevrilmez.
- Kesme işareti olarak `’` kullanılır. Düz `'`, ICU ileti biçiminde kaçış karakteridir.

## Bilinen sınırlar

- “Diğer Giriş Yapma Seçenekleri › Daha Sonra Ayarla” adımının Türkçe macOS’teki tam karşılığı henüz gerçek bir kurulumda doğrulanmadı.
- Yerleşik eklentilerin açılır liste seçenekleri (örneğin pano eşitleme yönü) dil paketleriyle çevrilemediği için İngilizce kalır.

## Denetleme ve paketleme

```powershell
reims-go plugin locale check ./plugin | Out-Host
reims-go plugin doctor ./plugin | Out-Host
reims-go plugin pack --out dist/community.lang.tr-tr-1.0.0.zip ./plugin | Out-Host
```

Çeviriler, Reims-Go’nun `778e6c4` sürümündeki İngilizce metinlerden hazırlandı.

## Lisans

Apache-2.0. Kaynak metinler Reims-Go projesine aittir.
