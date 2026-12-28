# Halkala soruları

Oyunda elle yazılan sorular `sorular.txt` dosyasından okunur. Bu depo herkese
açıktır, içine şifre ya da özel bilgi yazma.

## Soru eklemek

1. `sorular.txt` dosyasını aç, kalem simgesine bas.
2. Dosyadaki kalıbı kopyala, `#` işaretlerini sil, doldur.
3. **Commit changes** düğmesine bas. Soru, günü geldiyse 1-2 dakikada çıkar.

| Satır | Ne yazılır |
|---|---|
| Gün | Sorunun çıkacağı gün, örnek `04.01.2027` |
| Yer | `En üstte` (Günün Sorusu, günde en çok 2) ya da `Kategoride` (normal soru). Yazmazsan kategoride çıkar. |
| Soru | En çok 110 harf |
| Açıklama | Bir cümle, yazmasan da olur |
| Kategori | Gündem, Ekonomi, Kültür, Trendler, Kapışma, Oyun ve Teknoloji, Uzay |
| Evet ihtimali | 15 ile 85 arası bir sayı. Çarpan bundan hesaplanır. |
| Son cevap | Gün ve saat, örnek `04.01.2027 20.00` |
| Sonuç zamanı | Sonucun belli olacağı gün ve saat |
| Kaynak | Sonuca nereden bakılacağı |
| Bağlantı | `https://` ile başlar, yazmasan da olur |
| Sonuç | Önce boş bırak |

Günde en çok 8 soru yazılır. Uzay gibi kilitli bir kategoriye `Kategoride` yazılan
soruyu yalnızca o kategoriyi açanlar görür.

## Fotoğraf ve rozet

İstersen iki satır ekle: `Görsel: televizyon` ve `Rozet: yükseliş`. Yazmazsan ya da
adı yanlış yazarsan soru yine yayınlanır, oyun uygun olanı kendisi seçer.
Yayındaki soruda da değiştirebilirsin, soru iptal olmaz.

- **Görsel:** müzik, konser, televizyon, yemek, sinema, futbol, basketbol, voleybol,
  spor, benzin, metro, trafik, uçak, güneş, yağmur, kar, rüzgâr, alışveriş, dolar,
  euro, döviz, altın, bitcoin, telefon, oyun, video, sosyal medya, ödül,
  yılbaşı, şehir, okul, kitap, hayvan, uzay, internet
- **Rozet:** kupa, yükseliş, düşüş, ilk 10, takvim, saat, para, yıldız, top, kalp,
  oynat, ses çubukları, soru işareti

## Sonucu yazmak

Sonuç belli olunca `Sonuç:` satırına `Evet`, `Hayır` ya da `İptal` yaz ve kaydet.
Sonuç zamanından 3 gün sonra hâlâ boşsa soru iptal olur, puanlar geri döner.

Yayımlanmış bir sorunun yazısını değiştirme ve soruyu silme, iptal olur.

## Değişikliği haber veren görev

`.github/workflows/haber.yml`, `sorular.txt` değişince oyunun sunucusuna haber
verir. Haber gitmezse sunucu dosyaya 5 dakikada bir kendisi de bakar.

## Fırlatma listesi

`.github/workflows/firlatma.yml` 2 saatte bir herkese açık roket fırlatma listesini
(Launch Library 2) okur ve `firlatma` dalındaki `firlatma.json` dosyasına yazar.
`sorular.txt` dosyasına dokunmaz.
