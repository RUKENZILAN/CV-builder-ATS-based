# ATS uyumlu CV oluşturucu

Tarayıcıda çalışan, tek dosyalık bir CV hazırlama aracı. Kurulum, sunucu, hesap ve internet bağlantısı gerektirmez.

## Kullanım

1. `ats-cv-yerel.html` dosyasını bilgisayarınıza indirin.
2. Çift tıklayıp tarayıcıda açın.
3. Formu doldurun. Önizleme yazdıkça güncellenir.
4. **PDF indir** ya da **Word indir** düğmesiyle CV'nizi kaydedin.

> **Dikkat:** Araç veri saklamaz. Sayfayı kapatır ya da yenilerseniz form sıfırlanır. Önce CV'nizi indirin.

## Özellikler

- **ATS'ye uygun çıktı:** Tek sütun, standart bölüm başlıkları, seçilebilir metin. Fotoğraf ve tablo yok.
- **PDF, Word ve düz metin:** Üçü de aynı içerikten üretilir.
- **Türkçe veya İngilizce başlıklar:** Yalnızca bölüm başlıkları değişir, yazdığınız metin çevrilmez.
- **ATS kontrolü:** 7 madde denetlenir:
  - geçerli e-posta
  - telefon numarası
  - ad ve hedef pozisyon
  - en az 100 karakterlik özet
  - deneyim maddelerinin en az yarısında rakam
  - en az 5 beceri
  - 150-800 kelime uzunluk
- **İlan eşleştirme:** İş ilanını yapıştırın. İlanda en sık geçen kelimelerden (en fazla 25) hangilerinin CV'nizde olduğunu görün.

## İpuçları

- İş deneyimini yeniden eskiye doğru sıralayın.
- Her başarıyı ayrı satıra yazın ve mümkünse rakam verin: "Organik trafiği 12 ayda %60 artırdı".
- Becerileri virgülle ayırın.
- İlandaki eksik kelimelerden yalnızca gerçekten sahip olduklarınızı ekleyin.

## Gizlilik

- Girdiğiniz bilgiler yalnızca açık sayfanın belleğinde durur.
- Tarayıcı depolaması (`localStorage`, `sessionStorage`) kullanılmaz.
- Güvenlik kuralı (Content Security Policy), sayfanın dış sunuculara veri göndermek için bağlantı kurmasını engeller.
- İndirdiğiniz dosyalar ve panoya kopyaladığınız metin bilgisayarınızda kalır. Ortak bir bilgisayarda bunları silmeyi unutmayın.

## Sınırlar

- Her ATS farklı çalışır. Bu araç CV'nizin bir sistemden geçeceğini garanti etmez.
- İlan eşleştirme basit bir kelime karşılaştırmasıdır. Eş anlamlıları yakalamaz, Türkçe ekleri yaklaşık olarak eşleştirir.
- ATS kontrolü biçimsel maddelere bakar, içeriğin kalitesini değerlendirmez.

## Kullanılan kütüphaneler

Dosyanın içine gömülüdür:

- [pdfmake](https://github.com/bpampuch/pdfmake) 0.2.7: PDF üretimi (Roboto yazı tipiyle)
- [docx](https://github.com/dolanmiu/docx) 8.5.0: Word üretimi

Dosyayı başkalarına dağıtacaksanız bu kütüphanelerin lisans koşullarını kontrol edin.

## Test

Chromium'da yerel dosya olarak denendi: PDF ve Word indirme, Türkçe karakterler, yenilemede formun sıfırlanması. Diğer tarayıcılarda denenmedi.
