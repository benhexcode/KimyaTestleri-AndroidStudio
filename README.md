# Kimya Testleri – Android Studio Projesi

9, 10 ve 11. sınıf kimya test oyunlarını tek uygulamada toplayan WebView tabanlı projedir (çevrimdışı, açık tema).

## Android Studio'da açma
File > Open > `KimyaTestleri` klasörü > Sync. `local.properties` yoksa Android SDK yolunu `sdk.dir=...` ile tanımlayın.

## .aab oluşturma
Build > Generate Signed App Bundle / APK > Android App Bundle > release.
R8 açıktır; karartma haritası (mapping) .aab içine otomatik eklenir.

## Play Store için
- `applicationId "com.kimya.testoyunu"` değerini kendi benzersiz paket adınızla değiştirin.
- Her yeni yüklemede `versionCode` değerini artırın.
- Keystore dosyanızı ve şifrelerinizi yedekleyin.

## İçerik
`app/src/main/assets/`: `index.html` (ana menü) ve konu test sayfaları (`kimya9_tema1.html` ...).
