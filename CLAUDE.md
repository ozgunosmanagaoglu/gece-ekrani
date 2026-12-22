# Gece Ekranı: kod haritası

Eski bir iPhone'da yatay duran 7/24 başucu paneli. Tek dosya: `index.html` (CSS, HTML ve JS birlikte), derleme ve paket yok. Repo **herkese açık**.

## Dosyanın düzeni
1. **CSS**: katmanlar, gece, alarm, sabah, ayar paneli, uyku modu, gündüz modu, yatay ekran.
2. **HTML katmanları**: `#start` ilk kurulum, `#night` saat, `#wakeAsk` uyandın mı, `#ring` alarm, `#morning` sabah sayfaları, `#panel` ayarlar.
3. **JS**, tek bir kapalı işlev içinde.

`setMode()` ekranlar arasında geçirir (`start`, `night`, `ring`, `morning`). `tick()` saati günceller, alarmı ve gece/gündüzü denetler.

| Konu | İşlevler |
|---|---|
| Alarm | `nextAlarm`, `startRing`, `snooze`, `dismiss` |
| Ses (Web Audio, dosya yok) | `unlockAudio`, `startSound`, `playPhrase` |
| Uyku takibi | `markBed`, `recordWake`, `sleepComment`, `sleepChart`, `bedSuggestion` |
| Hareketle uyanma | `startCam`, `checkMotion` |
| Hava ve döviz | `fetchWeather` (Open-Meteo), `fetchFx` (Frankfurter, yedeği open.er-api.com) |
| Ayarlar | `renderPanel`, `renderList`, `openEdit` |

Veri yalnızca cihazda, `localStorage` içinde `gece-` ile başlayan anahtarlarda durur (`gece-cfg`, `gece-sleep`, `gece-fired`, `gece-bed`…).

## Kurallar
- **iOS 13.6 Safari sınırı.** JS'te ES5 kal: `let`, `const`, `=>`, şablon metin, `fetch`, `async` kullanma. CSS'te `inset`, `aspect-ratio` ve flex `gap` kullanma, `-webkit-` öneklerini koru.
- Ses ancak kullanıcı dokununca açılır (`unlockAudio`). Bu adımı kaldırırsan alarm çalmaz.
- Ad, şehir ve konum koda yazılmaz.
- `localStorage` anahtarını ya da biçimini değiştirirsen eski kaydı taşı, yoksa alarmlar silinir.
- Gece animasyon ve bulanıklık çalışmaz; cihaz sürekli açık olduğu için bunu koru.

## Deneme
`index.html` dosyasını tarayıcıda aç, yatay ve küçük ekranda bak. Otomatik test yok; alarmı bir dakika sonraya kurup dene. Son kontrol gerçek iPhone'da yapılır.

## Kararlar ve tuzaklar
- 2026-12-22: Alarm 30 dakika sonra kendiliğinden susar. Alarmsız sabahta gece ekranı "Uyandım" denene kadar, en geç 13:00'e kadar kalır.

## Bu dosya nasıl güncel kalır
- İşe başlarken önce bunu oku, sonra yalnızca haritanın gösterdiği dosyaları aç. Bütün kodu baştan okuma.
- Harita ile kod çelişirse kod doğrudur; haritayı aynı değişiklikte düzelt.
- Dosya eklenir, silinir, taşınır ya da akış, komut veya kural değişirse bu dosyayı aynı commit'te güncelle.
- Sonraki oturumun bilmesi gereken bir karar ya da tuzak çıkarsa "Kararlar ve tuzaklar"a tarihli tek satır ekle. Koddan görüneni, yapılan işin günlüğünü ve gizli bilgiyi yazma.
- 150 satırı geçirme; eskiyen satırı sil.
