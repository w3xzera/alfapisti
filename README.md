# 🃏 AlfaPişti

Klasik Türk kağıt oyunu **Pişti**. Kurulum gerektirmez — saf HTML/CSS/JS, tek dosya.
GitHub Pages'te yayınlanır, iPhone'da Safari'den **Ana Ekrana Ekle** ile uygulama gibi
tam ekran çalışır. İnternet bağlantısı olmadan da oynanır.

Kardeş uygulamalar: **AlfaStock** (stok takip), **AlfaPet** (kedi eşleştirme).

---

## Oynanış

- Ortaya 4 kart açılır, iki tarafa 4'er kart dağıtılır.
- Attığın kart yerdeki **en üstteki kartla aynı sayıda** ise yerdeki tüm kartlar senin olur.
- **Vale (J)** her zaman yerdekilerin hepsini alır.
- Eller bitince desteden yeniden 4'er kart dağıtılır.
  Deste bitince yerde kalan kartlar son alan oyuncunun olur.

### Pişti

- Yerde **tek kart** varken aynı sayıda kart atarsan **pişti**: 10 puan.
- Tek valenin üzerine vale atarsan **çift pişti**: 20 puan.
- Vale ile tek bir kartı almak pişti sayılmaz.

### Puanlar

| | Puan |
|---|---|
| Her Vale (J) | 1 |
| Her As (A) | 1 |
| 2 ♣ | 2 |
| 10 ♦ | 3 |
| En çok kart toplayan | 3 |
| Pişti / Çift pişti | 10 / 20 |

**151** puana ilk ulaşan maçı kazanır.

---

## Özellikler

- **Kart sayan bot** — değerli kartları (J, A, 2♣, 10♦) elinde tutar, rakibin elinde
  olma ihtimali düşük kartı atar, valeyi büyük yığın için saklar.
  Hile yapmaz: senin elini görmez, yalnızca açık bilgiyle oynar.
- **İpucu** — oynadığında yerdekileri alacak kartlar altın parıltıyla belirir.
  Menüden kapatılabilir.
- 3D dönen kartlar, akıcı dağıtma ve toplama animasyonları, pişti parlaması.
- WebAudio ile üretilen sesler — ses dosyası indirilmez, menüden kapatılabilir.
- El sonunda ayrıntılı puan tablosu; maç skoru telefonda saklanır, uygulamayı
  kapatıp açınca kaldığın yerden devam eder.
- Çevrimdışı çalışır (service worker), her ekran boyutuna ve çentiğe uyum sağlar.

---

## Dosyalar

| Dosya | Görevi |
|---|---|
| `index.html` | Oyunun tamamı — CSS ve JS gömülü |
| `manifest.webmanifest` | Ana ekran adı, ikonu, tam ekran modu |
| `sw.js` | Çevrimdışı önbellek |
| `apple-touch-icon.png`, `icon-*.png` | Uygulama simgeleri |

---

## Yayınlama (GitHub Pages)

1. GitHub'da yeni bir depo aç: `alfapisti`.
2. Bu klasörü depoya yükle:

   ```bash
   git remote add origin https://github.com/KULLANICI_ADIN/alfapisti.git
   git branch -M master
   git push -u origin master
   ```

3. Depoda **Settings → Pages** → *Source*: `Deploy from a branch`,
   *Branch*: `master` / `/ (root)` → **Save**.
4. Bir dakika sonra adres hazır: `https://KULLANICI_ADIN.github.io/alfapisti/`

## Telefona kurma

Safari'de adresi aç → **Paylaş** → **Ana Ekrana Ekle**.
Uygulama kendi simgesiyle, adres çubuğu olmadan tam ekran açılır.

## Yerelde denemek

```bash
python -m http.server 8000
```

Sonra `http://localhost:8000` adresini aç. Aynı Wi-Fi'deki telefondan denemek için
bilgisayarın yerel IP'sini kullan: `http://192.168.x.x:8000`
