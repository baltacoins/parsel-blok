# parselblok.com

Parsel Blok oyununun tanıtım sitesi. Saf statik HTML/CSS; tek derleme adımı oyunu kopyalamak.

- `index.html` — ana sayfa
- `/oyna/` — tarayıcıda oyun (derlemede `www/`den kopyalanır)
- `gizlilik/` — gizlilik politikası (Play Console'da kullanılabilir: https://parselblok.com/gizlilik/)
- `_headers`, `_redirects` — Cloudflare Pages ayarları

`/oyna/` oyunun web sürümüdür: Cloudflare derleme komutu `mkdir -p oyna && cp -r ../www/. oyna/` ile `www/` klasöründen kopyalanır (repoya commit edilmez).

Barındırma: Cloudflare Pages (bu repo bağlı; `main`'e push edince otomatik yayınlanır). Kök dizin `site`, derleme komutu yukarıdaki kopyalama, çıktı klasörü `/`.
