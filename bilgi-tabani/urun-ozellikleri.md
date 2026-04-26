# FILLY'S ÜRÜN DEFTERİ

> **Sahip ajan:** `uretim-operasyon`
> **Durum:** İSKELET — ürünler şekillendikçe olgunlaşacak
> **Son güncelleme:** 2026-04-24
> **Okuma notu:** Açmadan önce `bilgi-tabani/_okuma-notu.md` dosyasını oku.

---

## BU DOSYA NEDİR

Filly's'in ürün portföyünün yaşayan kaydı. Her SKU, geliştirme durumuna göre etiketlenir:
- **[FİKİR]** — sadece konuşuldu
- **[ARAŞTIRMA]** — reçete, ambalaj, maliyet bakılıyor
- **[PROTOTİP]** — numune üretildi, test ediliyor
- **[REVİZYON]** — değişiklik yapılıyor
- **[ÜRETİME HAZIR]** — resmi üretim için her şey tamam
- **[AKTİF]** — şu an üretimde ve satışta
- **[BEKLEMEDE]** — bir süreliğine rafa kaldırıldı
- **[ARŞİV]** — artık geliştirilmiyor

---

## MEVCUT GELİŞTİRME DURUMU

### Kategori A: Kapsül Sıvı Kahve Kreması

**Durum: [REVİZYON] — AROMSA ile aroma entegrasyonu süreci**

**Tedarikçi:** AROMSA — Filly's kremasına aromaları entegre edip reçeteyi (kullanım miktarı, ısı derecesi vb.) yazacak
**İlk numune takvimi:** Mayıs 2. haftası (~2026-05-11)
**Sonraki karar noktası:** Aromalar beğenilirse numune dağıtımı → HoReCa pilot; beğenilmezse revize süreci

Şu an üzerinde çalışılan aromalar (sıra/sayı kesin değil, Ömer ve Sefer kararıyla değişebilir):

| Aroma | Durum | Not |
|---|---|---|
| Matcha | [REVİZYON] | Reçete ENKA teknik ekibinde |
| Vanilya | [REVİZYON] | - |
| Beyaz Çikolata | [REVİZYON] | - |
| Fıstık | [REVİZYON] | - |
| Karamel | [REVİZYON] | - |

**Açık konular:**
- Aroma sayısı kesin mi? (5 sabit mi, azalır mı artar mı)
- Hangi aroma öne çıkacak / ilk piyasaya verilecek
- Şekersiz koşulu kalıcı mı (pazar testi istenirse)

Bu aromalardan herhangi biri **Ömer kararıyla [ARŞİV]'e çekilebilir** veya yeni aroma **[FİKİR]** olarak eklenebilir.

### Kategori B: Labneh Plus

**Durum: [FİKİR / onaylı yön]** — henüz üretim çalışması yok, yön belirlenmiş

Konuşulmuş olası aromalar:
- Kavrulmuş sarımsak-fesleğen
- Trüf
- Fıstık
- Zeytinyağı-kekik
- İncir-dağ balı

Bu liste **sadece konuşuldu**, kesinleşmiş değil. Ne aroma seçimi, ne sayısı, ne de launch sırası belli. Ömer yön değiştirebilir.

### Kategori C: Yön Verilmiş Gelecek Alanlar

Filly's'in 3 yıl içinde 5+ ürün hedefinde düşünülen alanlar:
- Bitkisel pişirme kreması
- Protein quark yoğurt
- Aromalı labne hattının genişletilmesi
- (Ömer'in aklındaki diğer alanlar)

Bunlar **[FİKİR]** aşamasında. Öncelik, sıra, kapsam Ömer'in yol haritası çalışmasıyla netleşecek.

---

## SKU DETAY ŞABLONU

Bir SKU [PROTOTİP] veya daha ileri aşamaya geçtiğinde ajan bu şablonu doldurur. Şu an hiçbir SKU detay seviyede değil.

```
### [SKU Adı] — [Durum etiketi]

**Temel bilgiler:**
- Kategori:
- Aroma:
- Net miktar:
- Paket formatı:
- Raf ömrü hedefi:

**İçindekiler (ENKA teyidi gerekli):**
- (ajan doldurur)

**Allerjen:**
- (ajan doldurur)

**Üretim:**
- Ekipman:
- Parti büyüklüğü:
- MOQ:

**Ambalaj spec:**
- (ajan doldurur)

**Soğuk zincir:**
- (ajan doldurur)

**Kritik kontrol noktaları:**
- (ajan doldurur)

**Status notları:**
- [tarih]: [güncelleme]
```

---

## ÜRETİM ALT YAPISI (sabit — değiştiğinde güncellenir)

- **Tesis:** Konya ENKA Süt Tesisleri (fason üretim)
- **Ekipman:** UHT makinesi, quark separator
- **Dolum kapasitesi:** Saatlik ~1 milyon kapsül (UHT dolum hattı)
- **Stratejik avantaj:** Bu makineden Türkiye'de sadece 2 adet var — biri SEK'te, biri ENKA'da. Rakiplerin aynı formatta üretim yapması teknik olarak mümkün değil.

**İlk üretim planı (taslak — Ömer onayı gerekli):**
- 2 aroma seçilecek, her birinden yaklaşık 100.000 adet üretilecek (rakam Ömer tarafından belirlenecek)
- Zarar etmeyecek minimum parti → satış performansına göre ölçekle

Bu bilgiler Sefer/Ömer güncellerse değişir.

---

## TEDARİKÇİ HAVUZU

Kategori bazlı tedarikçi araştırması ilerledikçe dolacak. Şu an tamamı boş:

- Ambalaj: (araştırılacak)
- Aroma / hammadde: (araştırılacak)
- Stabilizatör / emülsifiyer: (araştırılacak)
- Lojistik / 3PL: (araştırılacak)

---

## AÇIK KONULAR

Ömer ve Sefer'le konuşulması gereken ürün geliştirme soruları (ajan çalıştıkça değişir):

- [ ] Hangi aroma(lar) ilk üretime girecek (tümü birden mi, aşamalı mı)
- [ ] Kapsül malzeme seçimi (cam / plastik / bioplastic — marka hissi + maliyet + sürdürülebilirlik üçgeni)
- [ ] Net miktar (porsiyon başına ml kararı)
- [ ] Ambalaj son boyutu
- [ ] Raf ömrü hedefi
- [ ] Soğuk zincir zorunluluğu (ambient / chilled)
- [ ] Labneh Plus için detaylı reçete ön çalışması başlatma zamanı
- [ ] Gelecek kategorilerin (bitkisel krema, protein quark) öncelik sıralaması

---

## DEĞİŞİKLİK GÜNLÜĞÜ

| Tarih | Değişiklik | Kim |
|---|---|---|
| 2026-04-24 | Dosya iskelet kurulumu | Sistem kurulumu |

---

**Not ajana:** Bu dosya yaşayan bir defterdir. Ömer "matcha'yı çıkarıyoruz" derse — etiketini [ARŞİV] yap, gerekçeyi yaz, ilerle. Ömer "yeni aroma ekleyelim" derse [FİKİR] olarak aç. SKU kodu, sıra, sayı — hiçbiri sabit değil. Aromatik listeler dahi Ömer karar verdikçe şekillenir.
