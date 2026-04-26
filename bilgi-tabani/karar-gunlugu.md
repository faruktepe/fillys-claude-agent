# FILLY'S KARAR GÜNLÜĞÜ

> **Sahip ajan:** Maestro (şef ajan)
> **Durum:** İSKELET — Ömer karar verdikçe dolacak
> **Son güncelleme:** 2026-04-24
> **Okuma notu:** Açmadan önce `bilgi-tabani/_okuma-notu.md` dosyasını oku.

---

## BU DOSYA NEDİR

Filly's ile ilgili **Ömer onayladığı önemli kararların** kronolojik arşividir. Her karar tek bir kayıt olarak işlenir. Dosya zaman içinde projenin hafızası olur — "ne zaman, niye, nasıl karar verdik" sorusuna cevap verir.

Maestro tarafından yönetilir. Alt ajanlar bu dosyaya **yazmaz**, sadece okur.

---

## KAYIT FORMATI

```
## [YYYY-MM-DD] Karar başlığı

**Kategori:** (Marka / Pazarlama / Üretim / Satış / Finans-Hukuk / Genel)
**Öneren:** (ajan adı veya Ömer)
**Onaylayan:** Ömer
**Gerekçe:** (kısa — neden bu karar alındı)
**Etkilenen dosyalar:** (hangi bilgi-tabani dosyaları güncellendi)
**Sonraki adım:** (varsa)
**Geri alınabilir mi?** (evet / kısmen / hayır)
---
```

---

## KARARLAR

### [2026-04-26] Filly's marka patent başvurusu onaylandı

**Kategori:** Finansal/Hukuki
**Öneren:** Süreç (TÜRKPATENT başvurusu)
**Onaylayan:** Ömer
**Gerekçe:** "Filly's" markası için yapılan TÜRKPATENT marka tescil başvurusu onaylandı. Şirket kuruluşu henüz tamamlanmadı ancak marka ismi tescil güvencesi altına alındı.
**Etkilenen dosyalar:** `bilgi-tabani/finans-hukuk-durum.md`
**Sonraki adım:** Şirket kuruluşunu tamamla (tescil bekleniyor). GS1 barkod başvurusu şirket tescili sonrasında yapılacak.
**Geri alınabilir mi?** Hayır (tescil kalıcı)

---

### [2026-04-26] Hibrit kanal stratejisi onaylandı (HoReCa + e-ticaret paralel)

**Kategori:** Satış
**Öneren:** satis-dagitim + pazarlama-buyume ajanları (tartışma sonucu)
**Onaylayan:** Ömer
**Gerekçe:** HoReCa ana kanal, Trendyol 3. aydan itibaren test modunda, Instagram HoReCa ile eş zamanlı başlar. Tek sıralı değil, hibrit model.
**Etkilenen dosyalar:** `bilgi-tabani/satis-pipeline.md`
**Sonraki adım:** Pilot kafe listesi tamamlanınca ilk temas başlar
**Geri alınabilir mi?** Kısmen

---

### [2026-04-24] Filly's çok ajanlı yönetim sistemi kurulumu

**Kategori:** Genel / Altyapı
**Öneren:** Ömer (sistem mimarisi Claude ile birlikte tasarlandı)
**Onaylayan:** Ömer
**Gerekçe:** Tek kişilik ekip ile profesyonel bir marka yönetimi mümkün kılmak için 5 subagent + 1 Maestro mimarisi kurumsallaştırıldı. Composio üzerinden Gmail, Google Drive, Canva, Notion, Google Calendar, GitHub bağlandı.
**Etkilenen dosyalar:** Tüm proje yapısı (CLAUDE.md, .claude/agents/, bilgi-tabani/)
**Sonraki adım:** İlk canlı test — bir görev ile sistemin çalıştığını kanıtlamak
**Geri alınabilir mi?** Kısmen (mimari değiştirilebilir, ama tekrar kurmak iş yükü)

---

(yeni kararlar yukarıdan aşağıya kronolojik eklenir)

---

## KARAR KATEGORİLERİ

Arşiv büyüdükçe belirli kategoriler baskın olur. Şu an için gözlem:

- **Altyapı kararları:** sistem, tool, süreç değişiklikleri
- **Marka kararları:** slogan onayı, marka tonu kararları, tasarım yön kararları
- **Ürün kararları:** SKU ekleme/çıkarma, reçete onayı, ambalaj seçimi
- **Pazarlama kararları:** kampanya launch onayı, bütçe onayı, influencer anlaşmaları
- **Satış kararları:** kanal stratejisi, fiyatlandırma, distribütör anlaşması
- **Finansal/hukuki kararlar:** şirket kuruluş, tescil, sözleşme imzası, yatırım

---

## KAYIT KURALLARI

1. **Sadece Ömer'in açık onay verdiği kararlar** buraya yazılır. Taslak, öneri, tartışma dahil değildir.
2. **Kararlar silinmez.** Geri alınırsa yeni bir kayıt açılır ("X kararı geri alındı"), eskisi yerinde kalır.
3. **Karar geri alınabilir türdeyse** bu notta belirt — ileride ihtiyaç olduğunda kolay değiştirilebilsin.
4. **Etkilenen dosyaları belirt** — arşivden geri dönüp etki izi sürülebilsin.
5. **Yılda bir** Maestro büyük resim özeti çıkarır (yılın ana kararları).

---

**Not Maestro'ya:** Bu dosya sistemin hafızasıdır. Bir karar ileride sorgulandığında ("niye böyle yapmıştık?") bu dosyanın cevap vermesi gerekir. Kayıtları net, kısa, aranabilir tut. Uzun anlatımlar değil, gerekçe + etki. Ayrıntıyı ilgili `bilgi-tabani/` dosyasına yaz.
