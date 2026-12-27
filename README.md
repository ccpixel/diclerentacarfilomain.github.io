# Dicle Rent & Filo

Türkçe, responsive araç kiralama web sitesi demosu. HTML, CSS ve vanilla JavaScript kullanır; sunucu veya derleme adımı gerektirmez ve GitHub Pages üzerinde yayınlanabilir.

## Başlangıç

- `index.html` dosyasını açın veya klasörü bir statik web sunucusu/GitHub Pages ile yayınlayın.
- `admin.html` yönetim panelini açar. Demo girişi: `admin@dicle.demo` / `DicleDemo2026!`.
- Yeni demo kullanıcı hesabı `kayit.html` üzerinden oluşturulur.

## İçerik

- Ana sayfa, kurumsal sayfalar, günlük/ticari kiralama, şubeler, bayilik, iletişim, SSS, online işlemler, giriş/kayıt, şartname ve yönetim paneli.
- Başlangıçta 19 araç bulunur. Araç teknik bilgileri doğrulanmadığı için yakıt, vites, yolcu ve bagaj verileri boş/belirtilmedi durumundadır.
- Altı hizmet ili ve ilçeleri rezervasyon formunda ayrı teslim alma/bırakma seçimiyle sunulur.
- Rezervasyon, iletişim ve bayilik formları demo kayıtları oluşturur. Gerçek bildirim, ödeme veya kesin rezervasyon yapılmaz.
- Verilen araç filosu görseli varsayılan ana sayfa bannerıdır. Admin panelinden değiştirilebilir; özel banner IndexedDB'de saklanır ve kaldırılınca varsayılan görsel geri gelir. Fotoğraflar tarayıcılar arasında eşitlenmez.
- JSON yedeği araç ve banner görsellerini de içerir. Veriyi sıfırlama, fotoğrafları ve demo kullanıcıları siler.

## Sınırlar

GitHub Pages yalnızca statik dosyalar sunar. Admin ekranındaki demo PIN'i gerçek erişim kontrolü değildir. Demo hesap parolaları düz metin saklanmaz; PBKDF2 özeti kullanılır, ancak bu yapı gerçek bir kimlik doğrulama servisi sağlamaz. Paylaşımlı görsel depolama, e-posta, ödeme, gerçek rezervasyon onayı ve yetkili yönetim için backend veya harici servis gerekir. Şartname metni örnektir ve gerçek ticari kullanımdan önce hukuki inceleme gerektirir.

## Dosya düzeni

`assets/` logo ve görseller, `css/styles.css` tasarım sistemi, `js/data.js` başlangıç verileri, `js/store.js` tarayıcı depolaması ve `js/app.js` sayfa/etkileşim akışlarını içerir. Her sayfa ayrı HTML dosyasıdır ve sayfa içeriğini ortak JavaScript oluşturur.
