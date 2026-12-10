# Aramadan Ajanlara

**Değişen Teknoloji Kullanım Alışkanlıkları Bağlamında Kütüphanelerin Dijital Hizmetlerinin Yeniden Tasarlanması**  
Ayhan Bozkurt — keşfedici araştırma, v3.0 (10 Aralık 2026)

Bu depo paketi, yayımlanmış araştırma sonucu değil, güncel keşfedici makaleyi destekleyen yeniden üretilebilir çalışma materyalleridir. GitHub üzerinde henüz yayımlanmamıştır.

- [Güncel makale (Google Docs)](https://docs.google.com/document/d/1ZoutcRIC32r7HGl6gnn1N4mvcO8S4D8us-BpMexZ01s/edit)
- [Çalıştırılmış Colab defteri](https://colab.research.google.com/drive/1AMNrKmoAfYwy2yYPiZS59Rnes7s6sqV0)
- [Araştırma arşivi (Drive)](https://drive.google.com/file/d/1LFWQwQqqdg8mdKGMqoBsDSIhNLnUa2CZ/view)

## Kapsam ve kanıt türleri

| Dosya | Nitelik |
|---|---|
| `archive/teknoloji.csv` | 19 toplulaştırılmış istatistik; 18 doğrudan bülten değeri, 1 aritmetik türetim (2023 çevrimiçi öğrenme) |
| `archive/kanitlar.csv` | 10 kurumdan 20 kamuya açık hizmet olgusunun araştırmacı özeti; URL ve kontrol tarihi |
| `archive/gorevler.csv` | 25 araştırmacı yapımı test sorgusu; gerçek kullanıcı davranışı veya anket yanıtı değildir |
| `archive/deney_sonuclari.csv` | 50 yürütülmüş deterministik bilgi getirme ölçümü |
| `archive/deney_ozet.csv` | Görev türüne göre başarı ve recall |
| `archive/degisim.csv` | Her serinin ilk ve son gözlemi arasındaki yüzde puan farkı |
| `archive/literatur_haritasi.csv` | 12 seçili doğrudan ilgili yayın; sistematik tam metin derlemesi değildir |
| `archive/*.png` | Orijinal 7 grafik |
| `archive/manifest.json` | Orijinal dosya hash'leri ve bazı yazılım sürümleri |
| `notebooks/Aramadan_Ajanlara_v3.ipynb` | Girdileri gömülü, çalıştırılmış defter |
| `scripts/verify.py` | Arşiv bütünlüğü, görev ve metrik tutarlılığı için bağımsız kontrol |

## Yeniden üretim

Python 3 ve notebook çalıştırma ortamı gerekir. Colab'da notebook'u açıp tüm hücreleri çalıştırın. Notebook mevcut sabit girdileri kullanır; canlı web taraması yapmaz. Yerelde:

```bash
python scripts/verify.py
python -m pip install -r requirements.txt
jupyter nbconvert --to notebook --execute notebooks/Aramadan_Ajanlara_v3.ipynb --output Aramadan_Ajanlara_yeniden.ipynb
```

Notebook'un ürettiği CSV ve grafikler çalışma dizinine bağlı `aramadan_ajanlara_v3_ciktilar/` klasöründedir. Arşivlenmiş dosyalar değiştirilmemelidir. Farklı yazılım, font ve grafik sürümleri PNG hash'lerini değiştirebilir; sayısal çıktılar karşılaştırılmalıdır. `verify.py` kaynak sayfalarındaki iddiaların doğruluğunu değil, dosya ve ölçüm tutarlılığını sınar.

## Bulgular ve sınırlar

- Genel TF-IDF: 19/25 tam başarı (%76); kurum yönlendirmeli TF-IDF: 22/25 (%88). İki kaynaklı görevler tek kaynaklı görevlerden türetildiğinden bağımsız değildir. Kurum filtresi ve alt sorgu ayrıştırması aynı koşulda değişir. Üretken ajan, RAG, MCP veya kullanıcı deneyimi testi yapılmamıştır.
- TÜİK üretken yapay zekâ göstergesi 2025–2026 arasında %19,2 → %37,6 olarak yayımlanmıştır. Çevrimiçi öğrenme farkı notebook'taki tam seri (2023–2026) için +4,1 puan, makaledeki doğrudan bildirilen dönem (2024–2026) için +9,0 puandır. Farklı başlangıç yılları bilinçli olarak ayrıştırılmıştır; 2023 değeri türetilmiştir. Kesin tablo paydaları ve yuvarlama notları `teknoloji.csv` dosyasındadır.
- Kurumsal kanıtlar özgün HTML anlık görüntüleri değil, kaynak URL'leriyle kayıtlı olgusal özetlerdir. Tam web envanteri, temsili örneklem ve bağımsız kodlama yoktur.
- Kaynakça DOI ve yayıncı kayıtlarıyla bağlantılıdır. Tam metin sistematik taraması, tüm ham raporların indirilmesi ve üretken ajan karşılaştırması tamamlanmamıştır. Geniş ölçekli ampirik makale olarak yayın başvurusuna hazır olduğu iddia edilmez.

## Açık bilim ve yeniden kullanım

Kişisel veri veya gerçek kullanıcı kullanım kaydı paylaşılmamıştır. Kurumsal sayfalar ve TÜİK bültenleri üçüncü taraf kaynaklardır; paket bunların tam metinlerini içermez. Açık erişim, otomatik olarak yeniden dağıtım lisansı anlamına gelmez. Yazar kod ve kendi oluşturduğu veri tablolarına ilişkin lisans kararını, üçüncü taraf kaynak koşullarını ve hedef derginin anonim değerlendirme politikasını kontrol etmeden herkese açık yayımlama yapılmamalıdır. Bu nedenle lisans dosyası atanmamıştır. Etik kurul muafiyeti alınmış değildir.
