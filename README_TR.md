# 🔐 AES Kriptoloji Görselleştirici (AES Visualizer)

**Geliştiren:** Prof. Dr. Nurettin DOĞAN (Kriptoloji Laboratuvarı Uygulaması)

AES (Advanced Encryption Standard) algoritmasının şifreleme ve şifre çözme adımlarını pedagojik bir yaklaşımla, adım adım ve etkileşimli olarak gösteren web tabanlı bir eğitim aracıdır.

## 🌟 Neden Bu Araç?

Kriptografi derslerinde karmaşık matematiksel dönüşümleri (Galois Cisimleri, S-Box, matris çarpımları) statik kitap sayfalarından öğrenmek zordur. Bu araç; öğrencilerin kendi belirledikleri metinleri ve şifre anahtarlarını kullanarak, verinin AES algoritması içinde nasıl şekil değiştirdiğini hücre hücre izlemesini sağlar.

## ✨ Temel Özellikler

- 🔄 **Çift Yönlü Çalışma:** Hem Şifreleme (Encryption) hem de Şifre Çözme (Decryption) modları.
- 🎨 **Görsel ve Etkileşimli Adımlar:**
  - `SubBytes` adımında gerçek zamanlı **S-Box** ve **Inverse S-Box** tablosu üzerinden hücre takibi.
  - `ShiftRows` adımında CSS animasyonlarıyla fiziksel satır kaydırma görselleştirmesi.
  - `MixColumns` adımında kullanılan **Galois Çarpım Matrislerinin** eşzamanlı gösterimi.
  - `AddRoundKey` adımında kullanıcının anahtarından türetilen **Tur Anahtarının (Round Key)** matris olarak gösterimi.
- ⏱ **Hız Kontrolü:** Animasyon hızını öğrenme hızınıza göre ayarlayabilme.
- 👣 **Hücre Bazlı İlerleme:** İsterseniz tüm matrisi tek seferde (Ana Adım), isterseniz her bir baytın değişimini tek tek (Alt Adım) izleme imkanı.
- 📱 **Modern ve Duyarlı Tasarım:** Sadece HTML, CSS ve JavaScript kullanılarak geliştirilmiş, kurulum gerektirmeyen hafif yapı.

## 🚀 Nasıl Kullanılır?

1. Herhangi bir web tarayıcısında `index.html` dosyasını açın.
2. Üst kısımdan **Şifreleme** veya **Şifre Çözme** sekmesini seçin.
3. En fazla 16 karakter olacak şekilde **Şifrelenecek Metni** ve **Şifre Anahtarını** girin.
4. *Matrisi ve Anahtarı Oluştur* butonuna tıklayın.
5. Sağ taraftaki bilgi panelini okuyarak **Ana Adım İleri** veya **Hücre İleri** butonlarıyla algoritmayı işletin.

## 📚 Akademik Kullanım

Bu araç, üniversitelerin Bilgisayar Mühendisliği, Yazılım Mühendisliği ve Bilgi Güvenliği bölümlerindeki **Kriptografi / Kriptoloji** derslerinde (özellikle AES'in işlendiği haftalarda) laboratuvar materyali olarak kullanılmak üzere tasarlanmıştır.

> **Öğrenciler İçin Not:** Sağ panelde yer alan açıklamalar, o an ekranda gerçekleşen matematiksel işlemin teorik arka planını özetlemektedir. Animasyonları izlerken bu açıklamaları okumanız konuyu pekiştirmenizi sağlayacaktır.
