# SKİLL ARAŞTIRMA DİYALOG GÜNLÜĞÜ

> **Sahip ajan:** skill-arastirma
> **Yöneten:** Maestro (3 günde bir tetikler)
> **Son güncelleme:** 2026-04-26

Her araştırma döngüsünden sonra skill-arastirma ajani bu dosyayı günceller.

---

## [2026-04-26] Diyalog #1 — Sistem Kurulum

- **Tetikleyen:** Ömer (sistem kurulumu)
- **Araştırılan alan:** Tüm ajanlar + Maestro (ilk kapsamlı tarama)
- **Kurulan skill'ler:**
  - marka-yaratici: hue, creative-director
  - pazarlama-buyume: agentic-seo, claude-ads (20 alt-skill), claude-blog (22 alt-skill), social-captions
  - satis-dagitim: mck-ppt
  - Maestro: google-ai-mode, project-memory
- **BEKLEMEDE olanlar:**
  - content-calendar (pazarlama-buyume)
  - seo-audit + competitor-analysis (pazarlama-buyume)
  - financial-analyst (finans-hukuk)
  - claude-legal-skill (finans-hukuk)
  - filly-horeca-pitch (satis-dagitim) — yazılacak
  - filly-gida-spec-sheet (uretim-operasyon) — yazılacak
  - filly-naming-copy-tr (marka-yaratici) — yazılacak
  - context-mode (Maestro)
  - token-optimizer (Maestro)
  - ClaudeForge (Maestro)
- **Firecrawl bağlandı:** ✅ (2026-04-26, 650 kredi)
- **Bir sonraki diyalog için not:** context-mode ve token-optimizer GitHub içeriklerini Firecrawl ile tara, abartılı iddia doğrulan mı değerlendir. Firecrawl sitesindeki skill dosyalarını da tara.

---

(yeni diyaloglar buraya eklenir)

---

## [2026-12-16] Araştırma #3 — Otomatik Rutin (3 günlük döngü)

- **Tetikleyen:** Zamanlanmış görev (fillys-skill-arastirma rutini, 05:00 UTC)
- **Önceki araştırma:** 2026-12-13 (3 gün önce — zamanında)
- **Taranan kaynaklar:**
  - github.com: claude code skill 2026 araması
  - github.com/topics: claude-agents, claude-agent-sdk, claude-code-agents
  - dev.to / medium.com: 2026 yeni skill rehberleri
  - trendshift.io: trending repos
  - reddit.com/r/ClaudeAI: topluluk tavsiyeleri
- **Güvenlik filtresi (20.000+ yıldız, 6 ay içi commit, belgelenmiş README):**
  - Değerlendirilen: 10+ repo
  - Filtreyi geçen: **1 repo**
- **Kurulan skill'ler:**
  1. `mvanhorn/last30days-skill` (~63k ⭐) → .claude/skills/last30days-skill → pazarlama-buyume + skill-arastirma
- **Elenenler:**
  - `OneWave-AI/claude-skills` (~170-210 ⭐) — < 20k eşiği: ELEME
  - `ComposioHQ/awesome-claude-skills` (~73-80k ⭐) — Kurated liste, install edilebilir skill değil
- **Agent dosyaları güncellendi:** pazarlama-buyume.md, skill-arastirma.md (KURULU SKİLL'LER bölümü güncellendi)
- **Telegram bildirimi:** ✅ gönderildi
- **Sonraki araştırma tarihi:** 2026-12-19 (3 gün sonra, 05:00 UTC)

---

## [2026-12-13] Araştırma #2 — Otomatik Rutin (3 günlük döngü)

- **Tetikleyen:** Zamanlanmış görev (fillys-skill-arastirma rutini, 05:00 UTC)
- **Önceki araştırma:** 2026-04-26 (~231 gün arayla ilk otomatik çalışma)
- **Taranan kaynaklar:**
  - github.com: claude code skill araması
  - github.com/topics: anthropic agent skills
  - dev.to / medium.com: 2026 yeni skill rehberleri
  - composio.dev + firecrawl.dev: top skill listeleri
  - trendshift.io: trending repos
- **Güvenlik filtresi (20.000+ yıldız, 6 ay içi commit, belgelenmiş README):**
  - Değerlendirilen: 10+ repo
  - Filtreyi geçen: **2 repo**
- **Kurulan skill'ler:**
  1. `obra/superpowers` (~337k ⭐) → .claude/skills/superpowers → Maestro + tüm ajanlar
  2. `anthropics/skills` (~150k ⭐) → .claude/skills/anthropics-skills → finans-hukuk, marka-yaratici, pazarlama-buyume, skill-arastirma
- **Elenenler:** context-mode, token-optimizer, ClaudeForge, content-calendar, seo-geo-claude-skills, claude-legal-skill (20k yıldız eşiği veya doğrulama başarısızlığı)
- **Agent dosyaları güncellendi:** finans-hukuk.md, marka-yaratici.md, pazarlama-buyume.md, skill-arastirma.md (KURULU SKİLL'LER bölümü eklendi)
- **Telegram bildirimi:** ✅ gönderildi
- **Sonraki araştırma tarihi:** 2026-12-16 (3 gün sonra, 05:00 UTC)


---

## [2026-12-19] Araştırma #4 — Otomatik Rutin (3 günlük döngü)

- **Önceki araştırma:** 2026-12-16 (zamanında)
- **Taranan kaynaklar:** github.com skill araması, dev.to/medium haftalık, reddit r/ClaudeAI (doğrudan sonuç yok, dolaylı kaynaklar), GitHub repo sayfaları (WebFetch ile yıldız/commit doğrulama; gh API kapsam dışı)
- **Filtreyi geçen:** 2 repo
- **Kurulan:** mattpocock/skills (~352k⭐, commit 2026-12-18), alirezarezvani/claude-skills (~31.4k⭐, v2.14.20 2026-12-03)
- **Elenenler:** OneWave-AI/claude-skills (<20k), awesome-list repoları (kurulabilir skill değil)
- **Not:** alirezarezvani repo 52MB; .git klasörleri silindi. Kurulum öncesi içerik denetimi yapılmadı — Ömer incelemeli.
- **Telegram bildirimi:** ❌ api.telegram.org ağ politikası tarafından engellendi (403); PushNotification kullanıldı
- **Sonraki araştırma tarihi:** 2026-12-22 (05:00 UTC)


---

## [2026-12-22] Araştırma #5 — Otomatik Rutin (3 günlük döngü)

- **Önceki araştırma:** 2026-12-19 (zamanında)
- **Taranan kaynaklar:** github.com skill araması, haftalık yeni sürüm taraması, reddit/blog derlemeleri (doğrudan reddit sonucu yok), GitHub repo + commits sayfaları (WebFetch)
- **Filtreyi geçen:** 2 repo
  - `garrytan/gstack` (~145k⭐, MIT, son commit 2026-12-22, README belgeli) — mühendislik odaklı, Filly's alanına katkısı sınırlı
  - `affaan-m/everything-claude-code` (~326k⭐, MIT, son commit 2026-12-21, README belgeli) — mühendislik/harness odaklı
- **Elenenler:** `gsd-build/get-shit-done` (arşivlendi, README taşındı), OneWave-AI/claude-skills (<20k), awesome-list repoları
- **Kurulan:** YOK — otomatik mod sınıflandırıcısı git clone adımını engelledi. Kurulum Ömer onayına bırakıldı.
- **Agent dosyaları:** değişmedi
- **Sonraki araştırma tarihi:** 2026-12-25 (05:00 UTC)


---

## [2026-12-25] Araştırma #6 — Otomatik Rutin (3 günlük döngü)

- **Önceki araştırma:** 2026-12-22 (zamanında)
- **Taranan kaynaklar:** web araması (yeni sürümler, trending skill repoları), GitHub repo sayfası (WebFetch)
- **Filtreyi geçen (yeni):** 0
- **Elenenler:** davila7/claude-code-templates (~35k⭐, MIT ama son commit tarihi doğrulanamadı → kesin kural gereği ELEME; ayrıca şablon/CLI koleksiyonu)
- **Kurulan:** YOK
- **Bekleyen (Ömer onayı):** garrytan/gstack, affaan-m/everything-claude-code (2026-12-22'den beri)
- **Telegram bildirimi:** ❌ api.telegram.org ağ politikasıyla engelli (403); PushNotification kullanıldı
- **Sonraki araştırma tarihi:** 2026-12-28 (05:00 UTC)


---

## [2026-12-28] Araştırma #7 — Otomatik Rutin (3 günlük döngü)

- **Önceki araştırma:** 2026-12-25 (zamanında)
- **Taranan kaynaklar:** web araması (trending/yeni skill repoları, 20k+ yıldız), GitHub repo + commits sayfaları (WebFetch)
- **Filtreyi geçen (yeni):** 2 — coreyhaines31/marketingskills (~68.9k⭐, commit 2026-12-22), JuliusBrussee/caveman (~129k⭐, commit 2026-12-23)
- **Kurulan:** YOK — git clone otomatik mod sınıflandırıcısı tarafından engellendi. Ömer onayı bekliyor (gstack ve everything-claude-code ile birlikte 4 bekleyen).
- **Telegram bildirimi:** Gönderilmedi (api.telegram.org önceki çalışmalarda engelli; PushNotification kullanıldı)
- **Sonraki araştırma tarihi:** 2026-12-31 (05:00 UTC)


---

## [2026-12-31] Araştırma #8 — Otomatik Rutin (3 günlük döngü)

- **Önceki araştırma:** 2026-12-28 (zamanında)
- **Taranan kaynaklar:** 2 web araması (trending/yeni skill repoları). Arama indeksi eski (en yeni sonuçlar ~Eylül 2026); Aralık 2026'ya ait yeni repo çıkmadı.
- **Filtreyi geçen (yeni):** 0
- **Kurulan:** YOK
- **Bekleyen (Ömer onayı):** garrytan/gstack, affaan-m/everything-claude-code, coreyhaines31/marketingskills, JuliusBrussee/caveman (4 adet)
- **Telegram bildirimi:** Atlanmadı/gönderilmedi (api.telegram.org önceki çalışmalarda engelli); PushNotification kullanıldı
- **Sonraki araştırma tarihi:** 2027-01-03 (05:00 UTC)


---

## [2027-01-01] Araştırma #9 — Otomatik Rutin (3 günlük döngü)

- **Önceki araştırma:** 2026-12-31 (zamanında)
- **Taranan kaynaklar:** 2 web araması (trending/yeni skill repoları, haftalık sürümler). Yeni, doğrulanabilir repo çıkmadı (sonuçlar awesome-list ve eski içerik; Claude Code 2.1.353 MCP skills GA notu bilgi amaçlı).
- **Filtreyi geçen (yeni):** 0
- **Kurulan:** YOK
- **Bekleyen (Ömer onayı):** garrytan/gstack, affaan-m/everything-claude-code, coreyhaines31/marketingskills, JuliusBrussee/caveman (4 adet)
- **Sonraki araştırma tarihi:** 2027-01-04 (05:00 UTC)
