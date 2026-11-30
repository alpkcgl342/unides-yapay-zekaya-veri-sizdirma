# Modül 6: Yapay Zekâya Veri Sızdırma (AI Privacy)

> **İGÜ Genç Yazılımcılar Kulübü • ÜNİDES Projesi** — “Güvenli Dijital Gelecek: Gençler İçin Siber Güvenlik ve Yapay Zekâ Okuryazarlığı Atölyesi” 2. hafta uygulamalı atölye (8–12 Şubat 2027) için eğitim simülasyonu.

⚠️ **Bu bir eğitim simülasyonudur.** Hiçbir gerçek kurumu taklit etmez, hiçbir veri toplamaz veya kaydetmez.

| | |
|---|---|
| **Tür** | Prompt Güvenlik Editörü |
| **Süre** | 5–7 dakika |
| **Zorluk** | Orta |
| **Hedeflenen kazanım** | Üretken yapay zekâ araçlarına kişisel, kurumsal veya KVKK kapsamındaki verilerin girilmesinin doğuracağı veri ihlali riskleri. |
| **Sorumlu** | _(doldurulacak)_ |
| **Son teslim** | 15 Ocak 2027 |

Detaylı görev tanımı: [docs/gorev-tanimi.pdf](docs/gorev-tanimi.pdf)

## Amaç
Katılımcının, yapay zekâ sohbet botlarına yapıştırılan metinlerdeki kişisel ve gizli bilgileri fark edip anonimleştirmeyi (maskelemeyi) öğrenmesi hedeflenir.

Ana mesaj: “Yapay zekâya yazdığın her şey üçüncü bir tarafa gönderilmiş sayılır. Kişisel veriyi, şifreyi ve gizli bilgiyi çıkar, sonra sor.”

## Kullanıcı akışı (3 adım)
1. **Senaryo Ekranı:** Sohbet botu arayüzünde, gönderilmeye hazır prompt metni gösterilir.
2. **Karar / Etkileşim:** Kullanıcı hassas kelimelere dokunarak maskeler; metin [AD SOYAD], [TELEFON], [E-POSTA], [API ANAHTARI] gibi etiketlere dönüşür. “Gönder”e basınca kontrol yapılır.
3. **Anında Geri Bildirim:** Doğru maskelenenler yeşil, kaçırılan hassas veriler kırmızı gösterilir; promptun güvenli son hali ve kuralları özetlenir.

## Tuzak noktaları
| Tuzak | Nasıl fark edilir? |
|---|---|
| Kişisel veriler | Ad-soyad, telefon, e-posta, T.C. kimlik no gibi kişiyi tanımlayan bilgiler KVKK kapsamındadır. |
| Gizli anahtar ve şifreler | API anahtarı, veritabanı şifresi, token gibi bilgiler sızarsa sistemlere doğrudan erişim sağlar. |
| Kurumsal gizli bilgi | Proje kod adları, lansman tarihleri, bütçe ve iç yazışmalar ticari sır niteliğindedir. |
| Dolaylı tanımlayıcılar | İsim olmasa bile “3. sınıf, bilgisayar mühendisliği, Kayseri’li tek öğrenci” gibi bilgiler kişiyi tanımlanabilir kılar. |

## Teknoloji
- **HTML + CSS + JavaScript**

## Klasör yapısı
```
index.html
css/style.css
js/script.js
assets/        → görseller, ses dosyaları, logolar
docs/          → görev tanımı PDF
```

## KVKK kuralları (zorunlu)
- ❌ Hiçbir veri bir yere gönderilmez veya kaydedilmez (isim, numara, e-posta, şifre, IP…).
- ❌ Harici bağlantı yok: analitik, Google Fonts, CDN.
- ❌ Gerçek kurum/banka/marka logosu veya tasarımı kopyalanmaz; kurgusal isimler kullanılır.
- ❌ Gerçek tarayıcı izinleri (konum, kamera, rehber) istenmez.
- ✅ Her ekranın altında: “Bu ekran İGÜ Genç Yazılımcılar Kulübü ÜNİDES Projesi kapsamında eğitim simülasyonu amacıyla hazırlanmıştır. Hiçbir veriniz kaydedilmemektedir.”
- ✅ Teslimden önce DevTools → **Network** sekmesinde dışarı giden istek olmadığı kontrol edilir.

## Kontrol noktaları
| Tarih | Beklenen |
|---|---|
| 7 Aralık 2026 | Geliştirmeye başlama |
| 18 Aralık 2026 | 1. kontrol: 3 adımlı akış çalışıyor |
| 8 Ocak 2027 | 2. kontrol: içerik ve tasarım tamam |
| 15 Ocak 2027 | Son teslim + KVKK denetimi |
| 29 Ocak 2027 | 100 telefonla saha testi |

## Teslim kriterleri
- [ ] 3 adımlı akış uçtan uca çalışıyor
- [ ] Tüm tuzak noktaları geri bildirim ekranında doğru gösteriliyor
- [ ] Android + iOS telefonda ve 1 dizüstünde test edildi
- [ ] Network sekmesinde dışarı giden istek yok (ekran görüntüsü)
- [ ] KVKK alt bilgisi tüm ekranlarda görünüyor
