Chain-of-Thought (Düşünce Zinciri) prompting, bir büyük dil modelinden doğrudan nihai sonucu istemek yerine cevaba ulaşırken izlediği ara akıl yürütme adımlarını sırayla yazmasını isteme tekniğidir. Model problemi küçük parçalara bölerek ilerlediği için özellikle çok adımlı görevlerde hata payı genellikle azalır.

## Nasıl çalışır?
Promptun içine "adım adım düşün", "önce mantığını açıkla, sonra sonucu ver" gibi yönlendirmeler eklenir ya da ara çözüm adımlarını gösteren birkaç örnek sunulur. [[Buyuk-Dil-Modeli]] yanıtı [[Token]] bazında ürettiği için ara adımları yazmak, sonraki adımda doğru sonuca ulaşmayı kolaylaştıran ek bir bağlam oluşturur.

## Ne zaman işe yarar?
- **Mantık ve matematik problemleri:** Tek hamlede hesaplanması zor, birden fazla işlem adımı gerektiren sorularda.
- **Kod hata ayıklama (debugging):** Bir kod bloğunun neden hatalı çalıştığını satır satır inceletmek istendiğinde.
- **Karar ve karşılaştırma görevleri:** Farklı seçenekleri belirli ölçütlere göre kıyaslayıp gerekçeli bir sonuca varmak gerektiğinde.

## İlgili notlar
- [[Prompt-Muhendisligi]]
- [[Zero-Shot-Prompting]]
- [[Few-Shot-Prompting]]
- [[Buyuk-Dil-Modeli]]

## Kısa örnek
Bir algoritma sorusunu veya Python kodundaki mantık hatasını doğrudan "sonucu yaz" diyerek sorduğumda model bazen acele edip yanlış sonuca atlayabiliyor. Aynı soruya "Önce kodu satır satır takip ederek değişkenlerin değerlerini yaz, en sonda hatanın kaynağını ve doğru sonucu belirt" talimatını eklediğimde hem daha doğru bir yanıt aldım hem de adımları okuyarak cevabı kendim doğrulayabildim.

#temel