# Türkçe akademik site

Adres: https://yusuferdemtunc.github.io (depo adı: `yusuferdemtunc.github.io`)
İngilizce karşılığı: https://yusuferdemtunc.github.io/en (depo adı: `en`)

## Yapı

1. `data/site.yaml`: kişi bilgileri ve site dili (`dil: tr`).
2. `data/publications.yaml`: tüm yayınlar. İngilizce depodaki dosyayla birebir aynıdır.
3. `content/ozetler/<slug>.md`: her yayının Türkçe genişletilmiş özeti. `durum: yayinda` yapılınca görünür.
4. `build.py`: siteyi üretir. İngilizce depodaki dosyayla birebir aynıdır.

## Kurulum (bir kez)

1. GitHub'da `yusuferdemtunc.github.io` adlı herkese açık depo açılır ve bu klasörün içeriği yüklenir.
2. Settings > Pages > Source: "GitHub Actions" seçilir.
3. Google Search Console'a site eklenir, `sitemap.xml` gönderilir.

Yerel önizleme: `pip install pyyaml markdown && python build.py --taslak`
