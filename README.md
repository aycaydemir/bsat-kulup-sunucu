# BSAT Dönem Ödevi - Kulüp Sunucusu

Ad Soyad: Ayça Aydemir
Port: 8069

## Projenin Amacı
Bilişim Kulübünün etkinlik duyurularını yayınlamak
için Ubuntu üzerinde bir web sunucusu kurdum.

## Adım 0 - Kurulum ve Hazırlık
GitHub üzerinde bir depo oluşturdum. SSH bağlantısı
kurarak depoyu Ubuntu ortamına indirdim.

## Adım 1 - Makineyi Tanıma
Bilgisayarın bellek, disk, işlemci ve ağ bilgilerini
Linux komutlarıyla kontrol ettim.

## Adım 2 - Kulüp Klasörü
Kulup grubunu ve /srv/kulup klasörünü oluşturdum.
Klasörün sahiplik ve erişim izinlerini ayarladım.

## Adım 3 - Nginx
Nginx web sunucusunu kurdum. Sunucuyu 8069
portunda çalışacak şekilde yapılandırdım.

## Adım 4 - Duyuru Betiği ve Cron
Duyuruların HTML sayfasına aktarılması için bir
Bash betiği oluşturdum. Cron ile betiğin her
5 dakikada bir otomatik çalışmasını sağladım.

## Adım 5 - Ağdan Kontrol
Sunucunun 8069 portunu dinlediğini kontrol ettim.
Curl komutuyla 200 OK yanıtını aldım ve web
sayfasını tarayıcıda açtım.

## Adım 6 - Günlükler
Nginx servis ve erişim günlüklerinin son beş
satırını inceleyerek kanıt dosyasına kaydettim.

## Adım 7 - Yedek Alma
Kulüp klasörünün tarihli ve sıkıştırılmış
yedeğini aldım. Arşivin içeriğini kontrol ettim.

## Adım 8 - README ve GitHub
Yaptığım işlemleri README dosyasında açıkladım.
Her adımın kanıtlarını GitHub depoma gönderdim.

## Yapay Zekâ Kullanımı
Ödev boyunca ChatGPT'den adımları anlamak,
komutları hazırlamak, komutların ne işe yaradığını
öğrenmek, terminal çıktılarını kontrol etmek ve
README taslağını hazırlamak için yardım aldım.
Komutları kendi Ubuntu ortamımda çalıştırdım.
