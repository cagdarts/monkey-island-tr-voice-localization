# The Curse of Monkey Island · Türkçe dublaj

Guybrush’ın bir espriden önce duraksadığı anı Türkçede nasıl koruruz? Wally’nin kendinden emin görünmeye çalışırken sesinin titremesini nasıl duyururuz? Bu gönüllü proje, *The Curse of Monkey Island*’ı Türkçe oynarken karakterlerin mizahını, ritmini ve duygusunu korumayı amaçlıyor.

## Amacımız

Bu proje, bu oyunu bir gün Türkçe seslerle oynama hayaliyle başladı. Yerel denemeler bunun teknik olarak mümkün olduğunu gösterdi. Geriye kalan iş ise tek kişinin kulağına ve mizah anlayışına bırakılamayacak kadar büyük. Bu yüzden projeyi çevirmenlerin, seslendirmeyle ilgilenenlerin, yazılımcıların ve oyunu sevenlerin birlikte yürüteceği bir çalışmaya dönüştürmek istiyoruz.

Üç şeye özen gösteriyoruz.

- **Espri Türkçede de çalışsın.** Sözcükleri aktarmak yetmiyor. Şakanın zamanı ve karakterin niyeti de korunmalı.
- **Emeğe saygı gösterelim.** Oyunun, çevirilerin ve seslerin sahipleri var. İzin gerektiren malzemeyi burada paylaşmıyoruz.
- **Ne yaptığımızı açıkça söyleyelim.** Neyin denendiğini, neyin eksik kaldığını ve nerede yapay zekâ kullanıldığını yazıyoruz.

**Durum · Yerel, oynanabilir prototip.** Açılış filmi ve ilk bölümdeki ambar sekansı için bir deneme hazırlandı. Denemedeki Türkçe sesler oyuncu kaydı değil, yapay zekâyla üretildi. Henüz indirilebilir yama, ses paketi veya herkese açık kurulum aracı yok. Bu ilk paylaşım, çalışmayı anlatıyor ve katkı verecek kişiler için küçük görevler öneriyor.

[Katkı rehberi](CONTRIBUTING.md) · [Yol haritası](ROADMAP.md) · [Açık konular](https://github.com/cagdarts/monkey-island-tr-voice-localization/issues)

## Neler denendi?

| Alan | Yerel prototipteki sonuç |
| --- | --- |
| Envanter | İki konuşma paketinde 8.076 benzersiz kayıt saptandı. Ara sahneler ayrıca değerlendiriliyor. |
| Açılış | 31 konuşma bloğu 54 Türkçe ses parçasıyla hazırlandı. Üç sözsüz tepki korundu. Film ayrı bir test motorunda baştan sona oynatıldı ve 54 parçanın tamamı ses çıkışında bulundu. |
| Ambar ve bağlantılı sahneler | 595 benzersiz oyun repliği ve geminin batış sahnesinde 5 konuşma parçası Türkçeleştirildi. 27 tepki ve efekt özgün hâliyle bırakıldı. |
| Oyun içi deneme | Normal ve Mega-Monkey zorluklarında ambara girişteki beş Türkçe replik oyun motorunun ses çıkışında doğrulandı. |

Konuşma paketlerindeki 8.076 kaydın 595’i için Türkçe ses hazırlandı **(yaklaşık %7,4)**. Bu oran yalnızca benzersiz kayıtları sayıyor. Ara sahneler, oynama süresi, çeviri emeği ve dinleme testleri ayrı izleniyor. İki diskte de bulunan kayıtlar bir kez sayıldı.

## Bir replik nasıl hazırlanıyor?

1. **Bağlamı buluyoruz.** Kimin, kime, hangi eylemden sonra konuştuğunu ve esprinin nerede olduğunu belirliyoruz.
2. **Türkçeyi sesli düşünüyoruz.** Altyazı ile oyuncunun söyleyeceği metni ayrı ele alıyoruz. Gerekirse cümleyi kısaltıyor, vurgu ve duraksamaları işaretliyoruz.
3. **Adayları karşılaştırıyoruz.** Yerel deneylerde VoxCPM2 ile sentetik sesler ve oyundan alınan ses referansları denendi. Ara sahnelerde konuşmayı müzik ve efektlerden ayırmak için Kim Vocal 2 kullanıldı.
4. **Süreyi ve sesi denetliyoruz.** Örnek sayısı, ses seviyesi, kırpılma, boşluklar ve dosya biçimi kontrol ediliyor. Sorunlu okumalar yeniden ele alınıyor.
5. **Oyunda sınıyoruz.** macOS’te ScummVM ile ayrı bir oyun kopyası ve ayrı kayıt klasörü kullanılıyor. Özgün ağız hareketi verisi korunuyor.

Ambar denemesindeki 600 Türkçe sesin uzunluğu hedef örnek sayısıyla eşleşiyor. Bir cümle yine de mekanik duyulabilir, bir hece yutulabilir veya bir espri yanlış yerde bitebilir. Bütün konuşma dalları oynanmadı. Türkçeye özel ağız hareketleri üretilmedi. En çok desteğe ihtiyaç duyduğumuz alanlardan biri bu ayrıntıları dinleyerek değerlendirmek.

## Nasıl katkı verebilirim?

| İlgi alanın | İlk katkı önerisi |
| --- | --- |
| Çeviri ve mizah | Kendi yazdığın kısa bir espriyi iki farklı sürede söylenebilecek biçimde uyarla. |
| Seslendirme ve yönetmenlik | Aynı özgün cümle için alaycı ve tedirgin iki okuma yönergesi hazırla. |
| Oyun testi | Bir konuşma dalını tekrarlanabilir biçimde sınamak için kontrol listesi öner. |
| Ses mühendisliği ve yazılım | Yapay test sinyalleriyle kesilmiş hece veya uzun sessizlik örneğini nasıl yakalayacağını göster. |

Başlamak için oyuna veya bir ses modeline ihtiyacın yok. [Açık konulardan](https://github.com/cagdarts/monkey-island-tr-voice-localization/issues) birini seçip altına yazabilirsin. Katkını metinle anlatman yeterli. Hangisinin sana uyduğundan emin değilsen neyle ilgilendiğini anlatan [yeni bir konu](https://github.com/cagdarts/monkey-island-tr-voice-localization/issues/new) aç.

## Paylaşım sınırları

Bu bağımsız bir hayran çalışmasıdır. Oyunun yapımcıları veya yayıncısıyla resmî bir bağlantısı yoktur. Oyunun adı, karakterleri ve içeriği hak sahiplerine aittir. Mevcut Türkçe altyazı çalışması için Zeragorn’a teşekkürler.

Bu paylaşım oyun verilerini, mevcut çeviri metinlerini, oyuncu seslerini, ses taklitlerini veya model dosyalarını içermiyor. Bunları hata bildirimlerine de eklemeyin. Topluluk çalışmasında özgün örnekler ve açıkça izin verilmiş seslerle ilerlemeyi hedefliyoruz. İleride bir araç yayımlanırsa oyun verilerini kullanıcının kendi kopyasından yerel olarak okuması planlanıyor.

Henüz bir lisans seçilmedi. Kodun ve katkıların hangi koşullarda paylaşılacağı ilk teknik sürümden önce netleştirilecek.
