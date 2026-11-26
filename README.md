# Proje Notları

İncelediğimiz açık kaynak projelerin bağlantıları ve kısa özetleri. Kaynak kodlar zaten GitHub'da kalıcı; burada kopyalanmadı, istendiğinde `git clone` ile indirilebilir.

## 1. OmniRoute

- **Bağlantı:** https://github.com/cheaper-inference/OmniRoute
- **Ne işe yarar:** AI araçlarını (Claude Code, Cursor, Cline, Copilot vb.) tek bir uç noktaya bağlayan ve isteği arkada birçok farklı sağlayıcıya yönlendiren bir AI ağ geçidi (gateway/proxy).
- **Öne çıkanlar:** Otomatik fallback (bir sağlayıcı hata verirse başkasına geçer), ücretsiz kotaları birleştirme, token sıkıştırma, çoklu yönlendirme stratejileri, web paneli, MCP ve A2A sunucusu.
- **Kurulum:** npm, Docker veya masaüstü uygulaması (Electron). Next.js + TypeScript, varsayılan port 20128, lisans MIT.
- **Not:** README'deki sayılar (sağlayıcı sayısı, ücretsiz token miktarı, tasarruf oranı) projenin kendi iddiaları, doğrulanmadı. Ücretsiz kotalar her sağlayıcının kendi şartlarına bağlı.

## 2. Node.js

- **Bağlantı:** https://github.com/nodejs/node
- **Ne işe yarar:** JavaScript çalışma ortamının resmi kaynak kodu.
- **Not:** Çok büyük bir depo (son sürüm yaklaşık 1 GB, ~57.500 dosya). Kaynak kodunu okumak ya da derlemek istemiyorsan kurmak için nodejs.org'daki hazır kurulumu kullanmak yeterli.

## 3. OpenJarvis (Stanford)

- **Site:** https://openjarvis.stanford.edu/
- **Bağlantı:** https://github.com/open-jarvis/OpenJarvis
- **Dokümantasyon:** https://open-jarvis.github.io/OpenJarvis/
- **Ne işe yarar:** Kendi donanımında çalışan kişisel yapay zekâ. Ollama, vLLM ve llama.cpp gibi yerel motorları destekler, bulut API'leri isteğe bağlı. Lisans Apache-2.0.
- **Kurulum (ileride yapılacak):** Sitenin verdiği adımlar:
  1. Kurulum: `curl -fsSL open-jarvis.github.io/OpenJarvis/install.sh | bash`
  2. İlk ayar ve yerel model: `jarvis init`
  3. Soru sorma: `jarvis ask "bugün takvimimde ne var?"`
  4. İsteğe bağlı OpenAI uyumlu API: `jarvis serve` (http://localhost:8000)
- **Not:** Kurulum betiğini çalıştırmadan önce içeriğine bakmak iyi bir alışkanlık.

## Yapılacaklar

- [ ] OpenJarvis'i kendi bilgisayarına kur ve dene.
- [ ] OmniRoute'u kurup kurmayacağına karar ver.
- [ ] Bu projelerle ne yapmak istediğini bu dosyaya yaz.
