Context window (bağlam penceresi), bir büyük dil modelinin tek bir oturumda aynı anda okuyup dikkate alabildiği toplam girdi ve çıktı kapasitesidir. Bu kapasite kelime sayısıyla değil, [[Token]] cinsinden ölçülür ve modelin yeni bir yanıt üretirken geriye dönük ne kadar bilgiyi görebileceğini belirler.

## Sınır aşıldığında ne olur?
Sohbet uzadıkça veya modele çok büyük metinler verildikçe toplam token sayısı bağlam penceresinin sınırına yaklaşır. Bu sınır aşıldığında konuşmanın en başındaki talimatlar, kurallar veya eski detaylar genellikle pencerenin dışında kalır; model bu bilgileri artık göremediği için baştaki kurallara uymayan ya da tutarsız yanıtlar üretebilir.

## Neden önemlidir?
- **Büyük belgelerle çalışma:** Uzun PDF dosyalarını, ders notlarını veya kapsamlı kod bloklarını tek seferde inceletmek için geniş bir bağlam penceresi gerekir.
- **Sohbet tutarlılığı:** Çok adımlı iş akışlarında modelin başta verilen rolü, yazım dilini ve kısıtları koruyabilmesi bu kapasiteye bağlıdır.
- **Hız ve kullanım limiti:** Bağlam penceresi doldukça her yeni istekte işlenen veri büyür; bu durum yanıt süresini uzatabilir ve günlük kullanım kotalarını daha çabuk tüketebilir.

## İlgili notlar
- [[Token]]
- [[Buyuk-Dil-Modeli]]
- [[Prompt-Muhendisligi]]

## Kısa örnek
Aynı sohbet penceresi içinde art arda çok sayıda düzenleme ve dosya kontrolü yaptığımda, konuşma uzadıkça modelin en başta koyduğum format kurallarını artık dikkate almadığını fark ettim. Bağlam penceresinin dolmaya başladığını düşünerek sadece güncel özeti alıp yeni bir sohbet açtığımda ise model tekrar beklediğim düzene uygun yanıtlar vermeye başladı.

#temel