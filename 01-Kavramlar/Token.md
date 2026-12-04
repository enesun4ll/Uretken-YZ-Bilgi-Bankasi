Yapay zekâ sistemleri metinleri doğrudan kelimeler hâlinde değil, sayısal kodlara çevrilmiş kısa karakter blokları üzerinden algılar. Bir metnin modele girmeden önce bölündüğü; kimi zaman tek bir kelimeye, kimi zaman bir köke, eke ya da boşluğa denk gelen bu temel işleme parçalarına token adı verilir.

## Neden önemli?
- **Bağlam sınırı (Context Window):** Modelin tek bir oturumda okuyabileceği toplam metin kapasitesi token cinsinden ölçülür. Bu sınır aşıldığında konuşmanın eski kısımları bağlamın dışında kalabilir ve model bu bilgileri kullanamaz.
- **Maliyet ve kullanım kotası:** Özellikle API kullanırken yapılan ücretlendirmeler ve günlük kullanım limitleri kelime sayısına göre değil, gönderilen (girdi) ve üretilen (çıktı) toplam token miktarına göre hesaplanır.
- **Yanıt uzunluğu ve hızı:** İşlenen token sayısı arttıkça modelin cevabı üretme süresi uzar. Ayrıca izin verilen maksimum çıktı token sınırına ulaşıldığında yanıt cümle ortasında kesilebilir.
- **Dil farkı ve planlama:** Türkçe sondan eklemeli bir dil olduğu için uzun kelimeler birden fazla parçaya bölünür. Bu nedenle Türkçe metinler, aynı anlamdaki İngilizce metinlere göre genellikle daha fazla token tüketir ve limitleri daha çabuk doldurur.

## İlgili notlar
- [[Buyuk-Dil-Modeli]]
- [[Prompt-Muhendisligi]]
- [[Context-Window]]
- 

## Kısa örnek
Bir web projesinin HTML ve CSS kodlarını düzenlerken aynı sohbet üzerinden arka arkaya çok sayıda revizyon istedim ve konuşma oldukça uzadı. Bir süre sonra modelin, sohbetin en başında verdiğim "mevcut düzeni koru, sadece ilgili bölümü güncelle" kuralını artık dikkate almadığını; üstelik uzun bir kod bloğunu da tamamlanmadan ortasında kestiğini fark ettim. Bunun büyük olasılıkla token sınırına yaklaşmaktan kaynaklandığını düşünerek, sadece güncel kodu alıp yeni bir oturum açtım ve sorun çözüldü.

#temel
