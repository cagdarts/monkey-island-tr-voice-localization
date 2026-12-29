# Yol haritası

[Proje özeti](README.md) · [Katkı rehberi](CONTRIBUTING.md) · [Açık konular](https://github.com/cagdarts/monkey-island-tr-voice-localization/issues)

Öncelik, küçük bir ekibin aynı sahne üzerinde birbirinin işini tekrarlamadan çalışabilmesi. İlk tablodaki her kodun kendi konusu var. Konunun açık olması birine atandığı anlamına gelmez. Üstlenmek için altına yazman yeterli.

## 1 · Bugün başlanabilecek işler

Bu görevler prototip, oyun dosyası veya ses modeli gerektirmiyor.

| Kod | İş | Tamamlandığını nasıl anlarız? |
| --- | --- | --- |
| [TR-01](https://github.com/cagdarts/monkey-island-tr-voice-localization/issues/1) | Türkçe mizah ve hitap kılavuzu | Üç özgün örnek için şakanın amacı, kısa ve uzun söyleyiş, tercih gerekçesi yazılmış. |
| [SES-01](https://github.com/cagdarts/monkey-island-tr-voice-localization/issues/2) | Duygu ve duraksama yönergeleri | Aynı cümle alay, kaygı ve şaşkınlık için ayrı ayrı işaretlenmiş. İkinci kişi amaçlanan farkı açıklayabiliyor. |
| [TEST-01](https://github.com/cagdarts/monkey-island-tr-voice-localization/issues/3) | Dallanan diyalog test planı | Normal ve zor modda ilk konuşma, tekrarlanan soru, atlama ve kayıt yükleme için adımlar ve beklenen sonuçlar tanımlı. |
| [ARAC-01](https://github.com/cagdarts/monkey-island-tr-voice-localization/issues/4) | Küçük ses kontrolü tasarımı | Yapay sinyallerle doğru dosya, sessizlik, kırpılma, hatalı süre, örnekleme hızı ve kanal sayısı için beklenen sonuçlar yazılı. |
| [IZIN-01](https://github.com/cagdarts/monkey-island-tr-voice-localization/issues/5) | Gönüllü ses kullanımı için kontrol listesi | Kayıt, düzenleme, eğitim, sentez, dağıtım ve geri çekme kapsamları ayrı ayrı soruluyor. Kişisel veriler herkese açık konularda toplanmıyor. |

## 2 · İlk paylaşılabilir araç

- Lisanslar belli, metinler CC BY 4.0 ve kod MIT. Bakım ekibi dağıtım kapsamını belirler.
- Ses denetimi, oyuna ve üretim modeline bağımlı koddan ayrılır. Özgün yapay sinyallerle çalışan örnek ve testler eklenir.
- Yeni bir katılımcı temiz bir klasörde, kişisel oyun dosyaları olmadan örnek testi çalıştırıp aynı sonucu alır.
- Daha sonra kullanıcının kendi dosyalarıyla çevrimdışı çalışan bir araç değerlendirilir. Özgün dosyalar korunur, çıktı ayrı klasöre yazılır ve geri dönüş sınanır.

## 3 · Yerel prototipte kalan işler

Bu adımlar mevcut özel deneme ortamına erişim gerektiriyor.

1. Ambarın konuşma dallarını ve nesne etkileşimlerini iki zorlukta kayda geçir. Atlanan, tekrar eden ve İngilizce kalan konuşmaları ayır.
2. Kısa ünlemleri, hece başlangıçlarını ve hızlı konuşmaları ikinci bir dinleme turundan geçir. Süreyi korurken duygu kaybını da kontrol et.
3. Metin değiştiğinde eski ses adayının yanlışlıkla seçilmesini engelle. Tam ve kısa açılış kopyalarının arka arkaya iki kez hazırlanabildiğini test et.
4. Sonraki sahneyi küçük bir pilot olarak ele al. Metin uyarlaması, ses yönetimi, dinleme ve oyun testini farklı kişiler üstlenebilsin.

## İlerlemeyi nasıl sayacağız?

Her sahne için envanter, hazırlanmış Türkçe ses, korunan tepki, teknik kontrolden geçen, ikinci dinlemeyi geçen ve oyunda doğrulanan kayıt sayılarını ayrı tutacağız. Ortak disk kayıtları tekilleştirilecek. Filmler konuşma bloğu ve ses parçası sayısıyla ayrıca raporlanacak.
