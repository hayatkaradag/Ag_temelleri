AĞ TEMELLERİ (NETWORKING)
Hazırlayan: Nurhayat Karadağ

1. Temel Kavramlar: IP, Port, DNS
   Ağ üzerindeki iletişimi bir mektup gönderme sürecine benzetebiliriz:

IP (Internet Protocol): Cihazın ağ üzerindeki açık adresidir. "Mektup hangi binaya gidecek?" sorusunun cevabıdır. IPv4 (örn: 192.168.1.1) ve IPv6 olmak üzere iki türü bulunur.

Port: Cihaz içindeki kapı numarasıdır. Bir bilgisayarda aynı anda hem web tarayıcısı hem de bir oyun açık olabilir. IP adresi bilgisayarı bulur, Port numarası ise verinin hangi uygulamaya (web için 80/443, veri tabanı için 3306 vb.) gideceğini belirler.

DNS (Domain Name System): İnternetin telefon rehberidir. Biz tarayıcıya google.com yazarız, DNS bunu bilgisayarların anladığı IP adresine (örn: 142.250.184.206) çevirir.

2. İletişim Protokolleri: TCP ve UDP
   Verinin nasıl taşınacağını belirleyen iki ana yöntem vardır:

TCP (Transmission Control Protocol): Güvenli ve garantilidir. Veri gitmeden önce "el sıkışma" (Three-way Handshake) yapılır. Eğer bir paket kaybolursa tekrar gönderilir. (Örn: Web siteleri, E-postalar, Dosya aktarımı).

UDP (User Datagram Protocol): Hızlı ama garantisizdir. Veriyi gönderir ve ulaşıp ulaşmadığını kontrol etmez. Gecikmenin (latency) kritik olduğu durumlarda kullanılır. (Örn: Canlı yayınlar, Online oyunlar, Görüntülü konuşma).

3. Paket Yapısı ve İşleyişi
   Ağ üzerinde veri bütün halde değil, paketler halinde iletilir. Bir paketin temel yapısı üç kısımdan oluşur:

Header (Başlık): Gönderen ve alıcı IP adresi, port numarası ve protokol bilgisi yer alır.

Payload (Veri): Taşınan asıl mesaj veya dosya parçası.

Trailer (Alt Bilgi): Paketin hatasız ulaşıp ulaşmadığını kontrol eden hata kontrol bitleri.

4. Ağ Tanılama Araçları (Troubleshooting)
   Sorun gidermek için kullanılan temel komutlar:

Ping: Hedef cihazın "hayatta" olup olmadığını kontrol eder. Karşı tarafa küçük bir paket gönderir ve yankı (echo) bekler. Bağlantı hızını (ms cinsinden) ölçer.

Traceroute: Bir paketin hedefe giderken hangi yollardan (router/sunucu) geçtiğini gösterir. "Bağlantı nerede kopuyor?" sorusuna yanıt verir.

Nslookup: Bir alan adının (domain) hangi IP adresine bağlı olduğunu sorgular. DNS ayarlarında sorun olup olmadığını anlamamızı sağlar.
