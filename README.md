# 🐍 Yılan Oyunu

Klasik yılan oyununun, tek dosyalık, bağımlılıksız bir tarayıcı
versiyonu. Canvas tabanlı, mobil dokunmatik kontrol desteğiyle.

## Özellikler

- 🕹️ Ok tuşları veya WASD ile kontrol
- ⏸️ Boşluk tuşu ile duraklat/devam et
- 📈 Her 50 puanda otomatik hız artışı
- 🏆 En iyi skor kaydı (tarayıcı `localStorage`'ında kalıcı)
- 📱 Dokunmatik ekranlarda otomatik görünen yön butonları
- 🛡️ Anlık ters dönüş koruması (yanlışlıkla kendine çarpmayı önler)
- 🎨 Yuvarlatılmış köşeli, modern görsel tasarım

## Kullanım

Kurulum gerekmez:

```bash
open index.html        # macOS
xdg-open index.html     # Linux
```

Bir ok tuşuna basarak başlayın. Kırmızı yemleri yiyerek büyüyün ve
puan kazanın. Duvara veya kendinize çarparsanız oyun biter.

| Tuş | Eylem |
|---|---|
| `↑` `↓` `←` `→` veya `W` `A` `S` `D` | Yön değiştir |
| `Boşluk` | Duraklat / Devam et |

## Skor sistemi

- Her yem: **+10 puan**
- Her 50 puanda (5 yem) hız bir kademe artar
- En iyi skorunuz tarayıcınızda saklanır, sayfayı yenilediğinizde kaybolmaz

## Lisans

MIT


---

> Made in [discord.gg/codeshare](https://discord.gg/codeshare) · [astra-dev.com.tr](https://astra-dev.com.tr)
