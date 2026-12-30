# Payna Meeting Note — Gizlilik Politikası

**Türkçe** | [English](#payna-meeting-note--privacy-policy)

*Son güncelleme: 29 Aralık 2026 (uygulama sürümü 1.1.0)*

Payna Meeting Note, toplantılarınızı kaydeden, yazıya döken ve özetleyen bir masaüstü uygulamasıdır. Uygulama, işini **bilgisayarınızda** yapacak şekilde tasarlanmıştır. Bu politika, hangi verilerin cihazınızda kaldığını, hangi durumlarda cihazınızdan çıkabileceğini ve bunu nasıl denetleyebileceğinizi açıklar.

## Kısaca

- Ses kayıtlarınız, transkriptleriniz ve özetleriniz **cihazınızda** saklanır. Uygulama bunları kendiliğinden hiçbir sunucuya göndermez.
- Cihazınızdan veri çıkması yalnızca şu durumlarda olur: (1) **anonim kullanım istatistikleri** (1.1.0 ve sonrasındaki yeni kurulumlarda varsayılan olarak kapalı; açıp istediğiniz zaman kapatabilirsiniz), (2) sizin yazıp gönderdiğiniz **geri bildirim**, (3) özet için sizin seçtiğiniz **harici yapay zekâ servisi**, (4) güncelleme kontrolü ve model indirmeleri gibi **teknik bağlantılar**.
- Toplantı içeriğiniz (ses, transkript, özet, toplantı başlığı, dosya adı) kullanım istatistiklerine **hiçbir zaman** dahil edilmez.

## 1. Cihazınızda kalan veriler

- **Kayıt ve transkripsiyon:** Konuşma tanıma (Whisper veya Parakeet motoru) tamamen cihazınızda çalışır.
- **Özetler:** Cihazınızdaki yerel bir model (yerleşik model veya yerel Ollama) ile üretilebilir. Bu durumda hiçbir içerik cihazınızdan çıkmaz.
- **Saklama:** Kayıtlar, transkriptler, özetler ve yerel veritabanı cihazınızda düzenli dosyalar olarak tutulur. İşletim sisteminizin dosya izinleri ve etkinleştirdiyseniz disk şifrelemesi (BitLocker vb.) bunları korur.
- **Başlangıçta çalışma ve toplantı algılama:** İsterseniz uygulama Windows açılınca pencere göstermeden sistem tepsisinde başlar. Toplantı algılama açıkken hangi uygulamanın mikrofonu kullandığına ve görünür pencere başlıklarına yalnızca cihazınızda bakılır; ses dinlenmez, kayıt kendiliğinden başlamaz; pencere başlıkları kaydedilmez ve hiçbir yere gönderilmez. Uygulamanın teknik günlüğüne (log) algılamayla ilgili şunlar zamanıyla birlikte yazılır: algılanan uygulamanın adı ve işlem adı (ör. Teams, chrome), algılama türü (masaüstü uygulaması ya da tarayıcı), toplantının bittiği, algılamanın açılıp kapatıldığı ve varsa teknik hata iletileri. Bu bilgiler cihazınızda kalır ve hiçbir yere gönderilmez.
- **Silme:** Bir toplantıyı sildiğinizde hem veritabanı kaydı hem de kayıt klasörü diskten kaldırılır. Uygulamayı kaldırırken "uygulama verisini sil" seçeneğini işaretlemezseniz verileriniz cihazınızda kalır; işaretlerseniz silinir.

## 2. Cihazınızdan çıkabilecek veriler

| Ne | Ne zaman | Nereye | Hangi veri | Denetim |
|---|---|---|---|---|
| Anonim kullanım istatistikleri | Yeni kurulumlarda varsayılan olarak kapalı; yalnızca açarsanız (1.0.0 ile kurulanlarda önceki varsayılan açıktı) | PostHog (AB bölgesi sunucuları) | Aşağıda 3. bölümde | Ayarlar veya Hakkında bölümünden kapatılır |
| Geri bildirim | Yalnızca siz gönderirseniz | Payna'nın geri bildirim servisi (Cloudflare) ve e-posta gönderim servisi (Resend) üzerinden Payna ekibine | Yazdığınız mesaj, kategori, isteğe bağlı yanıt adresiniz, uygulama sürümü, işletim sistemi | Göndermek tamamen size bağlı |
| Özet için harici servis | Yalnızca siz bir harici servis seçip kullanırsanız | Seçtiğiniz servis (Claude/Anthropic, Groq, OpenAI, OpenRouter veya kendi uyumlu servisiniz) | Özetlenecek transkript metni (ses kaydı asla gönderilmez) | Yerel model seçerek tamamen önlenir |
| Güncelleme kontrolü | Uygulama açılışında ve "Güncellemeleri Kontrol Et" ile | GitHub (Payna'nın herkese açık sürüm deposu) | Uygulamanın kendisi ek veri göndermez; GitHub, her web sitesi gibi IP adresinizi görür | — |
| Model indirmeleri | Bir konuşma tanıma veya özet modelini indirdiğinizde | Hugging Face ve modelin yayıncısının barındırdığı sunucu | Standart bir indirme isteği; sunucu IP adresinizi görür | Modeli indirmeyerek önlenir |
| Kurumsal lisans (hibrit kod) | Yalnızca hibrit bir kurumsal lisans kodu kullanılıyorsa: etkinleştirmede, arka planda yenilemede (günde yaklaşık bir kez), "Şimdi doğrula" ve "Lisansı bırak" ile | Payna'nın lisans sunucusu (Cloudflare altyapısı) | Aşağıda "Kurumsal lisans" paragrafında | İnternetsiz kod kullanılarak önlenir |
| Lisans iptal listesi | Bir kurumsal lisans kodu girilmişse | GitHub (Payna'nın herkese açık sürüm deposu) | Uygulamanın kendisi ek veri göndermez; GitHub, her web sitesi gibi IP adresinizi görür | — |

Harici servisleri (analitik hizmeti hariç) Payna yönetmez; bu servisler kendi gizlilik politikalarına tabidir.

**Kurumsal lisans.** İnternetsiz kod bu bilgisayarda doğrulanır ve lisans sunucusuyla hiç konuşmaz; yalnızca Payna'nın herkese açık iptal listesi GitHub'dan indirilir ve bu standart indirme isteğinde bilgisayarın IP adresi GitHub'a görünür. Hibrit kod ise etkinleştirilmek ve düzenli olarak yenilenmek için Payna'nın lisans sunucusuna şunları gönderir: lisans kodu, bu bilgisayarın kimliğinin geri çözülemeyen bir özeti (cihaz özeti), uygulama sürümü ve her istekte yeni bir rastgele sayı. Lisans bırakılırken ayrıca bu bilgisayarın sunucudan daha önce aldığı imzalı doğrulama kaydı gönderilir. Toplantılarınız, kayıtlarınız, transkriptleriniz ve özetleriniz hiçbir zaman gönderilmez; bilgisayar adı ve kullanıcı adı da gönderilmez. Sunucuda her bilgisayar için cihaz özeti, ilk ve son görülme zamanı, uygulama sürümü ve bırakma geçmişi tutulur; 90 gün görülmeyen ve lisans kullanmayan bir bilgisayarın kaydı ile 90 günden eski bırakma kayıtları silinir. IP adresiniz saklanmaz; cihaz başına günlük yalnızca internet sağlayıcısı numarası (ASN) ve istek sayısı tutulur ve 30 günü geçenler günlük temizlikte silinir. Sunucu her istek için lisans numarasını ve zamanı içeren kısa bir kayıt yazar; bu kayıtlar altyapı sağlayıcısında (Cloudflare) en çok 7 gün tutulur. Silinen veriler veritabanının geri alma yedeğinde en çok 30 gün daha kalabilir. Bağlantı bilgisi altyapı sağlayıcısında kısa süre işlenebilir. Etkinleşmiş bir bilgisayar sunucuya ulaşamasa da belirli bir internetsiz kullanım süresi boyunca çalışmaya devam eder. Kurumsal lisansı işvereniniz sağlıyorsa bu işlemenin veri sorumlusu işvereninizdir.

## 3. Anonim kullanım istatistikleri

İstatistikler 1.1.0 ve sonrasındaki yeni kurulumlarda varsayılan olarak **kapalıdır**; **Ayarlar** ve **Hakkında** bölümündeki anahtardan açılıp istediğiniz zaman kapatılabilir. Daha önceki bir sürümle (1.0.0) kurulmuş ve bu ayara dokunmamış kurulumlarda istatistikler açık olabilir; aynı anahtardan kapatabilirsiniz. Kapattığınızda bundan sonra istatistik verisi gönderilmez.

**Toplananlar:**

- Cihaz başına rastgele üretilmiş, sizi kimliğinizle ilişkilendirmeyen bir kullanıcı numarası.
- Uygulama sürümü, işletim sistemi, sürümü ve işlemci mimarisi.
- Uygulamanın açılması/kapanması, oturum süresi ve günlük kullanım.
- Hangi özelliklerin kullanıldığı; kayıt başlatma/durdurma, kayıt süresi, transkript parça sayısı, ayar değişiklikleri (ayar türü ve seçilen değer, örneğin seçilen model).
- Özet işlemleri: kullanılan sağlayıcı ve model adı, transkript uzunluğu (karakter sayısı), işlemin başarılı olup olmadığı ve süresi, kısaltılmış hata mesajları.
- Toplantılar için rastgele bir toplantı numarası (başlık veya içerik değil).
- Hata olayları. Hata mesajlarındaki dosya yolları kaydedilmeden önce temizlenir ve mesajlar kısaltılır.

**Toplanmayanlar:**

- Toplantı içeriği: ses, transkript, özet, yapay zekâ konuşmaları.
- Toplantı başlıkları, dosya ve klasör adları, dosya yolları.
- Ad, e-posta adresi veya sizi doğrudan tanıtan herhangi bir bilgi.
- Ses cihazlarınızın adları, tarayıcı/kullanıcı aracısı bilgileri.
- Katılımcı adları, API anahtarları ve parolalar.

**İşleme ayrıntıları:**

- **Sağlayıcı:** PostHog, Avrupa (AB) bölgesindeki sunucularıyla. Analitik projemiz, istemci IP adreslerini saklamayacak şekilde yapılandırılmıştır.
- **Amaç:** Hataları bulmak, performansı iyileştirmek ve hangi özelliklerin işe yaradığını anlayarak ürünü geliştirmek.
- **Erişim:** Yalnızca Payna ekibindeki yetkili kişiler.
- **Saklama:** İstatistik verisini yukarıdaki amaçlar için gerektiği süre boyunca tutarız.

## 4. API anahtarları

Harici bir yapay zekâ servisi için girdiğiniz API anahtarı yalnızca işletim sisteminizin güvenli kimlik bilgisi deposunda (Windows Kimlik Bilgisi Yöneticisi, macOS Anahtar Zinciri, Linux Secret Service) saklanır. Uygulamanın veritabanına veya düz metin dosyalara yazılmaz ve Payna'ya gönderilmez.

## 5. Haklarınız

Verileriniz cihazınızda olduğu için çoğu işlemi doğrudan kendiniz yapabilirsiniz: görüntüleyebilir, dışa aktarabilir ve silebilirsiniz. İstatistikleri istediğiniz zaman kapatabilirsiniz. Cihaz kimliğiniz (rastgele numara) üzerinden istatistik verisiyle ilgili talepleriniz için, ayrıca yanıt adresi bıraktıysanız geri bildirimlerinizle ilgili taleplerinizin silinmesi veya bilgi verilmesi için aşağıdaki iletişim yolundan bize ulaşabilirsiniz. Geçerli veri koruma mevzuatı (6698 sayılı KVKK ve uygulandığı durumlarda GDPR) kapsamındaki haklarınız saklıdır.

## 6. Değişiklikler

Bu politikada önemli bir değişiklik olduğunda güncel metni bu depoda yayımlar ve sürüm notlarında belirtiriz. Sayfanın başındaki tarih, son güncelleme tarihini gösterir.

## 7. İletişim

Gizlilikle ilgili sorularınız için [GitHub Issues](https://github.com/Payna-AI/payna-meeting-note-releases/issues) üzerinden bize yazabilir veya uygulamadaki geri bildirim düğmesini kullanabilirsiniz. Issues herkese açıktır; lütfen kişisel bilgilerinizi orada paylaşmayın, bu tür talepler için geri bildirim düğmesini kullanın.

## 8. Açık kaynak

Payna Meeting Note, MIT lisanslı **Meetily** projesinden türetilmiştir. Veri işleme kodunun tamamı kaynak kodda incelenebilir.

---

# Payna Meeting Note — Privacy Policy

[Türkçe](#payna-meeting-note--gizlilik-politikası) | **English**

*Last updated: 29 December 2026 (app version 1.1.0)*

Payna Meeting Note is a desktop app that records, transcribes and summarizes your meetings. It is designed to do its work **on your own computer**. This policy explains which data stays on your device, when data can leave it, and how you can control that.

## In short

- Your audio recordings, transcripts and summaries are stored **on your device**. The app does not send them to any server on its own.
- Data leaves your device only in these cases: (1) **anonymous usage analytics** (off by default on new installs from 1.1.0; you can turn it on and off at any time), (2) **feedback** that you write and send, (3) an **external AI service** that you choose for summaries, (4) **technical connections** such as update checks and model downloads.
- Your meeting content (audio, transcripts, summaries, meeting titles, file names) is **never** part of the usage analytics.

## 1. Data that stays on your device

- **Recording and transcription:** Speech recognition (the Whisper or Parakeet engine) runs entirely on your device.
- **Summaries:** Can be generated by a local model on your device (the built-in model or a local Ollama install). In that case no content leaves your device.
- **Storage:** Recordings, transcripts, summaries and the local database are kept as regular files on your device, protected by your operating system's file permissions and by disk encryption if you have enabled it (BitLocker etc.).
- **Starting with Windows and meeting detection:** If you choose, the app starts in the system tray when Windows starts, without showing a window. While meeting detection is on, which app uses the microphone and the titles of visible windows are looked at on your device only; no audio is listened to and no recording starts by itself; window titles are not recorded and are never sent anywhere. The app's technical log gets the following about detection, each with its time: the name and process name of the detected app (for example Teams, chrome), the kind of detection (desktop app or browser), that the meeting ended, that detection was turned on or off, and any technical error messages. This information stays on your device and is never sent anywhere.
- **Deletion:** Deleting a meeting removes both its database record and its recording folder from disk. If you do not tick "delete application data" when uninstalling, your data stays on your device; if you do, it is deleted.

## 2. Data that can leave your device

| What | When | Where to | Which data | Your control |
|---|---|---|---|---|
| Anonymous usage analytics | Off by default on new installs; only if you turn it on (installs made with 1.0.0 had it on by default) | PostHog (EU region servers) | See section 3 | Turn off in Settings or About |
| Feedback | Only if you submit it | Payna's feedback service (Cloudflare) and email delivery service (Resend), to the Payna team | Your message, category, optional reply address, app version, operating system | Entirely up to you |
| External service for summaries | Only if you choose and use one | The service you pick (Claude/Anthropic, Groq, OpenAI, OpenRouter or your own compatible endpoint) | The transcript text to be summarized (audio is never sent) | Avoided entirely by choosing a local model |
| Update check | At app start and via "Check for Updates" | GitHub (Payna's public releases repository) | The app sends no additional data; GitHub sees your IP address like any website | — |
| Model downloads | When you download a speech or summary model | Hugging Face and the server hosted by the model's publisher | A standard download request; the server sees your IP address | Avoided by not downloading the model |
| Enterprise licence (hybrid code) | Only if a hybrid enterprise licence code is used: at activation, at background renewal (about once a day), and with "Verify now" and "Release the licence" | Payna's licence server (Cloudflare infrastructure) | See "Enterprise licence" below | Avoided by using an offline code |
| Licence revocation list | If an enterprise licence code has been entered | GitHub (Payna's public releases repository) | The app sends no additional data; GitHub sees your IP address like any website | — |

Payna does not operate the external services (other than the analytics service); they are subject to their own privacy policies.

**Enterprise licence.** An offline code is checked on this computer and never talks to the licence server; only Payna's public revocation list is downloaded from GitHub, and that standard download request shows the computer's IP address to GitHub. A hybrid code, to be activated and renewed regularly, sends the following to Payna's licence server: the licence code, an irreversible digest of this computer's identity (device digest), the app version and a new random number with every request. When the licence is released, the signed verification record this computer received earlier from the server is also sent. Your meetings, recordings, transcripts and summaries are never sent; neither are the computer name or the user name. For each computer the server keeps the device digest, first and last seen times, app version and release history; the record of a computer that has not been seen for 90 days and no longer uses the licence, and release records older than 90 days, are deleted. Your IP address is not stored; per device and per day only the internet provider number (ASN) and the number of requests are kept, and those older than 30 days are deleted by a daily cleanup. For each request the server writes a short record with the licence number and the time; the infrastructure provider (Cloudflare) keeps these records for at most 7 days. Deleted data may remain in the database's restore backup for up to 30 more days. Connection data may be processed briefly by the infrastructure provider. An activated computer keeps working for a limited offline period even when it cannot reach the server. If your employer provides the enterprise licence, your employer is the data controller for this processing.

## 3. Anonymous usage analytics

Analytics is **off by default** on new installs from 1.1.0 and can be turned on or off at any time with the switch in **Settings** and **About**. If you installed an earlier version (1.0.0) and never changed this setting, analytics may be on; you can turn it off with the same switch. Once turned off, no further analytics data is sent.

**What is collected:**

- A randomly generated per-device user ID that does not identify you by identity.
- App version, operating system, its version and processor architecture.
- App start/stop, session duration and daily usage.
- Which features are used; recording start/stop, recording duration, transcript segment count, settings changes (setting type and chosen value, for example the selected model).
- Summary operations: provider and model name, transcript length (character count), success and duration, shortened error messages.
- A random meeting ID for meetings (not the title or any content).
- Error events. File paths in error messages are removed before recording, and messages are truncated.

**What is not collected:**

- Meeting content: audio, transcripts, summaries, AI conversations.
- Meeting titles, file and folder names, file paths.
- Your name, email address or any information that directly identifies you.
- Names of your audio devices, browser/user-agent information.
- Participant names, API keys and passwords.

**Processing details:**

- **Provider:** PostHog, using servers in the European (EU) region. Our analytics project is configured not to store client IP addresses.
- **Purpose:** Finding bugs, improving performance, and improving the product by understanding which features are useful.
- **Access:** Only authorized members of the Payna team.
- **Retention:** We keep analytics data only as long as needed for the purposes above.

## 4. API keys

An API key you enter for an external AI service is stored only in your operating system's secure credential store (Windows Credential Manager, macOS Keychain, Linux Secret Service). It is never written to the app's database or to plain-text files and is never sent to Payna.

## 5. Your rights

Because your data is on your device, you can do most things yourself: view, export and delete it. You can turn analytics off at any time. For requests about analytics data linked to your device ID (the random number), or, if you left a reply address, about your feedback, you can contact us through the channel below to ask for information or deletion. Your rights under applicable data protection law (Turkish KVKK, Law No. 6698, and the GDPR where applicable) remain reserved.

## 6. Changes

When we make a material change to this policy we publish the updated text in this repository and mention it in the release notes. The date at the top shows the last update.

## 7. Contact

For privacy questions, write to us on [GitHub Issues](https://github.com/Payna-AI/payna-meeting-note-releases/issues) or use the feedback button in the app. Issues are public; please do not post personal information there, and use the feedback button for such requests.

## 8. Open source

Payna Meeting Note is derived from the MIT-licensed **Meetily** project. All data-handling code can be reviewed in the source code.
