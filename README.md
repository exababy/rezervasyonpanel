# rezervasyonpanel

NetGSM entegrasyonlu, PHP ile yazılmış restoran rezervasyon paneli. Günlük rezervasyonları tek ekranda listeler, yeni kayıt alındığında müşteriye NetGSM üzerinden onay SMS'i gönderir ve rezervasyon listesini / fişlerini yazdırır.

## Özellikler

- Tarihe göre rezervasyon listesi (önceki/sonraki gün, bugün kısayolu) ve günlük özet: rezervasyon, kişi ve çocuk sayısı, 2'li ve 3-4'lü grup adetleri
- Rezervasyon ekleme, düzenleme, silme (müşteri tipi: Bireysel / Kurumsal / Gelin; isim, telefon, yetişkin ve çocuk sayısı, tarih, saat, not)
- Kayıt sırasında isteğe bağlı onay SMS'i (NetGSM SMS API)
- Rezervasyon penceresinde NetGSM santralinden gelen son aramalar ve o an çalan/konuşulan numara; tek tıkla telefon alanına aktarılır
- Yazdırma çıktıları:
  - `print_list.php`: günün listesi, A4
  - `print_receipts.php`: günün tüm fişleri, 80 mm termal
  - `print_single.php`: tek rezervasyon fişi, 80 mm termal
- `get_reservations.php`: seçilen günün rezervasyonlarını JSON olarak döndüren salt okunur uç nokta

## Teknolojiler

PHP (PDO + cURL), MySQL/MariaDB, sade JavaScript (`app.js`), CSS, Font Awesome (CDN).

## Gereksinimler

- PDO MySQL ve cURL eklentileri etkin bir PHP sunucusu
- MySQL veya MariaDB veritabanı
- SMS için NetGSM hesabı ve onaylı SMS başlığı

## Kurulum

1. Dosyaları web sunucusunun yayın dizinine kopyalayın.
2. Veritabanını oluşturup tabloyu içe aktarın:

   ```bash
   mysql -u KULLANICI -p VERITABANI < create_tables.sql
   ```

3. `config.php` içindeki sabitleri kendi bilgilerinizle doldurun.
4. Tarayıcıdan `index.php` adresini açın.

## Yapılandırma

Tüm ayarlar `config.php` dosyasındaki sabitlerdir:

| Sabit | Açıklama |
| --- | --- |
| `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASS` | Veritabanı bağlantısı |
| `NETGSM_USERCODE`, `NETGSM_PASSWORD` | NetGSM API kullanıcı bilgileri |
| `NETGSM_HEADER` | Onaylı SMS başlığı |

SMS metni `sms.php` içindeki `rezervasyonSmsGonder()` fonksiyonunda sabit olarak yazılıdır (Ramazan dileği ve yer tutucu bir iletişim bağlantısı içerir); işletmenize göre düzenleyin. Sayfa başlığındaki işletme adı `index.php` içindedir.

## Proje yapısı

| Dosya | Görev |
| --- | --- |
| `index.php` | Panel arayüzü: liste, istatistikler, rezervasyon penceresi |
| `app.js`, `style.css` | Arayüz davranışı ve stiller |
| `api.php` | AJAX uç noktası (`action`: `add_reservation`, `update_reservation`, `delete_reservation`, `get_reservation`, `get_reservations`, `get_netgsm_numbers`) |
| `sms.php` | NetGSM SMS gönderimi ve SMS metni |
| `config.php` | Veritabanı / NetGSM ayarları, PDO bağlantısı, tarih yardımcıları |
| `create_tables.sql` | `reservations` tablosu |
| `get_reservations.php` | Günlük rezervasyonlar (JSON, `?tarih=YYYY-AA-GG`) |
| `print_list.php`, `print_receipts.php`, `print_single.php` | Yazdırma sayfaları |
| `netgsm_calls.json` | Gelen arama kayıtlarının okunduğu dosya |
| `package.json` | Ağ üzerinden termal yazıcıya (ESC/POS) baskı için Node.js betiği tanımı |

## Notlar

- **Panelde giriş/yetkilendirme yoktur.** `index.php`, `api.php` ve `get_reservations.php` herkese açıktır ve müşteri adı/telefonu içerir. Paneli yalnızca yerel ağda ya da sunucu tarafında (HTTP Basic Auth, IP kısıtı vb.) koruyarak yayınlayın.
- `config.php` gerçek parolalarla doldurulduktan sonra depoya gönderilmemelidir.
- Gelen aramalar `netgsm_calls.json` dosyasından ve oturumdaki `netgsm_current_call` değerinden okunur; bu verileri yazacak NetGSM webhook betiği depoda yer almıyor, ayrıca eklenmesi gerekir.
- `package.json` içindeki betikler `print_thermal.js` dosyasını çağırır; bu dosya depoda yok. Fiş yazdırma şu an tarayıcının yazdırma penceresi üzerinden çalışır.
- `sms.php` içindeki `send_reservation_sms` işlemi `tables` adlı bir tabloya ihtiyaç duyar; `create_tables.sql` bu tabloyu oluşturmaz. Kayıt sırasındaki SMS gönderimi bundan etkilenmez.
- `sms.php` NetGSM'e bağlanırken SSL sertifika doğrulamasını kapatır (`CURLOPT_SSL_VERIFYPEER = false`).
