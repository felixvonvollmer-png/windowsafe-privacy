---
title: WindowSafe Gizlilik Politikası
lang: tr
---

# WindowSafe Gizlilik Politikası

**Makine çevirisidir. Şüphe durumunda İngilizce sürüm geçerlidir: https://felixvonvollmer-png.github.io/windowsafe-privacy/privacy-en.html**

Sürüm 0.1.1 · Son güncelleme: 29 Kasım 2026

WindowSafe, normal pencerelerinizin ve sekmelerinizin yerel bir güvenlik kopyasını tutan bir Firefox eklentisidir; böylece kaybolan bir pencereyi yeniden açabilirsiniz. Bu sayfa, neyi sakladığını ve neyi saklamadığını sade bir dille açıklar.

**Kısaca:** WindowSafe yalnızca bilgisayarınızda çalışır. Sunucusu, hesabı, izlemesi ve analitiği yoktur; eklentinin kendisi hiçbir yere bir şey göndermez.

## WindowSafe neyi saklar

Normal Firefox pencereleriniz için şunları saklar:

- açık sekmelerinizin adresleri (URL) ve başlıkları ile sıraları
- sekme grupları ve bir sekmenin sabitlenmiş veya sessize alınmış olup olmadığı
- bir sekmenin kapsayıcısı (Firefox kapsayıcılarını kullanıyorsanız)
- pencere boyutu ve konumu
- WindowSafe içinde verdiğiniz pencere adı ve pencere grubu

## Nerede saklanır

- **Firefox profilinizde**, eklentinin kendi depolama alanında (bir IndexedDB veritabanı) ve kısa ömürlü oturum işaretleri olarak.
- **Dosyalar olarak**: Firefox indirme klasörünüzde günlük bir yedek (`WindowSafe` alt klasörü) ve sizin seçtiğiniz bir yere kendinizin oluşturduğu dışa aktarmalar.

Saklanan bu veriler ve dosyalar **şifrelenmez**. Hassas olabilecek sekme adreslerini ve başlıklarını içerir (örneğin kurum içi veya kişisel sayfaların adresleri). Dosyaları diğer kişisel dosyalarınızı sakladığınız yerde saklayın.

## WindowSafe neyi asla saklamaz

- gizli pencereler (eklentinin bunlarda çalışmasına izin verilmez)
- sayfa içerikleri
- parolalar
- çerezler (aşağıdaki izin notuna bakın)
- gezinti geçmişi
- web sayfalarına yazdığınız her şey

## Aktarım yok

WindowSafe verilerinizi hiçbir yere göndermez. Eklenti ağ isteği içermez, uzak kod yüklemez ve manifestinde "no data collection" (veri toplama yok) bildirir. İçe aktarma yalnızca seçtiğiniz bir dosyayı okur ve mevcut verilerin yerine geçmez, onları silmez.

## İzinler ve neden gerekli oldukları

- `tabs`: pencereleri ve sekmeleri (adres, başlık, sıra, sabitlenme durumu) kaydetmek ve yeniden açmak için okur.
- `tabGroups`: sekme gruplarını kaydeder ve geri yükler.
- `sessions`: yeniden başlatmadan sonra bir pencere yeniden tanınsın diye pencereleri Firefox'un kendi işaretleriyle işaretler.
- `storage`, `unlimitedStorage`: yerel kaydı tutar; büyük profiller varsayılan kotadan fazlasına ihtiyaç duyar.
- `alarms`: eklentiyi sürekli çalışır tutmadan günlük yedeği ve yeniden denemeleri zamanlar.
- `downloads`: günlük yedeği ve dışa aktarmalarınızı dosya olarak yazar ve yalnızca WindowSafe'in kendi yedek dosyalarını yönetir.
- `contextualIdentities`: bir pencere doğru kapsayıcıda yeniden açılsın diye kapsayıcı listenizi okur.
- `cookies`: Firefox bir sekmenin kapsayıcısını yalnızca bu izinle verir. WindowSafe bunu yalnızca bu amaçla kullanır; çerezleri asla okumaz, saklamaz veya değiştirmez.

WindowSafe web sitelerine erişim istemez.

## Verilerinizi silme

- **Eklentiyi kaldırmak**, profilinizdeki eklenti depolama alanını siler.
- İndirme klasöründeki (`WindowSafe` alt klasörü) **yedek dosyaları** ve **dışa aktarmalar** sıradan dosyalardır. Eklentiyi kaldırdığınızda silinmezler; onları kendiniz silin.

## Harici bağlantılar (yalnızca tıkladığınızda)

WindowSafe iki bağlantı içerir. Onlara tıklamadığınız sürece hiçbir yerle bağlantı kurulmaz.

- **Geri bildirim**: bir Google Formu açar. Orada yazdıklarınız geliştiriciye ulaşır ve Google tarafından işlenir; Google'ın gizlilik politikası geçerlidir. Form e-posta adresi istemez; lütfen kişisel veri veya paylaşmak istemediğiniz hiçbir şeyi girmeyin.
- **Bağış**: PayPal'ı açar. PayPal'ın gizlilik politikası geçerlidir; WindowSafe ödeme verisi almaz.

## Çocuklar

WindowSafe genel amaçlı bir araçtır ve çocuklara yönelik değildir. Hiç kimseden kişisel veri toplamaz.

## Değişiklikler

Bu politika değişirse yeni sürüm eklentiyle birlikte yayımlanır ve yukarıdaki tarih güncellenir.

## İletişim

Sorular, hata bildirimleri ve fikirler için lütfen geri bildirim formunu kullanın: https://forms.gle/yt7xFvQc5UJGzPXV7

Form e-posta adresi veya başka kişisel veri istemez. Lütfen girmeyin.

---

[English](privacy-en.html) · [Deutsch](privacy-de.html) · [All languages](index.html)
