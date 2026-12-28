<!-- Kaynak: bu dosya Payna'nın iç deposunda (docs/licensing/) tutulur; herkese açık sürümdeki kopya oradan alınır. Burada elle düzenlemeyin. -->
# Payna Meeting Note: BT yöneticisi rehberi (kurumsal lisans)

**Türkçe** | [English](it-admin-guide.md)

Bu rehber, Payna Meeting Note'un kurumsal lisansını şirket bilgisayarlarına dağıtacak BT yöneticileri içindir.

> **Çalışanlarınızı bilgilendirin; veri sorumlusu kurumunuzdur.** Lisans etkinleştirme ve yenileme sırasında bilgisayardan hangi bilgilerin gönderildiği [4. bölümde](#4-gönderilen-bilgiler) yazılıdır. Aynı bilgi uygulamanın Lisans sekmesinde ve gizlilik politikasında da çalışanlara gösterilir.

## 1. İki kod türü

| | Hibrit kod | İnternetsiz kod |
| --- | --- | --- |
| İnternet | Bir kez etkinleştirme için ve sonra arada bir yenileme için gerekir | Hiç gerekmez |
| Koltuk sayımı | Payna'nın lisans sunucusu sayar | Sayılmaz |
| Değişiklik (koltuk, süre, özellik) | Yeni kod gerekmez; bilgisayarlara kendiliğinden gelir | Yeni kod gerekir |
| Kimin için | İnternete çıkabilen şirket ağları | Kapalı ağlar ve lisans sunucusuna ulaşamayan ağlar |

Hangi kodu aldığınızı Payna size söyler. İnternetsiz kod gerekiyorsa Payna'dan isteyin.

## 2. Kayıt defteriyle dağıtım

Kodu her bilgisayara elle girmek yerine Windows kayıt defteriyle dağıtabilirsiniz (Grup İlkesi, Intune, SCCM ya da betik).

| Ayar | Değer |
| --- | --- |
| Anahtar | `HKEY_LOCAL_MACHINE\Software\Policies\Payna\MeetingNote` |
| Değer adı | `LicenseKey` |
| Tür | `REG_SZ` (dize) |
| Veri | Payna'nın verdiği kod (`PAYNA1-…`), tek satır |

Örnek (yönetici olarak):
```powershell
reg add "HKLM\Software\Policies\Payna\MeetingNote" /v LicenseKey /t REG_SZ /d "<kod>" /f
```

- Aynı yol `HKEY_CURRENT_USER` altında da okunur (kullanıcı başına dağıtım için).
- `Software\Policies` altına normal kullanıcı yazamaz; `HKCU` altında da değer yönetici hakkıyla ya da Grup İlkesiyle (Intune vb.) yazılır.
- **Öncelik sırası:** önce makine (`HKLM`), sonra kullanıcı (`HKCU`), en son kullanıcının Ayarlar'dan girdiği kod. İlk geçerli kod kullanılır.
- Kayıt defteriyle verilen kod uygulamadan kaldırılamaz ve bırakılamaz. Kaldırmak için değeri silin.
- Uygulama kayıt defterini yalnız okur, hiçbir şey yazmaz. Kod uygulama açılışında okunur; değeri değiştirdikten sonra uygulamayı yeniden başlatın.

### Sessiz etkinleşme

- Kayıt defterindeki hibrit kod, uygulama açıldıktan 10–120 saniye sonra arka planda, kullanıcıya bir şey sormadan etkinleşir.
- Etkinleşince kullanıcı "Kurumsal lisans etkinleştirildi: <kurumunuz>" bildirimini görür. Lisans sekmesinde "BT yöneticiniz bu bilgisayara bir lisans kodu tanımlamış" kutusu çıkar.
- Aynı anda açılan çok sayıda bilgisayar sorun değildir; hız sınırına takılan bilgisayar rastgele bir süre bekleyip yeniden dener.
- Kod kullanılamıyorsa (ör. koltuklar dolu, kod iptal edilmiş) Lisans sekmesinde sarı bir kutu nedeni söyler ve kullanıcıdan size haber vermesini ister. Kullanıcı Ayarlar'dan geçerli bir kod girmişse o kullanılır.

> **Uyarı: ağınız lisans sunucusuna ulaşamıyorsa Payna'dan internetsiz kod isteyin.**
> Kayıt defterindeki hibrit kod etkinleşmeyi beklerken, kullanıcının Ayarlar'dan girdiği kod da açılmaz. Lisans sekmesinde "etkinleştirme bekliyor" yazan mavi bir kutu görünür.
> Şirket ağı lisans sunucusuna ulaşamıyorsa (ör. PAC/WPAD otomatik yapılandırması ya da NTLM/Kerberos kimlik doğrulaması isteyen proxy) bütün bilgisayarlar ücretsiz sürümde kalır. Bu durumda internetsiz kodu aynı kayıt defteri değeriyle dağıtın.

## 3. Koltuklar

- Her bilgisayar bir koltuk harcar. Aynı bilgisayardaki farklı Windows kullanıcıları tek koltuk sayılır.
- **Koltuk sayısı:** satın aldığınız koltuk sayısı kadar bilgisayarda kullanın. Daha fazlası gerekiyorsa Payna'ya başvurun. Yer kalmadığında yeni bilgisayar "koltuklar dolu" uyarısı alır.
- 30 gün lisans sunucusuna hiç ulaşmayan bilgisayarın koltuğu kendiliğinden boşalır.
- **Bilgisayar değişimi:**
  - Kullanıcı Lisans sekmesinde "Lisansı bırak" diyebilir. Bilgisayar hemen ücretsiz sürüme döner, ama koltuk en çok 30 gün daha dolu kalır.
  - Koltuğun hemen boşalması için Payna'ya eski bilgisayarın **cihaz kodunu** bildirin.
  - **Kayıt defteriyle lisanslanan bilgisayar:** Payna koltuğu boşaltsa bile, kayıt defteri değeri duruyorsa uygulama bir sonraki kontrolde (en geç 24 saat) kendiliğinden yeniden etkinleşir. Bilgisayarı kalıcı çıkarmak için o bilgisayardan `LicenseKey` değerini de kaldırın.
  - Kullanıcıların kendi bırakmaları 30 günde bir sınırla sayılır (koltuk sayısının %20'si, en az 3). Aynı bilgisayarın, koltuğu dolu dururken tekrarlanan bırakmaları bir kez sayılır.
- Windows'u yeniden kurmak bilgisayarı yeni cihaz yapar. Uygulamayı kaldırıp yeniden kurmak yapmaz.
- **Sanal masaüstleri (VDI):** aynı imajdan klonlanan makineler aynı Windows makine kimliğini (MachineGuid) taşıyorsa tek cihaz sayılırlar. Klonlamadan sonra kimliği benzersizleştirin (Sysprep). Her oturumda sıfırlanan masaüstlerinde internetsiz kod daha uygundur.
- **Terminal sunucusu (RDS, Citrix):** bir sunucudaki bütün oturumlar tek cihaz sayılır. Bu ortamda nasıl lisanslanacağı henüz belli değil; kullanmadan önce Payna'ya danışın.
- **Kodu koruyun:** kayıt defterindeki kodu o bilgisayardaki her kullanıcı okuyabilir. Kodu yalnız lisanslanacak bilgisayarlara dağıtın. Koltuklar beklenmedik şekilde dolarsa Payna'dan yeni kod isteyin; eski kod iptal edilir.
- **Gecikme:** koltuk sayısını düşürmek, süreyi kısaltmak ya da lisansı iptal etmek, her bilgisayarda bir sonraki yenilemede etkili olur. İnternete hiç çıkmayan bilgisayarda bu en geç 30 gün sürer.

## 4. Gönderilen bilgiler

Yalnız **hibrit kod** lisans sunucusuyla konuşur. Bu, etkinleştirmede, arka planda yenilemede (günde yaklaşık bir kez), kullanıcı "Şimdi doğrula" dediğinde ve "Lisansı bırak"ta olur.

- **Gönderilenler:**
  - lisans kodu;
  - bu bilgisayarın kimliğinin geri çözülemeyen bir özeti (cihaz özeti);
  - uygulama sürümü;
  - her istekte yeni bir rastgele sayı.
- Lisans bırakılırken ayrıca bu bilgisayarın sunucudan daha önce aldığı imzalı doğrulama kaydı gönderilir.
- **Gönderilmeyenler:** toplantılar, kayıtlar, transkriptler ve özetler hiçbir zaman gönderilmez. Bilgisayar adı ve kullanıcı adı da gönderilmez.
- **Sunucuda tutulanlar:**
  - her bilgisayar için cihaz özeti, ilk ve son görülme zamanı, uygulama sürümü ve bırakma geçmişi; 90 gün görülmeyen ve lisans kullanmayan bilgisayarın kaydı ile 90 günden eski bırakma kayıtları silinir;
  - cihaz başına günlük internet sağlayıcısı numarası (ASN) ve istek sayısı; 30 günü geçenler günlük temizlikte silinir;
  - her istek için lisans numarası ve zamanı içeren kısa bir kayıt, altyapı sağlayıcısında (Cloudflare) en çok 7 gün.
- Silinen veriler veritabanının geri alma yedeğinde en çok 30 gün daha kalabilir.
- **IP adresi saklanmaz.** Bağlantı bilgisi altyapı sağlayıcısında (Cloudflare) kısa süre işlenebilir.
- **İnternetsiz kod** bu bilgilerin hiçbirini göndermez. Yalnız Payna'nın herkese açık iptal listesi GitHub'dan indirilir; bu standart bir indirme isteğidir ve bilgisayarın IP adresi GitHub'a görünür.

## 5. Ağ gereksinimleri

| Hedef | Port | Ne için |
| --- | --- | --- |
| `lisans.paynayazilim.com.tr` | 443 (HTTPS) | Hibrit kodun etkinleştirilmesi, yenilenmesi ve bırakılması |
| `raw.githubusercontent.com` | 443 (HTTPS) | İptal listesi (her iki kod türünde) |

- **Proxy:**
  - Desteklenenler: Windows'un **elle girilmiş** proxy ayarı (Ayarlar > Ağ ve İnternet > Proxy > "El ile proxy kurulumu") ve `HTTPS_PROXY` / `NO_PROXY` ortam değişkenleri.
  - Proxy ayarı değişirse uygulamayı yeniden başlatın.
- **Desteklenmeyenler:**
  - PAC dosyası ve "Ayarları otomatik algıla" (WPAD);
  - NTLM / Kerberos (Negotiate) kimlik doğrulamalı proxy;
  - makine düzeyi ve WinHTTP proxy ayarları.

  Bu ortamlarda internetsiz kod kullanın ya da lisans sunucusu için doğrudan çıkışı açın.
- **TLS ve SSL denetimi:**
  - Bağlantı Windows'un kendi TLS yığınıyla (SChannel) ve Windows sertifika deposuyla doğrulanır; en az TLS 1.2 kullanılır.
  - SSL denetimi yapan bir güvenlik cihazınız varsa, kök sertifikası Windows deposunda olduğu sürece (ör. Grup İlkesi ile dağıtılmışsa) bağlantı çalışır.
  - Lisans bilgisi ayrıca Payna tarafından imzalıdır; araya giren bir cihaz onu değiştiremez.
- **İnternetsiz çalışma:** etkinleşmiş bir bilgisayar sunucuya ulaşamasa da 30 gün çalışır. Son 7 günde "İnternete bağlanın" uyarısı çıkar. Bağlantı gelince kendiliğinden yenilenir; 30 gün dolarsa ücretsiz sürüme geçer, veriler silinmez.

## 6. Cihaz kodu

Her bilgisayarın Lisans sekmesinde `7F3A-91C2` biçiminde kısa bir **cihaz kodu** görünür. Destek isterken ya da bir bilgisayarın koltuğunu boşalttırırken bu kodu Payna'ya bildirin. Lisans kodunun tamamını göndermeniz gerekmez.

## 7. Sık durumlar

| Görülen | Ne yapılır |
| --- | --- |
| "Etkinleştirme bekliyor" (mavi kutu) sürüyor | Bilgisayar `lisans.paynayazilim.com.tr:443`'e ulaşamıyor. Proxy ve güvenlik duvarını kontrol edin (5. bölüm) ya da Payna'dan internetsiz kod isteyin |
| "Koltuklar dolu" | Payna'dan koltuk artırımı ya da kullanılmayan bilgisayarların boşaltılmasını isteyin (cihaz kodlarıyla) |
| "Etkinleştirme için bir kez internet gerekir" | Kullanıcının girdiği hibrit kod sunucuya ulaşamadı. Ağ sorunu ya da internetsiz kod |
| Lisans birden bitmiş görünüyor | Bilgisayarın saati yanlış olabilir. Saati düzeltin, internete bağlanın ve Lisans sekmesinde "Şimdi doğrula"ya basın |
| "cihaz kimliği okunamadı" | Bilgisayarı yeniden başlatın. Sürerse `HKLM\SOFTWARE\Microsoft\Cryptography` anahtarının okunmasını engelleyen bir güvenlik ayarı olup olmadığını kontrol edin |

Diğer sorular için Payna'ya başvurun.
