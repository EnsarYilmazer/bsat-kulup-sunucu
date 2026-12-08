# BSAT Kulüp Sunucusu

**Ad Soyad:** Ensar Yılmazer
**Port:** 8041

Bu depo, Bilişim Sistemleri Altyapı ve Teknolojileri dersi dönem ödevidir. Bilişim Kulübü'nün etkinlik duyurularını yayınlayan küçük bir Nginx web sunucusu kurdum.

## Adım 1: Makineyi tanıma
free, df, nproc ve ip kodlarıyla makinenin belleğini (yaklaşık 15 GB), kök dizinin diskini (1007 GB, %1 dolu), çekirdek sayısını (20) ve IP adresini (192.168.125.175) öğrendim. Çıktıları kanitlar/1-makine.txt dosyasına yazdım.

## Adım 2: Kulüp klasörü
kulup grubunu oluşturup kendimi gruba ekledim. /srv/kulup klasörünü açıp sahibini ben, grubunu kulup yaptım. İzinleri 775 yaptım: ben ve grup okuyup yazabiliyor, diğerleri yalnızca okuyabiliyor.

## Adım 3: Nginx
Nginx'i kurdum. Ayar dosyasında portu 8041 yaptım ve kök klasörü /srv/kulup olarak gösterdim. İlk denemede root satırındaki bir hata yüzünden nginx -t başarısız oldu, satırı düzeltince test geçti. Sonra servisi yeniden başlattım ve açılışta otomatik başlaması için etkinleştirdim.

## Adım 4: Duyuru betiği ve cron
duyurular.txt dosyasındaki duyurulardan index.html sayfasını üreten duyuru.sh betiğini yazdım. Betik duyuru sayısını ve güncelleme zamanını da sayfaya yazıyor. Betiğe çalıştırma izni verdim ve cron'a her 5 dakikada bir çalışacak şekilde ekledim. Dosyaya yeni satır ekleyince sayfanın güncellendiğini gördüm.

## Adım 5: Ağdan kontrol
ss ile 8041 portunun dinlendiğini gördüm. curl -I ile istek atınca HTTP/1.1 200 OK yanıtı aldım. Tarayıcıda localhost:8041 adresinde kulübün sayfası açıldı.

## Adım 6: Günlükler
journalctl ile nginx servisinin son kayıtlarını, access.log dosyasından da son istekleri aldım. Servisin hata verip sonra başladığı anı ve curl ile tarayıcıdan gelen istekleri (favicon için 404 dahil) günlükte gördüm.

## Adım 7: Yedek
/srv/kulup klasörünü kulup-YYYY-AA-GG.tar.gz adıyla ~/yedek klasörüne sıkıştırarak yedekledim. Arşivi açmadan tar -tzf ile içeriğini listeledim.

## Yapay zekâ kullanımı
Bu ödevde Claude'dan destek aldım.Ubuntu/WSL ve SSH kurulumunda, nginx root hatasını bulmada ve bazı kodların ne işe yaradığı hakkında yardım aldım.Kodları çalıştırdım ve çıktıları kendim okudum.
