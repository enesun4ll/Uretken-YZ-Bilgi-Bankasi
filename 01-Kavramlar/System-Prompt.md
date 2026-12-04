System prompt (sistem istemi), bir büyük dil modeline kullanıcı sohbeti başlamadan önce verilen; modelin hangi rolü üstleneceğini, nasıl bir üslup kullanacağını ve hangi kurallara bağlı kalacağını belirleyen temel yönlendirme katmanıdır.

## Kullanıcı promptundan farkı
Kullanıcı promptu (user prompt) her mesajda değişen anlık soruyu veya görevi iletir. System prompt ise oturum boyunca arka planda sabit kalır; modelin sınırlarını, çıktı biçimini ve davranış tarzını baştan çerçeveler. Ancak sohbet çok uzayıp [[Context-Window]] sınırına yaklaştığında bu kuralların etkisi zayıflayabilir.

## Ne zaman işe yarar?
- **Rol tanımlama:** Modelin her yanıtta belirli bir bakış açısıyla (örneğin teknik editör, kod inceleyici veya eğitmen gibi) yanıt vermesi istendiğinde.
- **Tutarlı format koruma:** Tüm yanıtların aynı dilde, belirli uzunlukta veya sabit bir Markdown/JSON yapısında gelmesi gerektiğinde.
- **Kısıt ve güvenlik kuralları:** Modelin emin olmadığı konularda tahmin yürütmesini ([[Halusinasyon]]) azaltmak için net sınırlar koymak istendiğinde.

## İlgili notlar
- [[Prompt-Muhendisligi]]
- [[Buyuk-Dil-Modeli]]
- [[Context-Window]]
- [[Halusinasyon]]

## Kısa örnek
Bilgi bankası notlarını hazırlarken her mesajda aynı kuralları baştan yazmak yerine, oturumun başında modele "her kavramı kısa, net, kendi şablonuma uygun ve abartısız bir dille düzenle" şeklinde sabit bir sistem yönlendirmesi verdim. Böylece sonraki tüm notlarda aynı başlık düzenini ve tutarlı anlatım tonunu koruyabildim.

#temel