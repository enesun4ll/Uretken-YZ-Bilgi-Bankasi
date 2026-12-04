Prompt, bir yapay zekâ modelini yönlendirmek ve istenen çıktıyı elde etmek için modele verilen soru, görev veya talimat biçimindeki girdidir.

Prompt mühendisliği, bir dil modelinden en doğru, tutarlı ve amaca uygun yanıtı alabilmek için girdileri sistematik olarak tasarlama, test etme ve geliştirme disiplinidir. Buradaki "mühendislik" kelimesi, modele rastgele cümleler yazıp şansa bağlı sonuç beklemek yerine; belirli teknikler, rol tanımları, kısıtlar ve deneme-yanılma döngüsüyle ölçülebilir ve tekrarlanabilir bir yapı kurmayı anlatır.

## İyi prompt ile kötü prompt
Kötü bir prompt belirsiz, bağlamsız ve yoruma açıktır; modeli tahminde bulunmaya zorladığı için yüzeysel veya alakasız yanıtlar doğurur. İyi bir prompt ise ne istendiğini, hangi bağlamda istendiğini, sınırları ve çıktı formatını netleştirir.

- **Kötü prompt:** "Flexbox anlat." (Seviye, uzunluk ve format belirsiz.)
- **İyi prompt:** "HTML ve CSS'e yeni başlayan biri için CSS Flexbox yapısını 3 temel özelliğe odaklanarak, her biri için kısa bir kod örneği vererek açıkla."

## İlgili notlar
- [[Buyuk-Dil-Modeli]]
- [[Few-Shot-Prompting]]
- [[Token]]
- [[Chain-of-Thought]]

## Kısa örnek
Bir web sayfası için sadece _"Ürün kartı tasarımı yap"_ yazdığımda, model rastgele renkler içeren ve mobil ekranlarda bozulan sıradan bir HTML şablonu üretti. İstediğimi _"Minimalist dark mode temasında, yalnızca HTML ve CSS kullanarak mobilde alt alta dizilen, fareyle üzerine gelince hafif büyüyen bir ürün kartı kodu yaz"_ şeklinde detaylandırdığımda ise doğrudan projeme ekleyebileceğim temiz bir sonuç aldım.

#temel