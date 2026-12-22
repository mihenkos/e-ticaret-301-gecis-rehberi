# Mağaza taşırken 301 yönlendirme planı

Bir müşterinin kaydettiği eski ürün bağlantısı, yeni mağazada aynı ürünü açmalı. Bu depo, aynı alan adı altında değişen sayfa yolları için küçük bir kontrol aracı ve örnek eşleme dosyası içerir. [mihenkOS](https://mihenkos.com) ekibi tarafından hazırlanmıştır. Herhangi bir e-ticaret altyapısıyla kullanılabilir.

## Taşınacak sayfaları seçin

1. Mevcut site haritası, arama raporları, menüler ve reklam bağlantılarından eski adresleri çıkarın. Görsel ve belge adreslerini unutmayın.
2. Aynı adreste kalacak sayfaları eşleme dosyasına eklemeyin. Doğrudan açılmalarını sağlayın.
3. Yeri değişen her sayfayı en yakın eşdeğerine tek adımda eşleyin. Birbirinin yerini alan içerikler birleştiyse aynı hedefi paylaşabilir. Kaldırılmış ve karşılığı bulunmayan bir ürünü ana sayfaya göndermek yerine uygun bir 404 veya 410 yanıtı planlayın.
4. Her satırdaki hedefin beklenen ürün, kategori veya belgeyi sunduğunu gözle kontrol edin. Örnekteki yolları kendi kataloğunuza göre değiştirin. Mağazanızdan dışa aktardığınız dosyaları ve müşterilerinize ait verileri herkese açık depoya eklemeyin.

## Çevrimdışı kontrol

Python 3.9 veya üstü yeterlidir. Harici paket kurulmaz. Araç ağ isteği göndermez ve yönlendirme kurallarını sunucunuza yazmaz.

```sh
python3 kontrol.py yonlendirmeler.csv
python3 -m unittest -v
```

[Örnek dosya](yonlendirmeler.csv) UTF-8 kodlamalıdır. Başlık satırı tam olarak `eski,yeni` olmalıdır. Her eski yol yalnızca bir defa bulunmalıdır.

```csv
eski,yeni
/products/keten-gomlek,/gomlek/keten
/kategori/yazlik,/koleksiyon/yaz
/beden-tablosu.pdf,/kilavuz/bedenler.pdf
```

Yeni mağazanın son sayfa listesini biliyorsanız her satırında bir yol bulunan UTF-8 metin dosyasını da verebilirsiniz. Örneği boş bir çalışma klasöründe deneyin.

```sh
printf '%s\n' /gomlek/keten /koleksiyon/yaz /kilavuz/bedenler.pdf > hedefler.txt
python3 kontrol.py yonlendirmeler.csv --hedefler hedefler.txt
```

| Uyarı | Örnek | Düzeltme |
| --- | --- | --- |
| KOPYA | /a iki kez kullanılmış | Her kaynak için tek karar verin. |
| ZİNCİR | /a → /b → /c | /a ve /b doğrudan /c adresini hedeflesin. |
| DÖNGÜ | /a → /b → /a | Nihai sayfayı belirleyin ve dönüş kuralını kaldırın. |
| HEDEF | Boş hedef veya listede bulunmayan yol | Yeni mağazada yayımlanacak doğru yolu seçin. |

Kopya varsa grafik kontrolünde ilk kayıt esas alınır. Çakışmaları giderip kontrolü tekrarlayın. Çıkış kodu 0 başarılı dosya kontrolü, 1 eşleme sorunu, 2 okuma veya komut hatası anlamına gelir.

## Sınırlar

- Sade yollar kabul edilir. Her yol tek eğik çizgiyle başlar. Harfler, rakamlar ve `/-._~` karakterleri kullanılabilir. Çift eğik çizgi, tek başına nokta veya çift nokta içeren yol parçaları reddedilir.
- Tam adresler, sorgular, sayfa içi bağlantılar ve yüzde kodlaması bu örneğin kapsamı dışındadır. Bu tür kayıtları ayrıca değerlendirin. Büyük harf ve sondaki eğik çizgi korunur.
- Hedef envanteri verilmezse araç yalnızca biçim ve bağlantı ilişkilerini doğrular. Geçen bir dosya, hedefin yayında olduğunu veya doğru içeriği sunduğunu kanıtlamaz.

## Yayın kontrolü

Yönlendirmeleri önce test ortamınızda uygulayın. Eski adresin 301 döndürdüğünü, konum başlığının doğru hedefi gösterdiğini ve hedefin doğrudan 200 ile açıldığını doğrulayın. İç bağlantıları, sayfaların ana adreslerini ve site haritasını güncelleyin. Geçişten sonra kırık bağlantıları, arama tıklamalarını ve siparişleri birlikte izleyin. Google yönlendirmeleri genel olarak en az bir yıl korumayı önerir. Sıralamalarda geçici değişiklik olabilir.

- [Google Arama Merkezi · Adres değişikliği ile site taşıma](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes?hl=tr)
- [Google Arama Merkezi · Kalıcı yönlendirmeler](https://developers.google.com/search/docs/crawling-indexing/301-redirects?hl=tr)
- [mihenkOS · ikas, Ticimax, IdeaSoft ve Shopify için geçiş kontrol listesi](https://mihenkos.com/karsilastirma/ikas-ticimax-ideasoft-shopify-gecis)

## Örnek dosyalar

Kodu ve örnek tabloyu aşağıdaki bölümlerden kopyalayıp belirtilen adlarla aynı klasöre kaydedin.

<details>
<summary>yonlendirmeler.csv</summary>

```csv
eski,yeni
/products/keten-gomlek,/gomlek/keten
/kategori/yazlik,/koleksiyon/yaz
/beden-tablosu.pdf,/kilavuz/bedenler.pdf
```

</details>

<details>
<summary>kontrol.py</summary>

```python
"""Aynı alan adındaki basit 301 eşlemelerini çevrimdışı denetler."""
import argparse
import csv
import sys
from pathlib import Path


def yol_gecerli(yol):
    """Bu örnek biçim yalnızca sade ve kökten başlayan yolları kabul eder."""
    return (
        yol.startswith("/")
        and "//" not in yol
        and all(c.isalnum() or c in "/-._~" for c in yol)
        and not any(parca in {".", ".."} for parca in yol.split("/"))
    )


def grafik_hatalari(hedef, satir):
    # Her kaynağı en fazla bir kez izle. Uzun listelerde çağrı yığını büyümez.
    bitti = set()
    donguler = set()
    for bas in hedef:
        siralama = []
        indeks = {}
        yol = bas
        while yol in hedef and yol not in bitti:
            if yol in indeks:
                halka = siralama[indeks[yol]:]
                donguler.update(halka)
                yield f"Satır {satir[yol]} · DÖNGÜ · " + " → ".join(halka + [yol])
                break
            indeks[yol] = len(siralama)
            siralama.append(yol)
            yol = hedef[yol]
        bitti.update(siralama)
    for eski, yeni in hedef.items():
        if yeni in hedef and eski not in donguler:
            yield f"Satır {satir[eski]} · ZİNCİR · {eski} → {yeni} → {hedef[yeni]}"


def denetle(dosya, envanter=None):
    okur = csv.reader(dosya, strict=True)
    if next(okur, None) != ["eski", "yeni"]:
        return ["BAŞLIK · İlk satır eski,yeni olmalı."]
    hatalar = []
    hedef = {}
    satir = {}
    for alanlar in okur:
        sira = okur.line_num
        if not alanlar:
            continue
        if len(alanlar) != 2:
            hatalar.append(f"Satır {sira} · BİÇİM · İki sütun gerekli.")
            continue
        eski, yeni = alanlar
        if not yol_gecerli(eski):
            hatalar.append(f"Satır {sira} · KAYNAK · Geçersiz veya desteklenmeyen yol.")
            continue
        kopya = eski in satir
        if kopya:
            hatalar.append(f"Satır {sira} · KOPYA · {eski} ilk kez {satir[eski]}. satırda.")
        else:
            satir[eski] = sira
        if not yol_gecerli(yeni):
            hatalar.append(f"Satır {sira} · HEDEF · Geçersiz veya desteklenmeyen yol.")
            continue
        if envanter is not None and yeni not in envanter:
            hatalar.append(f"Satır {sira} · HEDEF · {yeni} envanterde yok.")
        if not kopya:
            hedef[eski] = yeni
    if not satir and not hatalar:
        hatalar.append("BOŞ · En az bir eşleme gerekli.")
    hatalar.extend(grafik_hatalari(hedef, satir))
    return hatalar


def main():
    komut = argparse.ArgumentParser(description=__doc__)
    komut.add_argument("csv", type=Path, help="UTF-8 eşleme dosyası")
    komut.add_argument("--hedefler", type=Path, help="Her satırda bir nihai yol")
    secim = komut.parse_args()
    try:
        envanter = None
        if secim.hedefler:
            envanter = set(secim.hedefler.read_text(encoding="utf-8-sig").splitlines()) - {""}
            if not envanter or not all(yol_gecerli(x) for x in envanter):
                raise ValueError("Hedef listesi boş veya desteklenmeyen yol içeriyor.")
        with secim.csv.open(newline="", encoding="utf-8-sig") as dosya:
            hatalar = denetle(dosya, envanter)
    except (OSError, ValueError, csv.Error) as hata:
        print(f"Okuma hatası · {hata}", file=sys.stderr)
        return 2
    if hatalar:
        print(*hatalar, sep="\n", file=sys.stderr)
        return 1
    print("Çevrimdışı eşleme kontrolü geçti. HTTP yanıtları ayrıca sınanmalı.")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

</details>

<details>
<summary>test_kontrol.py</summary>

```python
import io
import subprocess
import sys
import tempfile
import unittest
from pathlib import Path

from kontrol import denetle


def bak(satirlar, hedefler=None):
    return denetle(io.StringIO("eski,yeni\n" + satirlar), hedefler)


class KontrolTesti(unittest.TestCase):
    def test_coktan_bire_ve_turkce(self):
        self.assertEqual(bak("/a,/çanta\n/b,/çanta"), [])

    def test_bos_ve_baslik(self):
        self.assertIn("BOŞ", bak("")[0])
        self.assertIn("BAŞLIK", denetle(io.StringIO("a,b\n"))[0])

    def test_yanlis_sutun(self):
        self.assertIn("BİÇİM", bak("/a,/b,/c")[0])

    def test_uygunsuz_kaynak(self):
        self.assertIn("KAYNAK", bak("sayfa,/b")[0])

    def test_uygunsuz_hedef(self):
        for yol in ["", "//ornek", "https://example.org", "/../a", "/a//b",
                    "/b?x=1", "/a#b", "/%2e", "/a b", "/a\\b", " /b"]:
            with self.subTest(yol=yol):
                self.assertIn("HEDEF", bak("/ilk," + yol)[0])

    def test_eksik_hedef(self):
        self.assertIn("envanterde yok", bak("/a,/b", {"/c"})[0])
        self.assertEqual(bak("/a,/b", {"/b"}), [])

    def test_kopya(self):
        for son in ["/b", "/c"]:
            self.assertIn("KOPYA", bak("/a,/b\n/a," + son)[0])

    def test_zincir(self):
        self.assertIn("ZİNCİR", bak("/b,/c\n/a,/b")[0])

    def test_dongu(self):
        for deger in ["/a,/a", "/a,/b\n/b,/c\n/c,/a"]:
            sonuc = bak(deger)
            self.assertEqual(len(sonuc), 1)
            self.assertIn("DÖNGÜ", sonuc[0])

    def test_donguye_giris(self):
        sonuc = bak("/ust,/a\n/a,/b\n/b,/a")
        self.assertEqual(len(sonuc), 2)
        self.assertIn("DÖNGÜ", sonuc[0])
        self.assertIn("ZİNCİR", sonuc[1])

    def test_uzun_zincir(self):
        self.assertEqual(len(bak("\n".join(f"/{i},/{i+1}" for i in range(1500)))), 1499)

    def test_komut_satiri(self):
        with tempfile.TemporaryDirectory() as dizin:
            dosya = Path(dizin) / "ornek.csv"
            hedef = Path(dizin) / "yollar.txt"
            hedef.write_text("/yeni\n", encoding="utf-8")
            komut = [sys.executable, str(Path(__file__).with_name("kontrol.py")),
                     str(dosya), "--hedefler", str(hedef)]
            for deger, kod in [("/yeni", 0), ("/farkli", 1), ('"eksik', 2)]:
                dosya.write_text("eski,yeni\n/ilk," + deger, encoding="utf-8-sig")
                self.assertEqual(subprocess.run(komut, capture_output=True).returncode, kod)


if __name__ == "__main__":
    unittest.main()
```

</details>
