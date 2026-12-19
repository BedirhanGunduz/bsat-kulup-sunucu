# Bilişim Kulübü Sunucusu

**Ad Soyad:** Bedirhan Gündüz
**Port:** 8016

Bu depo, BSAT dersi dönem ödevi kapsamında WSL 2 üzerindeki Ubuntu'da kurduğum Bilişim Kulübü duyuru sunucusunu ve her adımın kanıt dosyalarını içerir.

## Adım 0 – Depo
GitHub'da `bsat-kulup-sunucu` adlı herkese açık depoyu README olmadan oluşturdum. SSH anahtarı üretip GitHub hesabıma ekledim, depoyu `~/kulup-sunucu` klasörüne klonladım ve `kanitlar` klasörünü açtım.

## Adım 1 – Makineyi tanıma
`free`, `df`, `nproc` ve `ip` komutlarıyla belleği, kök dizinin diskini, çekirdek sayısını ve IP adreslerini öğrendim. Çıktıları `kanitlar/1-makine.txt` dosyasına kaydettim.

## Adım 2 – Kulüp klasörü
`kulup` grubunu oluşturup kullanıcımı ekledim. `/srv/kulup` klasörünü açıp sahibini `bedirhan`, grubunu `kulup` yaptım ve izinleri `775` (`drwxrwxr-x`) olarak ayarladım.

## Adım 3 – Nginx
Nginx'i kurdum. Ayar dosyasında yalnızca portu 8016 ve web kök dizinini `/srv/kulup` olacak şekilde değiştirdim. `nginx -t` ile ayarı test edip servisi yeniden başlattım ve açılışta otomatik başlayacak şekilde etkinleştirdim.

## Adım 4 – Duyuru betiği
`duyurular.txt` dosyasındaki duyurulardan `/srv/kulup/index.html` sayfasını üreten `duyuru.sh` betiğini tamamladım. Betiğe çalıştırma izni verip cron ile her 5 dakikada bir çalışacak şekilde ayarladım. Yeni bir duyuru ekleyerek cron'un sayfayı güncellediğini doğruladım.

## Adım 5 – Ağdan kontrol
`ss` ve `grep` ile 8016 portunun dinlendiğini gördüm. `curl -I` ile `200 OK` yanıtını aldım ve Windows tarayıcısından sayfaya eriştim.

## Adım 6 – Günlükler
`journalctl` ile Nginx servis günlüğünün, `tail` ile erişim günlüğünün son satırlarını aldım. Erişim günlüğündeki satırlarda IP adresini, zamanı, istenen sayfayı ve yanıt kodunu yorumladım.

## Adım 7 – Yedekleme
`~/yedek` klasörünü oluşturup `/srv/kulup` klasörünü `kulup-YYYY-AA-GG.tar.gz` adıyla `tar` ile arşivledim. Arşivin içeriğini açmadan listeledim.

## Adım 8 – README ve GitHub
README dosyasını hazırladım. Her adımın sonunda `git add`, `git commit` ve `git push` ile ayrı kayıtlar oluşturdum.

## Yapay zekâ kullanımı
Ödevi yaparken Claude yapay zekâ asistanını öğretmen gibi kullandım. Adımları ve komutların ne işe yaradığını ondan öğrendim. Komutların hepsini kendi terminalimde kendim çalıştırdım, çıktıları kendim okudum ve yapay zekâya göndererek kontrol ettirdim. README taslağında da yapay zekâdan yardım aldım.
