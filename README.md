# ZarXY – web sayfaları

GitHub Pages ile yayınlanır (herkese açık `zarxy-site` deposu):
- https://farukyalciinn.github.io/zarxy-site/ — tanıtım
- https://farukyalciinn.github.io/zarxy-site/gizlilik.html — gizlilik politikası (App Store *Privacy Policy URL*, Google Play)
- https://farukyalciinn.github.io/zarxy-site/kosullar.html — kullanım koşulları (EULA)
- https://farukyalciinn.github.io/zarxy-site/hesap-silme.html — hesap silme (Google Play *Delete account URL*)
- https://farukyalciinn.github.io/zarxy-site/destek.html — destek (App Store *Support URL*)

Sayfalar Türkçe ve İngilizcedir; tarayıcının diline göre açılır, sağ üstten değiştirilebilir (`?lang=en` ile de).

## Güncelleme
Kaynak, uygulama deposundaki (`zarxy`) `site/` klasörüdür. Hukuki metin uygulamadaki *Koşullar* ekranıyla aynı dosyadan gelir:
`app/src/lib/legal.json` (destek adresi ve güncelleme tarihi de orada).

```bash
node site/build.mjs          # site/*.html dosyalarını yeniden üretir
```
Sonra `site/` klasörünün içeriğini `zarxy-site` deposuna kopyalayıp gönderin.
