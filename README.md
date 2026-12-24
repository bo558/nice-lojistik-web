# Nice Lojistik – Web Sitesi Prototipleri

İki bağımsız, statik prototip (derleme gerektirmez):

- `corporate/` – Kurumsal web sitesi (TR/EN, 6 sektör sayfası, 8 hizmet, desi ve metreküp hesaplama).
  Gizli landing rotası: `corporate/index.html#landing` (menüde yok, noindex).
- `landing/` – Google/Meta reklamları için teklif landing page'i (3 adımlı form).

Yerelde önizleme: `node serve.js corporate 5176` veya `node serve.js landing 5174`.

Notlar
- Formlar prototiptir, hiçbir veri göndermez.
- İçerik ve görseller nicelojistik.com'dan alınmıştır; yayın öncesi müşteri onayı gerekir.
- Sektör atamaları referans firmaların faaliyet alanına göre yapılmıştır.
