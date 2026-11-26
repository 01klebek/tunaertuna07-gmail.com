# Proje Notları

İncelediğimiz açık kaynak projelerin bağlantıları ve kısa özetleri. Kaynak kodlar zaten GitHub'da kalıcı; burada kopyalanmadı, istendiğinde `git clone` ile indirilebilir. Özetler projelerin kendi README metinlerine dayanır, rakamlar ve iddialar doğrulanmadı.

Son güncelleme: 2026-11-26

## Projeler

### Yapay zekâ ağ geçidi ve yerel yapay zekâ

| Proje | Bağlantı | Ne işe yarar |
|---|---|---|
| OmniRoute | https://github.com/cheaper-inference/OmniRoute (eski adres `diegosouzapw/OmniRoute` buraya yönlenir) | AI araçlarını (Claude Code, Cursor, Cline vb.) tek uca bağlayıp yüzlerce sağlayıcıya yönlendirir. Otomatik fallback, ücretsiz kotaları birleştirme, token sıkıştırma. Next.js + TypeScript, MIT. |
| OpenJarvis (Stanford) | https://github.com/open-jarvis/OpenJarvis | Kendi donanımında çalışan kişisel yapay zekâ. Ollama, vLLM, llama.cpp destekler. Apache-2.0. Site: https://openjarvis.stanford.edu/ |
| Open WebUI | https://github.com/open-webui/open-webui | Kendi sunucunda çalışan, internetsiz de kullanılabilen yapay zekâ sohbet arayüzü. Ollama ve OpenAI uyumlu API'lere bağlanır. |
| AnythingLLM | https://github.com/Mintplex-Labs/anything-llm | Belgelerle sohbet, yapay zekâ ajanları, çok kullanıcılı hepsi bir arada uygulama. |
| FreeLLMAPI | https://github.com/tashfeenahmed/freellmapi | Onlarca sağlayıcının ücretsiz kotalarını tek bir OpenAI uyumlu uçta toplayan yönlendirici. Anahtarlar şifreli saklanır, limit dolunca diğer sağlayıcıya geçer. Docker gerekir. Kurulum: https://freellmapi.co/install.sh betiği (önce oku), panel `localhost:3001`. **Not:** model listesini imzalı bir kaynaktan otomatik günceller, ücretsiz kurulum güncellemeleri 30 gün geç alır, yıllık ücretli plan var ($19/yıl). Sağlayıcıların kullanım şartları depoda ayrıca incelenmiş (`docs/en/architecture/00-high-level-index.md`). |
| 9Router | https://github.com/decolua/9router | OmniRoute'a benzer: AI kodlama araçlarını 40'tan fazla sağlayıcıya bağlar, token tasarrufu ve otomatik fallback sağlar. Kurulum: `npm install -g 9router` ve `9router`, panel `localhost:20128`, araçlarda adres `http://localhost:20128/v1`. |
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
| REA (Reverse Engineer Anything) | https://github.com/morluto/rea | İkili dosyaları, uygulamaları ve çalışma anı davranışını tersine mühendislikle incelemek için tek bir MCP sunucusu. Site: https://rea.tools/. Güvenlik araştırması gibi amaçlar içindir, yalnızca izinli olduğun yazılımlar üzerinde kullan. |

## Skill koleksiyonları

| Koleksiyon | Bağlantı | İçerik |
|---|---|---|
| Superpowers | https://github.com/obra/superpowers | Kodlama ajanları için yazılım geliştirme yöntemi: beyin fırtınası, plan yazma, TDD, hata ayıklama, kod inceleme, git worktree, alt ajanlar (yaklaşık 15 skill). |
| Remotion skills | https://github.com/remotion-dev/skills | Remotion (kodla video yapımı) projeleri için en iyi uygulamalar: altyazı, harita, çok ortamlı içerik vb. Kurulum: `npx skills add remotion-dev/skills` |
| ECC | https://github.com/affaan-m/ECC | Kodlama ajanına planla, test et, uygula, incele, doğrula, hatırla döngüsünü kazandıran büyük bir sistem ve araç seti. Sadece resmi kanallardan kur (GitHub, `ecc-universal` npm paketi). Büyük bir paket (~5.000 dosya), kurmadan önce ne kuracağını incele. |
| gstack | https://github.com/garrytan/gstack | Claude Code'u sanal bir mühendislik ekibine çevirir: ürün, mimari, tasarım, kod inceleme, QA, güvenlik rolleri. Yazarı Garry Tan (projenin kendi tanıtımına göre). |
| Karpathy'den esinlenen yönergeler | https://github.com/multica-ai/andrej-karpathy-skills | Tek bir `CLAUDE.md` dosyası. Andrej Karpathy'nin LLM ile kodlamadaki sık hatalara dair gözlemlerinden türetilmiş: varsayımla ilerleme, gereksiz karmaşıklık gibi sorunlara karşı. Küçük (9 dosya), okuması kolay. |

## Tasarım ve arayüz skill'leri

Kodlama ajanına daha iyi arayüz yaptıran skill ve tasarım dosyaları. Hepsi aynı derde cevap veriyor: ajanın "yapay zekâ işi, sıradan" görünen sayfalar üretmesini azaltmak.

| Proje | Bağlantı | Ne işe yarar |
|---|---|---|
| Impeccable | https://github.com/pbakaus/impeccable | Ajana tasarım sözlüğü verir: `polish`, `bolder`, `critique`, `audit` gibi komutlar. Kurulum: `npx impeccable install`, sonra `/impeccable init`. Claude Code, Cursor, Codex ve birçok araçla çalışır. |
| Taste Skill | https://github.com/Leonxlnx/taste-skill | Ajanın sıradan bir açılış sayfası yerine profesyonel şirket siteleri yapmasını hedefler. Kurulum: `npx skills add https://github.com/Leonxlnx/taste-skill --skill "design-taste-frontend"` |
| Awesome DESIGN.md | https://github.com/VoltAgent/awesome-design-md | Gerçek sitelerden çıkarılmış hazır `DESIGN.md` tasarım sistemi dosyaları. Projene kopyalayıp ajana "bu görünüme sahip bir sayfa yap" dersin. |
| UI UX Pro Max | https://github.com/nextlevelbuilder/ui-ux-pro-max-skill | Birçok platform ve çerçeve için arayüz/UX tasarım zekâsı. Projeye göre komple bir tasarım sistemi üreten bir motor içerir. |
| frontend-design (Anthropic) | https://github.com/anthropics/skills/tree/main/skills/frontend-design | Anthropic'in kendi skill'i: yeni arayüz yaparken özgün estetik yön, tipografi ve sıradan şablon seçimlerinden kaçınma rehberi. Zaten Claude'da hazır, ayrıca kurmaya gerek yok. Komut: `npx skills add https://github.com/anthropics/skills --skill frontend-design` |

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
