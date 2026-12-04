Halüsinasyon (hallucination), bir büyük dil modelinin gerçekte var olmayan, yanlış veya kaynakla uyuşmayan bir bilgiyi son derece emin ve akıcı bir üslupla üretmesi durumudur. Modelin amacı gerçekleri doğrulamak değil, bağlama göre istatistiksel olarak en olası devamı tahmin etmek olduğu için bu tür hatalı çıktılar ortaya çıkabilir.

## Neden oluşur?
- **Olasılıksal tahmin mantığı:** [[Buyuk-Dil-Modeli]] bir bilgi tabanından kayıt çekmek yerine [[Token]] olasılıklarını hesaplar; boşluk kaldığında tutarlı görünen bir cevap uydurabilir.
- **Belirsiz veya eksik prompt:** Yeterli bağlam, kaynak metin ya da sınır verilmediğinde model eksik kısımları kendi tahminleriyle doldurmaya eğilimlidir.
- **Güncel olmayan bilgi:** Modelin eğitim verisi belirli bir tarihte kesildiği için daha yeni olaylar veya değişen yazılım sürümleri hakkında hatalı bilgi üretebilir.

## Nasıl azaltılır?
- Soruyu netleştirip modele kendi kaynak metnini vermek ve yalnızca bu metne dayanmasını istemek.
- "Emin değilsen veya bilgi kaynakta yoksa bilmiyorum de" şeklinde açık bir kısıt eklemek.
- Üretilen kritik bilgileri (kod komutları, kütüphane adları, tarihler veya akademik kaynaklar) mutlaka harici bir kaynaktan doğrulamak.

## İlgili notlar
- [[Buyuk-Dil-Modeli]]
- [[Prompt-Muhendisligi]]
- [[Context-Window]]

## Kısa örnek
Obsidian'da şablon eklentisinin ayar yerini ve bazı menü adlarını bir yapay zekâ aracına sorduğumda, arayüzde aslında "Yerleşik Eklentiler" olarak geçen bölümün adını farklı bir Türkçe karşılıkla verdiğini gördüm. Cevap çok akıcı ve kesin görünse de programın kendi ekranına bakarak kontrol ettiğimde menü adının farklı olduğunu fark ettim; bu deneyim, yapay zekâ çıktılarının her zaman doğrudan araç üzerinden doğrulanması gerektiğini gösterdi.

#temel