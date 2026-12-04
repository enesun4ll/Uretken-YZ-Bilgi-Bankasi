Zero-shot prompting, yapay zekâ modeline önceden hiçbir örnek göstermeden yalnızca görev talimatını veya soruyu doğrudan vererek yanıt alma tekniğidir.

## Ne zaman yeterli olur?
Kısa özet çıkarma, dil çevirisi yapma, temel bir kavramı açıklama veya genel bilgi sorma gibi modelin önceden iyi öğrendiği basit ve standart görevlerde genellikle tek başına yeterli olur.

## Sınırı
Yanıtın birebir sabit bir şablona uyması (örneğin sadece tek kelimelik etiket, özel bir tablo veya belirli bir JSON yapısı), belirli bir yazım tonunu koruması ya da karmaşık bir sınıflandırma yapması gerektiğinde yetersiz kalabilir; çünkü model format konusunda serbest davranır. Bu tür durumlarda beklenen kalıbı göstermek için örnek eklemek ([[Few-Shot-Prompting]]) gerekir.

## İlgili notlar
- [[Few-Shot-Prompting]]
- [[Prompt-Muhendisligi]]
- [[Duygu-Analizi-Denemesi]]

## Kısa örnek
Duygu analizi denemesinde bir yapay zekâ aracına hiç örnek vermeden yalnızca "Şu cümlelerin duygusunu söyle: Bugün hava harika" komutunu verdim. Model duyguyu doğru şekilde olumlu olarak tespit etti ancak yanıtı kalın yazı, parantez içi eş anlamlı ifade ve fazladan bir açıklama ekleyerek (**Olumlu (Pozitif)** — memnuniyet ve keyif bildiriyor.) kendi seçtiği biçimde üretti. Bu denemede zero-shot yaklaşımının basit görevlerde doğru sonuç verdiğini, fakat çıktı biçiminin kontrolünü modele bıraktığını gördüm.
#temel