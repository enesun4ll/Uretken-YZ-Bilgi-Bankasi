## Amaç
Few-shot prompting kavram notunda teorik olarak yazdığım "örnek vermenin çıktıyı belirli bir kalıba sokması" bilgisini uygulamada test etmek için bu denemeyi yaptım. Aynı görevde örneksiz (zero-shot) ve örnekli (few-shot) iki farklı promptun modelin cevabını nasıl değiştirdiğini kendi gözümle görmek istedim.

## Yöntem
**Deneme 1: Örneksiz (zero-shot)**
```
Şu cümlelerin duygusunu söyle: Bugün hava harika
```

**Deneme 2: Örnekli (few-shot)**
```
Aşağıdaki cümlelerin duygusunu etiketle.

Cümle: Film çok sıkıcıydı.
Duygu: Olumsuz

Cümle: Yemek tam beklediğim gibiydi.
Duygu: Olumlu

Cümle: Bugün hava harika
Duygu:
```

## Sonuç
- **Deneme 1 (örneksiz):** Hiç örnek vermeden "Bugün hava harika" cümlesinin duygusunu sordum. Modelin duyguyu doğru tespit ettiğini ancak cevabı kalın yazı, parantez içi ifade ve ekstra açıklama ekleyerek (`**Olumlu (Pozitif)** — memnuniyet ve keyif bildiriyor.`) serbest bir biçimde ürettiğini gördüm.
- **Deneme 2 (örnekli):** Aynı soruyu sormadan önce biri olumsuz, biri olumlu iki kısa girdi-çıktı örneği verip `Duygu:` satırını açık bıraktım. Modelin bu kez hiçbir açıklama ya da süsleme eklemeden doğrudan beklediğim formatta tek kelimelik `Olumlu` yanıtını verdiğini gördüm.

## Öğrendiklerim
- Bu denemeden, örnek vermenin tespit edilen duyguyu değil; cevabın biçimini ve format tutarlılığını değiştirdiği sonucunu çıkardım. Sabit bir şablon veya tek kelimelik temiz bir etiket gerektiğinde few-shot yönteminin bu denemede işe yaradığını gözlemledim.
- Bu denemenin sınırı, yalnızca tek bir yapay zekâ aracında (Gemini), anlamı açık tek bir cümleyle ve birer tekrar yapılarak gerçekleştirilmiş olmasıdır; daha karmaşık cümleler ve farklı modeller için sonuçlar ayrıca test edilmelidir.

## İlgili notlar
- [[Few-Shot-Prompting]]
- [[Prompt-Muhendisligi]]
- [[Zero-Shot-Prompting]]

#uygulama