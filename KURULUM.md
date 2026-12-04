# Benlik Defteri: Kurulum

Bu klasörde üç dosya var:

- **index.html**: Danışanın defteri doldurduğu sayfa. Her danışan kendine özel linkle girer.
- **admin.html**: Terapist paneli. Danışan eklersiniz, link alırsınız, cevapları okursunuz.
- **content.js**: Sorular, film/kitap önerileri ve veritabanı bağlantı ayarı.

Veritabanı hazır: Supabase projesi **benlik-defteri** (Frankfurt, AB sunucusu).

## 1. Siteyi yayına alın (bir kez)

Üç dosyayı aynı klasörde tutarak bir web sunucusuna yükleyin. Seçenekler:

- **Kendi hosting'iniz:** Örneğin `alanadiniz.com/defter/` klasörüne FTP ya da dosya yöneticisiyle yükleyin.
- **Netlify Drop (ücretsiz):** app.netlify.com/drop adresini açın, klasörü sürükleyip bırakın. Kalıcı olması için ücretsiz hesapla giriş yapın.

Site HTTPS ile açılmalı. Netlify'da ve çoğu hosting'de HTTPS zaten açıktır.

## 2. Terapist hesabını açın (bir kez)

1. supabase.com → **benlik-defteri** projesi → **Authentication → Users → Add user → Create new user**
2. E-posta ve şifrenizi girin, **Auto Confirm User** kutusunu işaretleyin.
3. Önerilir: **Authentication → Sign In / Providers** bölümünde **Allow new users to sign up** seçeneğini kapatın.
4. Panel yetkisi için e-postanızı Claude'a yazın. Ya da **SQL Editor**'de şunu çalıştırın:

```sql
insert into public.admins(email) values ('sizin@epostaniz.com');
```

(E-postayı küçük harfle yazın.)

## 3. Kullanım

1. `.../admin.html` adresini açın ve giriş yapın.
2. **Yeni danışan ekle** → ad ya da rumuz yazın → **Danışan oluştur ve link al**.
3. Linki kopyalayın ya da **WhatsApp ile gönder** düğmesini kullanın.
4. Danışan linki açar, KVKK onay kutusunu işaretler ve yazmaya başlar. Yazdıkları otomatik kaydedilir, istediği zaman kaldığı yerden devam eder. **Defterim** ekranından kendi cevaplarını okuyup PDF alabilir.
5. Panelde danışanı seçince ilerlemesini ve tüm cevaplarını görürsünüz. Buradan **Yazdır / PDF** alabilir, **Linki yenile** ile eski linki iptal edebilir, **Danışanı sil** ile tüm veriyi kalıcı olarak silebilirsiniz.

## Güvenlik notları

- Her danışanın linki tahmin edilemeyen 36 haneli bir anahtar içerir. Bu link o danışanın defterinin anahtarıdır, başkasıyla paylaşılmamalı.
- Cevapları yalnızca panel yetkisi verilen hesap okuyabilir. Danışan linkleri birbirinin cevabını göremez.
- Supabase ücretsiz planda proje 7 gün hiç kullanılmazsa duraklatılır. Panelden "Restore" ile yeniden açılır, veriler silinmez.
