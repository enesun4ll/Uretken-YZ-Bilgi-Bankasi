Bu notta, bilgi bankasını oluştururken Obsidian, Git/GitHub ve yapay zekâ kullanımı sırasında gerçekten karşılaştığım teknik sorunları, nedenlerini ve çözümlerini kaydettim.

## 1. Obsidian'da klasör adının yanlışlıkla değişmesi
- **Sorun:** Yeni not açmaya çalışırken `01-Kavramlar` klasörünün adı yanlışlıkla `Token` oldu; düzeltirken de baştaki sıfır düşerek `1-Kavramlar` şeklinde kaldı.
- **Neden:** Klasör üzerinde sağ tıkladığımda "Yeni not" yerine "Yeniden adlandır" seçeneğine tıklamam ve ikinci adımda dosya adını eksik yazmam.
- **Çözüm:** Klasöre sağ tıklayıp yeniden `01-Kavramlar` olarak adlandırdım, içindeki `Başlıksız` notunun adını da `Token` yaptım.
- **Öğrendiğim:** Klasör işlemlerinde menü seçeneğini dikkatle kontrol etmek gerekiyor; Obsidian klasör adını değiştirirken içindeki `[[bağlantı]]` yapısını korusa da klasör numaralandırmasında tutarlılık önemli.

## 2. İlgili notlar listesinde madde işaretlerinin oluşmaması
- **Sorun:** [[Buyuk-Dil-Modeli]] notundaki `## İlgili notlar` bölümünde bağlantılar çalışmasına rağmen noktalı liste yerine başında düz tire (`-`) olan metin olarak göründü.
- **Neden:** Markdown yazım kuralına göre tire işaretinden sonra bir boşluk bırakılması gerekirken `-` ile `[[` karakterlerini bitişik yazmış olmam.
- **Çözüm:** Düzenleme modunda (`Ctrl+E`) her satırda tire ile bağlantı arasına tek bir boşluk ekledim ve okuma görünümünde madde işaretlerinin düzeldiğini doğruladım.
- **Öğrendiğim:** Markdown sözdiziminde küçük bir boşluk eksikliği bile biçimlendirmeyi bozabiliyor; her nottan sonra okuma görünümünde hızlı görsel kontrol yapmak bu hataları anında yakalıyor.

## 3. İlk GitHub push işleminde tarayıcı girişinin takılması
- **Sorun:** `git push -u origin main` komutunu ilk çalıştırdığımda GitHub doğrulamasından sonra açılan `127.0.0.1` yönlendirme sayfası boş kaldı ve PowerShell terminali yanıt bekleyerek takıldı.
- **Neden:** Tarayıcıdaki gizlilik/koruma ayarlarının yerel geri bildirim (callback) sayfasını engellemesi veya oturum aktarımının yarıda kesilmesi.
- **Çözüm:** Terminalde `Ctrl+C` ile bekleyen işlemi iptal ettim, komutu yeniden çalıştırıp tarayıcı onayını tekrar verdim. İkinci denemede kimlik doğrulaması geçti ve gönderim tamamlandı.
- **Öğrendiğim:** Terminalde takılan bir gönderim komutu `Ctrl+C` ile güvenle iptal edilebilir; yerel commit'ler bu işlemden zarar görmez.

## 4. Uzun yapay zekâ sohbetinde kuralın unutulması ve kodun kesilmesi
- **Sorun:** HTML ve CSS düzenlemeleri yaptığım uzun bir sohbette model, başta verdiğim "mevcut düzeni koru" kuralını dikkate almamaya başladı ve uzun bir kod bloğunu yarım bıraktı.
- **Neden:** Sohbet uzadıkça toplam [[Token]] sayısının [[Context-Window]] sınırına yaklaşması ve eski talimatların bağlam dışında kalması.
- **Çözüm:** Sadece güncel kodu ve temel kuralları kopyalayarak yeni bir sohbet oturumu açtım; sorun düzeldi.
- **Öğrendiğim:** Çok adımlı işlerde tek bir sohbeti gereksiz uzatmak yerine belirli aşamalarda temiz özetle yeni oturuma geçmek daha tutarlı sonuç veriyor.

## İlgili notlar
- [[Buyuk-Dil-Modeli]]
- [[Token]]
- [[Context-Window]]
- [[Yapay-Zeka-Is-Akisi]]

#hata-cozumu