Üretken yapay zekâ iş akışı (AI workflow), karmaşık bir işi tek bir prompt ile çözmeye çalışmak yerine küçük adımlara bölerek; her adımda uygun prompt tekniğini, model ayarını ve insan kontrolünü sırayla uygulamaya dayanan sistematik çalışma düzenidir.

## Temel aşamaları
- **Rol ve sınır belirleme:** Sürecin başında [[System-Prompt]] ile modelin üslubu, formatı ve kuralları sabitlenir.
- **Görevi parçalama:** Büyük bir hedef yerine adım adım ilerlenir; gerektiğinde [[Few-Shot-Prompting]] ile kalıp gösterilir veya [[Chain-of-Thought]] ile ara mantık istenir.
- **Ayar ve bağlam yönetimi:** Görevin türüne göre [[Temperature]] belirlenir ve sohbet uzadığında [[Context-Window]] sınırına dikkat edilir.
- **Doğrulama ve düzeltme:** Modelin ürettiği çıktı doğrudan kabul edilmez; [[Halusinasyon]] veya format hatalarına karşı insan kontrolünden geçirilir.

## Neden tek prompttan daha etkilidir?
Tek bir uzun promptta hem planlama hem yazma hem de kontrol aynı anda istendiğinde model bazı kısıtları atlayabilir. İşi aşamalara bölmek, hatanın hangi adımda çıktığını görmeyi kolaylaştırır ve tekrarlanabilir bir sonuç üretir.

## İlgili notlar
- [[Prompt-Muhendisligi]]
- [[System-Prompt]]
- [[Temperature]]
- [[Chain-of-Thought]]
- [[Context-Window]]
- [[Halusinasyon]]

## Kısa örnek
Bu bilgi bankasını oluştururken tüm notları tek seferde yazdırmak yerine belirli bir iş akışı izledim: önce şablonu kurdum, her kavramı ayrı ayrı kendi cümlelerimle oluşturup bağlantıları kontrol ettim, ardından her adımda Git ile sürüm kaydı aldım. Bu yöntem hem hataları erken fark etmemi hem de düzenli bir proje geçmişi oluşturmamı sağladı.

#temel