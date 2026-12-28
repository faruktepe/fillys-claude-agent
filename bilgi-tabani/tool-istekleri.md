# TOOL İSTEKLERİ KUYRUĞU

Bu dosya ajanların ihtiyaç duydukları ama henüz bağlı olmayan Composio toolkit'lerinin / MCP'lerin listesidir. Maestro tarafından yönetilir. Ömer onay verdikçe listeden işlenir.

## Durum Kodları

- **BEKLEMEDE:** Ajan önerdi, Ömer henüz karar vermedi
- **ONAYLI:** Ömer onay verdi, ama teknik kurulum yapılmadı
- **BAĞLANDI:** Composio'da aktif, ajan kullanabiliyor
- **REDDEDİLDİ:** Ömer uygun bulmadı (gerekçeyle)
- **ARTIK KULLANILMIYOR:** Bağlı ama son 30 gündür hiçbir ajan çağırmadı — kaldırılabilir

## Mevcut Bağlı Olanlar (Faz 1)

| Toolkit | Hangi ajan kullanır | Durum |
|---|---|---|
| Gmail | satis-dagitim, pazarlama-buyume, Maestro | BAĞLANDI |
| Google Drive | Tümü (okuma-yazma ortak alan) | BAĞLANDI |
| Canva | marka-yaratici | BAĞLANDI |
| Notion | Maestro, tümü (ortak hafıza) | BAĞLANDI |
| Google Calendar | Maestro, satis-dagitim | BAĞLANDI |
| GitHub | (şimdilik pasif) | BAĞLANDI |

## Kurulan Skill'ler (2026-04-26)

### marka-yaratici
| Skill | Yol | Ne Yapar |
|---|---|---|
| hue | ~/.claude/skills/hue | URL/ekran görüntüsünden tam marka tasarım sistemi |
| creative-director | ~/.claude/skills/creative-director | 20+ metodoloji ile reklam konsepti, Cannes kalibreli puanlama |

### pazarlama-buyume
| Skill | Yol | Ne Yapar |
|---|---|---|
| agentic-seo | ~/.claude/skills/agentic-seo | 16 alt-beceri SEO analizi |
| claude-ads (20 alt-skill) | ~/.claude/skills/ads* | Meta/TikTok/Google/LinkedIn/YouTube reklam denetimi |
| claude-blog (22 alt-skill) | ~/.claude/skills/blog* | Blog + içerik üretimi, SEO + AI alıntı optimize |
| social-captions | ~/.claude/skills/social-captions | 7 platform için caption (Instagram, TikTok, YouTube Shorts vb.) |

### satis-dagitim
| Skill | Yol | Ne Yapar |
|---|---|---|
| mck-ppt | ~/.claude/skills/mck-ppt | McKinsey tarzı 70 düzen deseni ile pitch deck |

### Maestro + skill-arastirma
| Skill | Yol | Ne Yapar |
|---|---|---|
| google-ai-mode | ~/.claude/skills/google-ai-mode | Google AI Mode ile derin web araştırması (token tasarrufu) |
| project-memory | ~/.claude/skills/project-memory | Proje kararları, hatalar, key facts takibi |

### Kurulmayan (gereksinim sorunu)
| Skill | Sorun |
|---|---|
| claude-seo | Python 3.10+ gerekiyor, sistemde 3.9 var (agentic-seo aynı işi yapıyor) |

---

## Yeni İstekler

### Mevcut Bağlı Eklenenler (2026-04-26)

| Toolkit | Hangi ajan kullanır | Durum |
|---|---|---|
| Google Sheets | Maestro, finans-hukuk, satis-dagitim | BAĞLANDI |
| Google Docs | Maestro, tüm ajanlar (rapor şablonu) | BAĞLANDI |

---

## Skill İstekleri (2026-04-26) — skill-arastirma ajani raporu

### ÖNCE KUR — Hazır Skill'ler (GitHub'da mevcut)

## [2026-04-26] pazarlama-buyume — content-calendar skill
- **Durum:** BEKLEMEDE (Ömer onayı gerekli 🟢)
- **Kaynak:** https://github.com/OpenClaudia/openclaudia-skills
- **Gerekçe:** 30 günlük sosyal medya takvimi üretir, Instagram/TikTok platform ayrımı yapar
- **Kullanım senaryosu:** Haftalık Instagram içerik planı otomatik oluşturma
- **Alternatif:** Manuel plan (çok zaman alır)
- **Tahmini fayda:** İçerik planı hazırlık süresini %80 azaltır
- **Ömer'in kararı:**

## [2026-04-26] pazarlama-buyume — seo-audit + competitor-analysis skill
- **Durum:** BEKLEMEDE (Ömer onayı gerekli 🟢)
- **Kaynak:** https://github.com/aaron-he-zhu/seo-geo-claude-skills
- **Gerekçe:** 20 SEO & GEO skill — rakip analizi, keyword araştırması, içerik açığı tespiti
- **Kullanım senaryosu:** Trendyol + web SEO optimizasyonu, rakip krema markalarının dijital varlığı analizi
- **Tahmini fayda:** SEO/rakip analiz raporları otomatik üretilir
- **Ömer'in kararı:**

## [2026-04-26] finans-hukuk — financial-analyst skill (Anthropic resmi)
- **Durum:** BEKLEMEDE (Ömer onayı gerekli 🟢)
- **Kaynak:** https://github.com/anthropics/claude-cookbooks/blob/main/skills/custom_skills/creating-financial-models/SKILL.md
- **Gerekçe:** DCF modeli, senaryo planlama, duyarlılık analizi, Excel çıktısı — Anthropic'in resmi skill'i
- **Kullanım senaryosu:** Filly's finansal model, yatırımcı sunumu, break-even analizi
- **Tahmini fayda:** Finansal model hazırlık süresi %60 azalır
- **Ömer'in kararı:**

## [2026-04-26] finans-hukuk — claude-legal-skill
- **Durum:** BEKLEMEDE (Ömer onayı gerekli 🟢)
- **Kaynak:** https://github.com/evolsb/claude-legal-skill
- **Gerekçe:** Sözleşme inceleme, risk tespiti, madde bazlı checklist, redline çıktısı
- **Kullanım senaryosu:** HoReCa B2B sözleşme şablonu inceleme, tedarikçi anlaşmaları
- **Tahmini fayda:** Sözleşme inceleme süresi %50 azalır
- **Ömer'in kararı:**

---

### YAZILACAK — Filly's Özel Skill'ler (skill-creator ile)

## [2026-04-26] satis-dagitim — filly-horeca-pitch skill
- **Durum:** BEKLEMEDE (Ömer onayı gerekli 🟢)
- **Gerekçe:** HoReCa (kafe/otel/restoran) alıcılarına özel sunum taslağı — Türkiye HoReCa fiyat dili, MOQ, lojistik şartları, ürün fayda kartı. Mevcut pptx skill'ini temel alır.
- **Kullanım senaryosu:** Kronotrop, Coffee Department vb. kafe zinciri pitch toplantıları
- **Çaba:** Az (~45 dk, skill-creator ile)
- **Ömer'in kararı:**

## [2026-04-26] uretim-operasyon — filly-gida-spec-sheet skill
- **Durum:** BEKLEMEDE (Ömer onayı gerekli 🟢)
- **Gerekçe:** Ürün spesifikasyon formu — Türk Gıda Kodeksi bölümleri, alerjen beyanı, ENKA parametreleri şablonu. Labneh Plus lansmanından önce gerekli.
- **Kullanım senaryosu:** Her yeni SKU için hazır spec sheet üretimi
- **Çaba:** Orta (~1.5 saat, skill-creator ile)
- **Ömer'in kararı:**

## [2026-04-26] marka-yaratici — filly-naming-copy-tr skill
- **Durum:** BEKLEMEDE (Ömer onayı gerekli 🟢)
- **Gerekçe:** Türkiye gıda/FMCG sektörüne özgü ürün adı + kısa copy üretir; Filly's marka rehberine referans verir
- **Çaba:** Az (~30 dk, skill-creator ile)
- **Ömer'in kararı:**

---

---

## Maestro Şef Skill Araştırması (2026-04-26)

### COMPOSIO MCP ÖNERİLERİ

## [2026-04-26] Maestro — Slack
- **Durum:** BEKLEMEDE (Ömer onayı gerekli 🟢)
- **Kaynak:** https://composio.dev/toolkits/slack
- **Gerekçe:** Ajan görevleri tamamlandığında ve 🔴 KIRMIZI eşik tetiklendiğinde Ömer'e anlık mobil bildirim gönderilir. Şu an Ömer Notion'u manuel açıp kontrol etmek zorunda — Slack ile her önemli gelişme cebine gelir.
- **Kullanım senaryosu:** "AROMSA numunesi hazır" bildirimi, haftalık KPI özeti, kritik karar uyarısı
- **Alternatif:** Gmail bildirimi (zaten var ama e-posta daha yavaş, mobil push yok)
- **Tahmini fayda:** Ömer'in günde 3-4 kez Notion açma ihtiyacı ortadan kalkar
- **Ömer'in kararı:**

## [2026-04-26] Maestro — Firecrawl
- **Durum:** BEKLEMEDE (Ömer onayı gerekli 🟢)
- **Kaynak:** https://composio.dev/toolkits/firecrawl
- **Gerekçe:** Web scraping ve büyük ölçekli veri çekme. Rakip krema markalarının fiyat/ürün değişikliklerini otomatik izlemek, Trendyol ürün listelerini taramak için gerekli. Şu an manuel araştırma yapılıyor.
- **Kullanım senaryosu:** Three/Beanie gibi rakiplerin Trendyol fiyatlarını haftalık izleme, yeni rakip ürün girişlerini otomatik tespit
- **Alternatif:** Manuel web araştırması (zaman alıcı, sistematik değil)
- **Tahmini fayda:** Rakip izleme otomatikleşir, pazarlama + satış ajanı daha güncel veri ile çalışır
- **Ömer'in kararı:**

## [2026-04-26] Maestro — Telegram
- **Durum:** BEKLEMEDE (Ömer onayı gerekli 🟢)
- **Kaynak:** https://composio.dev/toolkits/telegram
- **Gerekçe:** Slack'e alternatif. Türkiye'de Slack kurumsal abonelik gerektiriyor; Telegram ücretsiz ve yaygın. Bot üzerinden anlık ajan bildirimleri gönderilebilir.
- **Kullanım senaryosu:** Maestro → Ömer'e "Bu haftanın öncelikleri hazır" mesajı, kritik karar bildirimi
- **Alternatif:** Slack (kurumsal), Gmail (yavaş)
- **Tahmini fayda:** Slack'ten daha düşük maliyetle aynı anlık bildirim kapasitesi
- **Ömer'in kararı:**

### CLAUDE SKILL ÖNERİLERİ

## [2026-04-26] Maestro — context-mode skill
- **Durum:** BEKLEMEDE (Ömer onayı gerekli 🟢)
- **Kaynak:** https://github.com/mksglu/context-mode (10.1k⭐)
- **Gerekçe:** Context window optimizasyonu — 14 platformda çıktıyı %98 azaltır. Maestro her oturumda bilgi-tabani/ dosyalarını okuyarak çok token harcıyor. Bu skill token kullanımını dramatik biçimde düşürür = hem hız hem maliyet avantajı.
- **Kullanım senaryosu:** Uzun Filly's oturumlarında context dolmadan önce otomatik optimizasyon
- **Alternatif:** Manuel /compact komutu (reaktif, proaktif değil)
- **Tahmini fayda:** Oturum başına token tüketimi %60-80 azalır, context limit daha geç dolunur
- **Ömer'in kararı:**

## [2026-04-26] Maestro — token-optimizer skill
- **Durum:** BEKLEMEDE (Ömer onayı gerekli 🟢)
- **Kaynak:** https://github.com/alexgreensh/token-optimizer (657⭐)
- **Gerekçe:** Token verimsizliklerini tespit eder ve context kalitesini bozmadan düzeltir. context-mode'u tamamlar — biri optimize eder, diğeri analiz eder.
- **Kullanım senaryosu:** Haftalık "Bu oturumda token nereye gitti?" analizi, gereksiz context tüketimini erken tespit
- **Alternatif:** context-mode tek başına (analiz eksik kalır)
- **Tahmini fayda:** Token optimizasyonu ölçülebilir hale gelir
- **Ömer'in kararı:**

## [2026-04-26] Maestro — ClaudeForge skill
- **Durum:** BEKLEMEDE (Ömer onayı gerekli 🟡)
- **Kaynak:** https://github.com/alirezarezvani/ClaudeForge (354⭐)
- **Gerekçe:** CLAUDE.md instruction dosyalarını ajansal iş akışları için otomatik üretir ve optimize eder. Filly's sistemi büyüdükçe CLAUDE.md'nin güncellenmesi gerekecek — bu skill süreci hızlandırır.
- **Kullanım senaryosu:** Yeni ajan eklendiğinde veya sistem genişlediğinde CLAUDE.md'yi otomatik güncellemek
- **Alternatif:** Manuel CLAUDE.md düzenleme (zaman alıcı, hata riski)
- **Tahmini fayda:** Sistem bakım süresi %50 azalır
- **Ömer'in kararı:**

---

## Nasıl Eklenir

Ajanlar şu formatı kullanır:

```
## [2026-04-24] pazarlama-buyume — Meta Ads Library
- **Durum:** BEKLEMEDE
- **Gerekçe:** Rakip reklam analizi için Meta'nın resmi reklam kütüphanesine erişim gerekiyor
- **Kullanım senaryosu:** Three, Beanie gibi rakiplerin aktif reklamlarını tarayıp yapısını analiz etmek
- **Alternatif:** Web scraping (daha yavaş ve yasal risk)
- **Tahmini fayda:** Rakip kampanya analizi süresi %70 azalır
- **Ömer'in kararı:** 
```

---

## Yeni Kurulan Skill'ler (2026-12-13) — Otomatik Araştırma

### Güvenlik Filtresini Geçenler (20.000+ yıldız, 6 ay içi commit, belgelenmiş)

## [2026-12-13] Maestro + Tüm Ajanlar — obra/superpowers
- **Durum:** KURULDU (2026-12-13)
- **Kaynak:** https://github.com/obra/superpowers
- **Yıldız:** ~337.000 ⭐ (güvenlik filtresini geçti)
- **Son commit:** v7.1.0 (aktif geliştirme)
- **Gerekçe:** Ajansal çalışma metodolojisi — görev planlaması, brainstorming, güvenli worktree, küçük hata düzeltme patikası
- **Kullanım senaryosu:** Maestro + tüm Filly's ajanları için üretken yazılım metodolojisi
- **Yol:** .claude/skills/superpowers
- **Ömer'in kararı:** OTOMATİK KURULDU — güvenlik filtresi geçti

## [2026-12-13] Finans/Marka/Pazarlama — anthropics/skills (resmi)
- **Durum:** KURULDU (2026-12-13)
- **Kaynak:** https://github.com/anthropics/skills
- **Yıldız:** ~150.600 ⭐ (güvenlik filtresini geçti)
- **Son commit:** 2026-10-21 (aktif Anthropic bakımı)
- **Gerekçe:** Anthropic'in resmi skill koleksiyonu — pdf/docx/xlsx/pptx/brand-guidelines/canvas-design/web-artifacts-builder/skill-creator
- **Alt skill'ler (Filly'e özel):**
  - finans-hukuk → pdf, docx, xlsx, pptx
  - marka-yaratici → brand-guidelines, canvas-design
  - pazarlama-buyume → web-artifacts-builder
  - skill-arastirma → skill-creator
- **Yol:** .claude/skills/anthropics-skills
- **Ömer'in kararı:** OTOMATİK KURULDU — güvenlik filtresi geçti

## [2026-12-16] pazarlama-buyume + skill-arastirma — mvanhorn/last30days-skill
- **Durum:** KURULDU (2026-12-16)
- **Kaynak:** https://github.com/mvanhorn/last30days-skill
- **Yıldız:** ~63.000 ⭐ (güvenlik filtresini geçti: 20k+, aktif v3/v4, belgelenmiş)
- **Son commit:** v3.0.0 Eylül 2026, v4 pipeline aktif
- **Gerekçe:** Son 30 günün trendlerini Reddit, X, YouTube ve web'den tarayan ajansal araştırma motoru — rakip izleme ve güncel kampanya araştırması için ideal
- **Kullanım senaryosu:** pazarlama-buyume → rakip marka kampanya takibi, TikTok/Instagram trend yakalama; skill-arastirma → yeni skill ekosistemi haberleri
- **Yol:** .claude/skills/last30days-skill
- **Ömer'in kararı:** OTOMATİK KURULDU — güvenlik filtresi geçti

### Güvenlik Filtresini GEÇEMEYEN Önceki BEKLEMEDE Skill'ler

| Skill | Yıldız | Durum |
|---|---|---|
| context-mode (mksglu) | 10.100 ⭐ | ❌ < 20k — ELEME |
| token-optimizer (alexgreensh) | 657 ⭐ | ❌ < 20k — ELEME |
| ClaudeForge (alirezarezvani) | 354 ⭐ | ❌ < 20k — ELEME |
| content-calendar (OpenClaudia) | Bilinmiyor | ❌ Doğrulanamadı — ELEME |
| seo-geo-claude-skills (aaron-he-zhu) | Bilinmiyor | ❌ Doğrulanamadı — ELEME |
| claude-legal-skill (evolsb) | Bilinmiyor | ❌ Doğrulanamadı — ELEME |


## [2026-12-19] pazarlama-buyume + finans-hukuk — alirezarezvani/claude-skills
- **Durum:** KURULDU (2026-12-19)
- **Kaynak:** https://github.com/alirezarezvani/claude-skills
- **Yıldız:** ~31.400 ⭐ (filtre geçti); son sürüm v2.14.20 (2026-12-03); README belgeli
- **Gerekçe:** 435 skill; pazarlama, finans, compliance alanları Filly's ajanlarına uygun
- **Yol:** .claude/skills/alirezarezvani-claude-skills
- **Ömer'in kararı:** OTOMATİK KURULDU — güvenlik filtresi geçti

## [2026-12-19] Maestro + skill-arastirma — mattpocock/skills
- **Durum:** KURULDU (2026-12-19)
- **Kaynak:** https://github.com/mattpocock/skills
- **Yıldız:** ~352.000 ⭐; son commit 2026-12-18
- **Gerekçe:** Genel ajan/mühendislik iş akışı skill'leri; Filly's alanına doğrudan katkısı sınırlı (mühendislik ağırlıklı)
- **Yol:** .claude/skills/mattpocock-skills
- **Ömer'in kararı:** OTOMATİK KURULDU — güvenlik filtresi geçti

## [2026-12-22] Maestro — garrytan/gstack
- **Durum:** BEKLEMEDE (filtre geçti, kurulum engellendi — Ömer onayı gerekli)
- **Kaynak:** https://github.com/garrytan/gstack (~145k⭐, MIT, son commit 2026-12-22)
- **Gerekçe:** Slash-command tabanlı iş akışı skill'leri; ağırlık mühendislik, Filly's'e katkısı sınırlı
- **Ömer'in kararı:**

## [2026-12-22] Maestro — affaan-m/everything-claude-code
- **Durum:** BEKLEMEDE (filtre geçti, kurulum engellendi — Ömer onayı gerekli)
- **Kaynak:** https://github.com/affaan-m/everything-claude-code (~326k⭐, MIT, son commit 2026-12-21)
- **Gerekçe:** Ajan harness optimizasyonu (agents/skills/hooks); çok büyük repo, hook içerir — kurulum öncesi inceleme önerilir
- **Ömer'in kararı:**

## [2026-12-28] pazarlama-buyume — coreyhaines31/marketingskills
- **Durum:** BEKLEMEDE (filtre geçti, kurulum otomatik mod tarafından engellendi — Ömer onayı gerekli)
- **Kaynak:** https://github.com/coreyhaines31/marketingskills (~68.9k⭐, MIT, son commit 2026-12-22, README belgeli)
- **Gerekçe:** CRO, copywriting, SEO, analytics, growth skill'leri — Filly's pazarlama ajanına doğrudan uygun
- **Ömer'in kararı:**

## [2026-12-28] Maestro — JuliusBrussee/caveman
- **Durum:** BEKLEMEDE (filtre geçti, kurulum engellendi — Ömer onayı gerekli)
- **Kaynak:** https://github.com/JuliusBrussee/caveman (~129k⭐, Apache-2.0/MIT, son commit 2026-12-23)
- **Gerekçe:** Çıktı token'ını azaltır (iddia: ~%65, doğrulanmadı) — token ekonomisi protokolüne uygun. README'de mimari/kaynak bölümü kısmi.
- **Ömer'in kararı:**
