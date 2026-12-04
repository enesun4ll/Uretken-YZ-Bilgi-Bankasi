Few-shot prompting, modelden asıl görevi yapmasını istemeden önce beklenen kalıbı göstermek için prompt içine, "shot" yani "örnek" denen birkaç girdi-çıktı çifti ekleme tekniğidir.

## Zero-shot ile farkı
Zero-shot prompting'de modele hiçbir örnek verilmeden yalnızca görev talimatı yazılarak doğrudan yanıt beklenir. Few-shot prompting'de ise modelin istenen mantığı, yapıyı ve formatı doğru taklit edebilmesi için önceden birkaç somut örnek sunulur.

## Ne zaman işe yarar?
- **Sabit bir çıktı formatı gerektiğinde:** Bir metinden veri çıkarıp her seferinde daha tutarlı bir JSON, tablo veya Markdown şablonunda sonuç almak istendiğinde.
- **Tutarlı sınıflandırma ve etiketleme yaparken:** Metinleri veya hata kayıtlarını belirli kategorilere (örneğin `#temel`, `#uygulama`, `#hata-cozumu` gibi) tutarlı şekilde ayırmak gerektiğinde.
- **Özel bir üslup veya yazım tonunu korurken:** Modelin sıradan bir anlatım yerine, verilen örneklerdeki kısalığa, teknik dile veya anlatım tarzına sadık kalması istendiğinde.

## İlgili notlar
- [[Prompt-Muhendisligi]]
- [[Buyuk-Dil-Modeli]]
- [[Duygu-Analizi-Denemesi]]
- [[Zero-Shot-Prompting]]
## Kısa örnek
Few-shot prompting'i denemek için bir yapay zekâ aracına aynı cümlenin duygusunu iki şekilde sordum. Önce örnek vermeden sorduğumda model, duyguyu doğru bilse de kalın yazı, parantez içi eş anlamlı ifade ve fazladan bir açıklama içeren uzun bir yanıt verdi. Ardından iki örnek girdi-çıktı çifti ekleyip sorduğumda ise ekstra hiçbir açıklama eklemeden yalnızca beklenen kalıpta, tek kelimelik "Olumlu" cevabını üretti. Bu denemede örnek vermek, tespit edilen duyguyu değil; cevabın biçimini ve format tutarlılığını doğrudan etkiledi.

#temel