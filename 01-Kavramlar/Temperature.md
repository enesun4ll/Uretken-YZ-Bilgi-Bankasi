Temperature (sıcaklık), bir büyük dil modelinin bir sonraki [[Token]] seçimini yaparken ne kadar tutarlı ya da ne kadar yaratıcı davranacağını kontrol eden ayar parametresidir. Genellikle 0 ile 1 (bazı araçlarda 2) arasında bir değer alır.

## Nasıl çalışır?
[[Buyuk-Dil-Modeli]] her adımda olası sonraki token’lar için olasılık puanları hesaplar. Temperature değeri değiştikçe modelin bu olasılıkları nasıl kullandığı değişir:
- **Düşük temperature (örneğin 0 – 0.3):** Model neredeyse her zaman en yüksek olasılıklı seçeneği tercih eder. Çıktılar daha tutarlı, tekrarlanabilir ve öngörülebilir olur.
- **Yüksek temperature (örneğin 0.7 – 1.0+):** Daha düşük olasılıklı kelimelerin seçilme şansı artar. Yanıtlar daha çeşitli ve yaratıcı hâle gelir, ancak konudan sapma veya [[Halusinasyon]] riski de yükselir.

## Hangi görevde hangi değer?
- **Düşük değer:** Kod yazma, hata ayıklama, veri çıkarma, sınıflandırma ve sabit formatlı özetleme gibi doğruluk gerektiren işler.
- **Orta-yüksek değer:** Beyin fırtınası, başlık/slogan önerisi, hikâye yazma ve farklı bakış açıları üretme gibi yaratıcılık gerektiren işler.

## İlgili notlar
- [[Buyuk-Dil-Modeli]]
- [[Token]]
- [[System-Prompt]]
- [[Halusinasyon]]

## Kısa örnek
Google AI Studio gibi geliştirici arayüzlerinde aynı soruyu düşük ve yüksek temperature değerleriyle test ettiğimde, düşük değerde modelin neredeyse aynı ve net teknik açıklamayı tekrarladığını; değeri yükselttiğimde ise daha farklı kelimeler ve yaratıcı örnekler seçtiğini gözlemledim. Teknik ders notları ve kod düzenleme gibi işlerde düşük değerin daha güvenilir sonuç verdiğini gördüm.

#temel