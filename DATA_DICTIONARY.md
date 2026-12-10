# Veri sözlüğü

## teknoloji.csv
`gosterge`: ölçümün adı; `yil`: referans yılı; `yuzde`: yayımlanmış veya açıkça türetilmiş oran; `payda`: ölçüm evreni/açık kalan tanım; `donem`: referans dönemi; `kaynak_url`: bülten; `durum`: doğrudan veya türetilmiş; `not`: hesaplama, çoklu yanıt veya tutarsızlık. Eksik not boş bırakılır.

## kanitlar.csv
`kayit_id`: kanıt birincil anahtarı; `kurum_id`: kurum kodu; `kurum`: adı; `tur`: devlet/vakıf; `alan`: hizmetin bilgi alanı; `kanit_ozeti`: olgusal araştırmacı özeti; `kaynak_url`: kurumsal kanıt sayfası; `kontrol_tarihi`: kaynak kontrol günü; `edinim`: edinim biçimi.

## gorevler.csv
`gorev_id`: görev anahtarı; `kurum_id`: hedef kurum(lar), değerlendirme metadatası; `sorgu`: araştırmacı yazımı soru; `beklenen_kayit`: beklenen kanıt kimlikleri; `tip`: tek/iki kaynak. Beklenen kimlikler sıralama girdisi değildir. Gerçek kullanıcı sorgusu iddiası yoktur.

## deney_sonuclari.csv
`gorev_id`, `tip`: görev tablosuyla ilişki; `sistem`: A_genel veya B_yonlendirmeli; `bulunan`: döndürülen kanıtlar; `beklenen`: referans kanıtlar; `recall_at_k`: doğru bulunan benzersiz kanıtların beklenen kanıtlara oranı; `tam_basari`: bulunan ve beklenen kümeler eşitse 1; `arac_izi`: kural tabanlı yönlendirmenin iz kaydı (A koşulunda boş). Hiçbiri LLM ajan çıktısı değildir.

## Özet dosyalar
`deney_ozet.csv`: görev tipi ve sistem bazında görev sayısı, başarı sayısı, oran ve ortalama recall. `degisim.csv`: seri, ilk/son yıl, ilk/son değer ve yüzde puan farkı. `literatur_haritasi.csv`: yazar, yıl, tema, yöntem, DOI/URL, katkı ve inceleme düzeyi.
