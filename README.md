# Tarif

Kısa yazdığın bir isteği, işi yapacak yapay zekâya verilecek anlaşılır bir tarife çevirir. Tarifi önce sana gösterir; sen "başla" demeden işi yapmaz.

## Öncesi ve sonrası

Soldaki görüntü kısa istekle, sağdaki tarifle yapıldı.

![Deniz denemesi: solda kısa istek, sağda tarif](ornekler/deniz.jpg)

![Kapadokya denemesi: solda kısa istek, sağda tarif](ornekler/kapadokya.jpg)

Her çiftte süre eşitti (denizde 15'er, Kapadokya'da 25'er dakika) ve iki istekte de gerçekçilik istenmişti. Görüntülerde kamera yok; hepsi yapay zekânın yazdığı kodla çizildi.

Instagram'daki videoda "kısa istek" olarak görünen Kapadokya bu değil, ilk denemedeki: 18 dakika sürdü, gerçekçilik istenmemişti. Bütün denemeler aşağıdaki tabloda.

## Nasıl kurulur

Üç yol var, birini seçmen yeter. Telefondaysan birincisi en kolayı.

### 1. Kurulum yapmadan (telefonda da olur)

Aşağıdaki metni kopyala, yapay zekâ sohbetine yapıştır, en alta isteğini yaz.

```text
En alta yazdığım kısa isteği, işi yapacak yapay zekâya verilecek bir tarife çevir. Tarifi benim ağzımdan, sade ve düz cümlelerle yaz.

1. Sahneyi anlat. Ne göreceğiz, hangi sırayla, nerede bitecek? Söylediğim her şey içinde olsun.
2. Hissi yaz. Bakan ne sansın, ne hissetsin? Gerçekçilik istiyorsam açıkça yaz: "gerçek kamerayla çekilmiş sanılsın, çizgi film ya da oyun gibi durmasın."
3. En önemli iki üç şeyi söyle. "Sade kalabilir" sözünü yalnız gerçekten gözden çıkarılan yer için yaz; orası sade çıkar.
4. Bitişi yaz. Evet ya da hayır denebilecek birkaç şart koy; "kalan kusurları bana yaz" de.
5. Yöntem yazma. "Yolu sen seç" de.

Eksik bir şey işi baştan yaptıracaksa bana tek soru sor. Kolay düzelecekse varsay ve varsaydığını tarifin altında tek satırla söyle.

Tarifi bana göster ve dur; ben "başla" demeden işi yapma. İşim küçükse tarife gerek olmadığını söyle.

İsteğim: 
```

Herhangi bir yapay zekâ sohbetine yapıştırılabilir, ama denemelerimiz yalnız Claude ile yapıldı.

### 2. claude.ai'ye eklemek (bilgisayarda; ücretsiz hesap da olur)

1. [tarif.zip](tarif.zip) dosyasını indir: bağlantıya tıkla, açılan sayfada indirme düğmesine (aşağı ok) bas. Dosyayı açma, ZIP olarak kalsın.
2. claude.ai'de **Settings > Capabilities** bölümünde **Code execution and file creation** açık olsun.
3. Kenar çubuğunda **Plugins** bölümüne gir (ya da claude.ai/plugins). **Add**, sonra **Upload plugin** de ve ZIP'i seç.

Kenar çubuğunda **Plugins** yerine **Customize** yazıyorsa: **Customize > Skills**, artı düğmesi, **Create skill**, **Upload a skill**.

Resmî anlatım: [support.claude.com, beceri kullanma](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

### 3. Claude Code

Bu sayfadan dosyaları indir (yeşil **Code** düğmesi, sonra **Download ZIP**) ve sıkıştırılmış dosyayı aç. İçinde `skills` klasörünü gördüğün yerde bir komut penceresi aç.

Windows (PowerShell):

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\skills"
Copy-Item -Recurse -Force "skills\tarif" "$HOME\.claude\skills\"
```

Mac (Terminal):

```bash
mkdir -p ~/.claude/skills
cp -R skills/tarif ~/.claude/skills/
```

Claude Code açıksa kapatıp yeniden aç. Resmî anlatım: [code.claude.com/docs/en/skills](https://code.claude.com/docs/en/skills)

## Nasıl kullanılır

Kurduysan, claude.ai'de:

```
tarif becerisini kullan: Kafem için bir menü tasarla, şık olsun
```

Claude Code'da (videodaki yazım bu):

```
/tarif Kafem için bir menü tasarla, şık olsun
```

Tarif ekrana gelir. Oku, istemediğin yeri söyle; uygunsa "başla" yaz. Küçük işlerde tarife gerek yoktur.

## Beş adımda tarif

1. **Sahneyi anlat.** Ne göreceğiz, hangi sırayla, nerede bitecek? Söylediğin her şey içinde olsun.
2. **Hissi yaz.** Bakan ne sansın, ne hissetsin? Gerçekçilik isteniyorsa açıkça yaz: "gerçek kamerayla çekilmiş sanılsın, çizgi film ya da oyun gibi durmasın."
3. **En önemli iki üç şeyi söyle.** "Sade kalabilir" sözünü yalnız gerçekten gözden çıkarılan yer için yaz; orası sade çıkar.
4. **Bitişi yaz.** Evet ya da hayır denebilecek birkaç şart koy; "kalan kusurları bana yaz" de.
5. **Yöntem yazma.** "Yolu sen seç" de.

Eksik bir şey işi baştan yaptıracaksa beceri tek soru sorar. Kolay düzelecekse varsayar ve varsaydığını söyler.

## Denemelerimiz ve sonuçları

Aynı iş iki farklı istekle, aynı yapay zekâya (Claude Opus 5.6, orta düşünme düzeyi) yaptırıldı. Videolar kodla (Three.js) çizildi. Seçimi, videoları karışık adlarla gören Yapay Derviş'in sahibi yaptı.

| Video | Konu | İstek | Süre | Sonuç |
|---|---|---|---|---|
| B | Deniz | kısa | 15 dk | "çok kötü" |
| A | Deniz | tarif | 15 dk | seçildi: "kesinlikle" |
| E | Kapadokya, ilk tur | kısa | 18 dk | **tutmadı**: canlandırma gibi |
| F | Kapadokya, ilk tur | tarif | 18 dk | **tutmadı**: canlandırma gibi |
| G | Kapadokya, ikinci tur | kısa | 25 dk | "iyi" |
| H | Kapadokya, ikinci tur | tarif | 25 dk | seçildi: "kesinlikle" |

İlk Kapadokya turunda tarif de işe yaramadı. İki istekte de "gerçek kamerayla çekilmiş sanılsın" demiyorduk. İkinci turda bu cümleyi ekledik ve süreyi uzattık; sonuçlar belirgin biçimde gerçekçileşti. Bunda cümlenin mi sürenin mi payı büyük, ayırmadık. Instagram'daki videoda "kısa istek" olarak görünen Kapadokya, ilk turdaki E videosudur.

İsteklerin tam metni: [ornekler/istekler.md](ornekler/istekler.md)

## Dürüst sınırlar

- Her biri tek deneme; şans payı var.
- Yalnız görsel işlerde (video) denendi. Yazı, hesap ya da program işlerinde denenmedi.
- Claude Opus 5.6 ile denendi. Başka modellerde sonuç farklı olabilir.
- Seçen tek kişi. İstekleri önceden görmüştü, yani seçim tam kör sayılmaz.
- Tarifin hangi cümlesinin asıl işi yaptığını bilmiyoruz.
- Beceri, denemelerde öğrendiklerimizden sonra yazıldı. Tablodaki tarifler becerinin kendi çıktısı değil.

## Lisans

[MIT](LICENSE). İstediğin gibi kullanabilir, değiştirebilir ve paylaşabilirsin; lisans metnini koruman yeterli.

Yapay Derviş, Instagram: [@yapaydervis.ai](https://www.instagram.com/yapaydervis.ai/)
