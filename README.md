# The Curse of Monkey Island · Türkçe dublaj

Guybrush’ın bir espriden önce duraksadığı anı Türkçede nasıl koruruz? Wally’nin kendinden emin görünmeye çalışırken sesinin titremesini nasıl duyururuz? Bu gönüllü proje, *The Curse of Monkey Island*’ı Türkçe oynarken karakterlerin mizahını, ritmini ve duygusunu korumayı amaçlıyor.

## Amacımız

Bu proje, bu oyunu bir gün Türkçe seslerle oynama hayaliyle başladı. Yerel denemeler bunun teknik olarak mümkün olduğunu gösterdi. Geriye kalan iş ise tek kişinin kulağına ve mizah anlayışına bırakılamayacak kadar büyük. Bu yüzden projeyi çevirmenlerin, seslendirmeyle ilgilenenlerin, yazılımcıların ve oyunu sevenlerin birlikte yürüteceği bir çalışmaya dönüştürmek istiyoruz.

Üç şeye özen gösteriyoruz.

- **Espri Türkçede de çalışsın.** Sözcükleri aktarmak yetmiyor. Şakanın zamanı ve karakterin niyeti de korunmalı.
- **Emeğe saygı gösterelim.** Oyunun, çevirilerin ve seslerin sahipleri var. Kısa bir örnek video dışında oyundan içerik paylaşmıyoruz.
- **Ne yaptığımızı açıkça söyleyelim.** Neyin denendiğini, neyin eksik kaldığını ve nerede yapay zekâ kullanıldığını yazıyoruz.

**Durum · Yerel, oynanabilir prototip.** Açılış filmi ve ilk bölümdeki ambar sekansı için bir deneme hazırlandı. Denemedeki Türkçe sesler oyuncu kaydı değil, yapay zekâyla üretildi. Henüz indirilebilir yama, ses paketi veya herkese açık kurulum aracı yok. Bu ilk paylaşım, çalışmayı anlatıyor ve katkı verecek kişiler için küçük görevler öneriyor.

[Katkı rehberi](CONTRIBUTING.md) · [Yol haritası](ROADMAP.md) · [Açık konular](https://github.com/cagdarts/monkey-island-tr-voice-localization/issues)

## Örnek çalışma

https://github.com/user-attachments/assets/74cf341a-63be-4feb-8468-b2fec57bec1e

Video görünmüyorsa [buradan indirebilirsin](https://github.com/cagdarts/monkey-island-tr-voice-localization/raw/ornek-video/monkey-island-turkce-ornek.mp4) (28 saniye, 2 MB).

Guybrush ve Wally'den dört replik, önce İngilizce orijinali, sonra Türkçesi. Bu bir ara sonuç, bitmiş bir dublaj değil. Türkçe sesler yapay zekâyla üretildi, oyuncular Türkçe kayıt yapmadı. Sahneler karşılaştırma için düzenlendi.

Hangisi daha iyi oturmuş, hangisi kulağını tırmalıyor? [Konulara](https://github.com/cagdarts/monkey-island-tr-voice-localization/issues) yaz, birlikte iyileştirelim.

## Neler denendi?

| Alan | Yerel prototipteki sonuç |
| --- | --- |
| Envanter | İki konuşma paketinde 8.076 benzersiz kayıt saptandı. Ara sahneler ayrıca değerlendiriliyor. |
| Açılış | 31 konuşma bloğu 54 Türkçe ses parçasıyla hazırlandı. Üç sözsüz tepki korundu. Film ayrı bir test ortamında baştan sona oynatıldı ve 54 parçanın hepsinin çaldığı doğrulandı. |
| Ambar ve bağlantılı sahneler | 595 benzersiz oyun repliği ve geminin batış sahnesinde 5 konuşma parçası Türkçeleştirildi. 27 tepki ve efekt özgün hâliyle bırakıldı. |
| Oyun içi deneme | Ambara girişteki beş Türkçe repliğin hem normal hem zor modda oyun motorunda çaldığı doğrulandı. |

Konuşma paketlerindeki 8.076 kaydın 595’i için Türkçe ses hazırlandı **(yaklaşık %7,4)**. Bu oran yalnızca benzersiz kayıtları sayıyor. Ara sahneler, oynama süresi, çeviri emeği ve dinleme testleri ayrı izleniyor. İki diskte de bulunan kayıtlar bir kez sayıldı.

## Bir replik nasıl hazırlanıyor?

1. **Bağlamı buluyoruz.** Kimin, kime, hangi eylemden sonra konuştuğunu ve esprinin nerede olduğunu belirliyoruz.
2. **Türkçeyi sesli düşünüyoruz.** Altyazı ile oyuncunun söyleyeceği metni ayrı ele alıyoruz. Gerekirse cümleyi kısaltıyor, vurgu ve duraksamaları işaretliyoruz.
3. **Adayları karşılaştırıyoruz.** Yerel prototipteki sesleri VoxCPM2 adlı yapay zekâ modeliyle ürettik. Karakterlere yaklaşmak için birçok replikte oyundaki sesleri referans aldık. Örnek videodaki dört replik dışında bu sesleri burada paylaşmıyoruz. Topluluk çalışmasında açıkça izin verilmiş seslerle ilerlemeyi hedefliyoruz. Ara sahnelerde konuşmayı müzikten ayırmak için Kim Vocal 2 kullandık.
4. **Süreyi ve sesi denetliyoruz.** Replik sahneye sığıyor mu, ses patlıyor mu, gereksiz boşluk var mı diye bakıyoruz. Sorunlu okumaları yeniden ele alıyoruz.
5. **Oyunda sınıyoruz.** macOS’te ScummVM ile ayrı bir oyun kopyası ve ayrı kayıt klasörü kullanılıyor. Özgün ağız hareketi verisi korunuyor.

Ambar denemesindeki 600 Türkçe sesin süresi hedeflenen süreyle aynı. Bir cümle yine de mekanik duyulabilir, bir hece yutulabilir veya bir espri yanlış yerde bitebilir. Bütün konuşma dalları oynanmadı. Türkçeye özel ağız hareketleri üretilmedi. En çok desteğe ihtiyaç duyduğumuz alanlardan biri bu ayrıntıları dinleyerek değerlendirmek.

## Nasıl katkı verebilirim?

Tek bir cümle yazman bile yeter. Oyuna, yazılım bilgisine veya bir ses modeline ihtiyacın yok.

| Neyle ilgileniyorsun? | Şöyle başlayabilirsin |
| --- | --- |
| Çeviri ve mizah | Kendi yazdığın kısa bir espriyi iki farklı uzunlukta söyle. |
| Seslendirme ve yönetmenlik | Bir cümlenin alaycı ve tedirgin hâlinin nasıl okunacağını tarif et. |
| Oyun testi | Bir konuşmayı sınarken nelere bakacağını listele. |
| Ses ve yazılım | Yutulmuş bir heceyi veya uzun bir sessizliği nasıl yakalayacağını anlat. |

[Açık konulardan](https://github.com/cagdarts/monkey-island-tr-voice-localization/issues) hoşuna gidenin altına yaz. Kararsızsan neyle ilgilendiğini anlatan [yeni bir konu](https://github.com/cagdarts/monkey-island-tr-voice-localization/issues/new) aç, birlikte bakalım.

## Paylaşım sınırları

Bu bağımsız bir hayran çalışmasıdır. Oyunun yapımcıları veya yayıncısıyla resmî bir bağlantısı yoktur. Oyunun adı, karakterleri ve içeriği hak sahiplerine aittir. Mevcut Türkçe altyazı çalışması için Zeragorn’a teşekkürler.

Örnek video dışında burada oyun dosyası, mevcut çeviri metinleri, oyuncu sesleri, ses taklitleri veya model dosyaları yok. Sen de kendi yazdıklarınla katıl, yeter. İleride bir araç yayımlarsak oyun verilerini kullanıcının kendi kopyasından, kendi bilgisayarında okumasını planlıyoruz.

## Lisans

- **Metinler ve belgeler** [CC BY 4.0](https://github.com/cagdarts/monkey-island-tr-voice-localization/blob/main/LICENSE) ile paylaşılıyor. Kaynak gösterip değişiklikleri belirterek kullanabilir, uyarlayabilirsin.
- **Kod** eklendiğinde [MIT](https://github.com/cagdarts/monkey-island-tr-voice-localization/blob/main/LICENSE-CODE) ile paylaşılacak. Şu an depoda kod yok.

Bu lisanslar yalnızca projeye ve katkı verenlere ait özgün metin ile kodu kapsar. Oyuna, karakterlerine, mevcut çevirilere veya oyuncu seslerine dair hiçbir hak vermez. Örnek video ve gönüllü ses kayıtları da bu lisansların dışında. Gönüllü seslerin izinlerini ayrıca konuşacağız.
