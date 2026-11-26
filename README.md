# Proje Notları

İncelediğimiz açık kaynak projelerin bağlantıları ve kısa özetleri. Kaynak kodlar zaten GitHub'da kalıcı; burada kopyalanmadı, istendiğinde `git clone` ile indirilebilir. Özetler projelerin kendi README metinlerine dayanır, rakamlar ve iddialar doğrulanmadı.

Son güncelleme: 2026-11-26

## Projeler

### Yapay zekâ ağ geçidi ve yerel yapay zekâ

| Proje | Bağlantı | Ne işe yarar |
|---|---|---|
| OmniRoute | https://github.com/cheaper-inference/OmniRoute | AI araçlarını (Claude Code, Cursor, Cline vb.) tek uca bağlayıp yüzlerce sağlayıcıya yönlendirir. Otomatik fallback, ücretsiz kotaları birleştirme, token sıkıştırma. Next.js + TypeScript, MIT. |
| OpenJarvis (Stanford) | https://github.com/open-jarvis/OpenJarvis | Kendi donanımında çalışan kişisel yapay zekâ. Ollama, vLLM, llama.cpp destekler. Apache-2.0. Site: https://openjarvis.stanford.edu/ |
| Open WebUI | https://github.com/open-webui/open-webui | Kendi sunucunda çalışan, internetsiz de kullanılabilen yapay zekâ sohbet arayüzü. Ollama ve OpenAI uyumlu API'lere bağlanır. |
| AnythingLLM | https://github.com/Mintplex-Labs/anything-llm | Belgelerle sohbet, yapay zekâ ajanları, çok kullanıcılı hepsi bir arada uygulama. |
| Headroom | https://github.com/headroomlabs-ai/headroom | Ajanın okuduğu çıktıları, logları ve geçmişi LLM'e gitmeden sıkıştırır, daha az token harcatır. Sıkıştırma kendi makinende yapılır. `pip install headroom-ai` |
| claude-mem | https://github.com/thedotmack/claude-mem | Kodlama ajanlarının oturumlar arası hafızası. **Not:** kurulum hesap açtırır ve ödeme yöntemi isteyen 30 günlük deneme başlatır. |

### Medya ve ses

| Proje | Bağlantı | Ne işe yarar |
|---|---|---|
| ComfyUI | https://github.com/Comfy-Org/ComfyUI | Görsel ve video üretimi için modüler yapay zekâ motoru, kutu ve bağlantı tabanlı iş akışları. **Ekran kartı (GPU) ister.** |
| Buzz | https://github.com/chidiwilliams/buzz | Ses ve videoyu internetsiz yazıya döker ve çevirir (Whisper). YouTube bağlantısı ve canlı mikrofon destekler. |
| Upscayl | https://github.com/upscayl/upscayl | Ücretsiz yapay zekâ görsel büyütücü, masaüstü uygulaması. |
| rea-video | https://github.com/JuneYaooo/rea-video | Bir videoyu sahne sahne çözümler: çekim mi, yapay zekâ mı, kod mu; nasıl yeniden yapılır. Çıktı `VIDEO.md`. Claude Code ve Codex içinde çalışır. |

### Diğer

| Proje | Bağlantı | Ne işe yarar |
|---|---|---|
| Node.js | https://github.com/nodejs/node | JavaScript çalışma ortamının kaynak kodu. Çok büyük (~1 GB). Kullanmak için nodejs.org'daki hazır kurulum yeterli. |

## Skill koleksiyonları

| Koleksiyon | Bağlantı | İçerik |
|---|---|---|
| Superpowers | https://github.com/obra/superpowers | Kodlama ajanları için yazılım geliştirme yöntemi: beyin fırtınası, plan yazma, TDD, hata ayıklama, kod inceleme, git worktree, alt ajanlar (yaklaşık 15 skill). |
| Remotion skills | https://github.com/remotion-dev/skills | Remotion (kodla video yapımı) projeleri için en iyi uygulamalar: altyazı, harita, çok ortamlı içerik vb. Kurulum: `npx skills add remotion-dev/skills` |

## Tek tek istenen skill'ler

Komutlar `npx skills add <depo> --skill <ad>` biçiminde. Bunlar kendi bilgisayarında çalıştırılırsa betikleri ve dosyalarıyla birlikte kurulur.

| Skill | Depo | Not |
|---|---|---|
| grill-me (+ grilling) | https://github.com/mattpocock/skills | Fikrini turlar halinde sorgulatır. İkisi birlikte gerekir. |
| agent-browser | https://github.com/vercel-labs/agent-browser | Tarayıcı otomasyonu. Ücretsiz planda tarayıcıyı Claude'un kullanması dahil değil. |
| find-skills | https://github.com/vercel-labs/skills | Yeni skill bulmaya yardım eder. |
| web-design-guidelines | https://github.com/vercel-labs/agent-skills | Arayüz kodunu erişilebilirlik ve tasarım kurallarına göre denetler. |
| canvas-design | https://github.com/anthropics/skills | Afiş ve sanat tarzı tasarımlar (PNG/PDF). |
| seo-audit | https://github.com/coreyhaines31/marketingskills | SEO denetimi ve rapor. |
| video-lens | https://github.com/kar2phi/video-lens | YouTube videosunu özetleyip HTML rapor yapar. Betiklere bağlı, kendi bilgisayarında kurulmalı. Paylaşma özelliği `video-lens.org`'a içerik yükler. |
| media-use | https://github.com/heygen-com/hyperframes | Video için müzik, ses, görsel üretimi. HeyGen hesabı ve kredi ister, kullanım bilgisi gönderir. Kendi bilgisayarında kurulmalı. |
| uizze | https://uizze.sh/ | Kurulamadı, siteye erişilemedi. Doğru komut ya da GitHub bağlantısı gerekiyor. |

## Yapılacaklar

- [ ] OpenJarvis'i kendi bilgisayarına kur ve dene.
- [ ] Hangi projeleri gerçekten kullanacağına karar ver (hepsini kurmaya gerek yok).
- [ ] Bu projelerle ne yapmak istediğini bu dosyaya yaz.
