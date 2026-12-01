# Alışkanlık Takibi

Günlük alışkanlıklarını gerçek miktarlarla (bardak, sayfa, dakika, km...) takip eden, tek dosyalık bir web uygulaması.

## Özellikler

- Ad girerek giriş, 6 adımlık tanıtım ve kurulum
- Alışkanlığa göre otomatik birim ve hedef (su: bardak, kitap: sayfa ve hangi kitap, spor: dakika...)
- Günde tek kayıt, seri ve son 7 gün görünümü, geçmiş listesi
- Düzenleme ve silme
- Son saat ve isteğe bağlı sosyal medya molası cezası (gönüllü sayaç, kabul etmek zorunda değilsin)
- Düzenlenebilir avatar ve seri ile açılan kıyafetler
- Saatlik değişen motivasyon sözleri
- Arkadaş kodu ile arkadaş ekleme ve seri skor tablosu
- Açık ve koyu mod

## Yayınlama (GitHub Pages)

1. Bu klasördeki `index.html` ve `README.md` dosyalarını GitHub'da yeni bir depoya yükle.
2. Depoda Settings, Pages bölümüne gir.
3. Source olarak "Deploy from a branch" seç, branch olarak `main` ve klasör olarak `/ (root)` seç, Save'e bas.
4. Birkaç dakika sonra `https://KULLANICIADIN.github.io/DEPOADI/` adresinden herkes açabilir.

## Bilmen gerekenler

- Tüm veriler (alışkanlıklar, kayıtlar, avatar, ad) kullanıcının kendi tarayıcısında saklanır. Hesap ya da sunucu yoktur. Tarayıcı verisini silen kişi kayıtlarını kaybeder.
- Arkadaş ekleme sunucusuz çalışır: herkesin bir arkadaş kodu vardır, kodu birbirinize gönderip yapıştırarak eklenirsiniz. Skor tablosunda arkadaşın serisi ve bugünkü durumu, kodun oluşturulduğu andaki hâliyle görünür. Güncellemek için yeni kod göndermek gerekir.
- Canlı meydan okumalar ve kullanıcı adının benzersizliği bir sunucu ister, bu sürümde yoktur. İki kişi aynı kullanıcı adını seçebilir, arkadaşlar cihaz kimliğiyle ayrılır.
- Sosyal medya cezası telefondaki uygulamaları kısıtlamaz, yalnızca bir geri sayım ekranı açar. Gerçek kısıtlama için telefonun Ekran Süresi (iPhone) ya da Dijital Denge (Android) ayarı kullanılmalıdır.
- Yazı tipi Google Fonts'tan yüklenir. İnternet yoksa sistem yazı tipine döner.
