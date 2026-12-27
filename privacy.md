---
title: Gizlilik Politikası · Privacy Policy
permalink: /privacy/
---

# Pillassist Gizlilik Politikası

Son güncelleme: 27 Aralık 2026

Bu politika, Pillassist mobil uygulamasının (Android ve iOS) hangi
bilgileri, neden ve nasıl işlediğini anlatır. Veri sorumlusu Pillassist'tir.

Pillassist tıbbi bir cihaz değildir; hiçbir hastalığı teşhis etmez, tedavi
etmez, iyileştirmez veya önlemez ve doz önermez. Tıbbi tavsiye için
doktoruna veya eczacına danış. Acil bir durumda hemen 112'yi ara.

## 1. Hangi bilgileri işliyoruz?

**İlaç ve sağlık bilgileri.** Girdiğin ilaç adları, etki miktarı (ör.
500 mg), her dozda aldığın miktar ve birimi, ilaç zamanları ve sıklığı,
stok bilgisi, aldığın, atladığın veya ertelediğin dozların geçmişi ve
notların. Bu bilgiler sağlık verisidir ve özel nitelikli kişisel veri
sayılır.

**Profil bilgileri.** Kendin ve uygulamada takip ettiğin kişiler (ör.
annen) için girdiğin ad, yakınlık ve istersen profil fotoğrafı.

**Hesap bilgileri.** Uygulama ilk açılışta senin için anonim bir kullanıcı
kimliği oluşturur. E-posta, Google veya Apple ile giriş yaparsan e-posta
adresin ve (verirsen) adın da hesabına eklenir.

**Aile paylaşımı bilgileri.** Birini aile çevrene davet ettiğinde, o
kişinin girdiğin e-posta adresi veya telefon numarası kullanılır. Davet
kodunda bu bilgi açık hâliyle değil, yalnızca tek yönlü bir özet (hash) ve
maskelenmiş bir ipucu (ör. a\*\*\*@gmail.com) olarak tutulur. Kişi koda
katıldığında e-posta veya telefonu üyelik kaydına yazılır; bu kaydı
yalnızca sen ve o kişi görebilir. Kimin hangi profilleri gördüğü ve
düzenleme izni olup olmadığı da saklanır.

**Ses.** Sesli ilaç eklemeyi kullanırsan, yalnızca sen konuşurken
mikrofondan alınan ses, metne çevrilmek üzere doğrudan ElevenLabs
hizmetine gönderilir. Pillassist ses kayıtlarını saklamaz. Duyulan ilaç
adı, doğru yazımını bulmak için sunucumuza gönderilir.

**Cihaz ve teknik bilgiler.**
- Aile bildirimleri için cihazının bildirim jetonu (Firebase Cloud
  Messaging).
- İsteklerin gerçek uygulamadan geldiğini doğrulamak için cihaz bütünlüğü
  kontrolü (Firebase App Check; Android'de Play Integrity, iOS'ta
  DeviceCheck).
- Çökme raporları (Firebase Crashlytics): hatanın oluştuğu kod yeri ve
  cihaz bilgisi. İlaç bilgilerini içermez.
- Kullanım istatistikleri (Google Analytics for Firebase): hangi
  ekranların ve seçeneklerin kullanıldığı, ilk açılışta verdiğin cevaplar
  (uygulamayı kimin için ve neden kullandığın ve yakınlık derecesi). İlaç
  adlarını içermez, hesabınla eşleştirilmez. Reklam kimliği kullanılmaz.
  Google, IP adresinden yaklaşık konumunu (ör. ülke veya şehir) çıkarır;
  uygulama telefonunun konumuna erişmez.

**Abonelik bilgileri.** Premium satın alırsan satın alma ve abonelik
durumu Google Play veya App Store ve RevenueCat üzerinden yürütülür.
Ödeme bilgilerin bize ulaşmaz; RevenueCat ilaç bilgilerini almaz.

## 2. Bilgileri neden işliyoruz?

- İlaç hatırlatmalarını kurmak ve doz geçmişini göstermek
- Bilgilerini yedeklemek ve yeni bir telefona taşımak
- Seçtiğin bilgileri aile çevrenle paylaşmak ve onlara bildirim
  göndermek (ör. bir doz kaçırıldığında; bu bildirimlerde varsayılan
  olarak ilaç adı yer almaz)
- Sesli ilaç eklemeyi çalıştırmak
- Aboneliği yönetmek
- Uygulamayı güvende tutmak, hataları bulmak ve düzeltmek
- Uygulamanın nasıl kullanıldığını toplu olarak görüp geliştirmek

Sağlık verilerini açık rızana dayanarak işleriz. Uygulama bu rızayı sesle
ilaç eklemek ya da hesap açmak istediğinde sorar; vermezsen sesli ekleme ve
hesap kapalı kalır, uygulamanın geri kalanı çalışır. Rızanı istediğin zaman geri alabilirsin: hesabın yoksa
uygulamadaki Profil › Gizlilik sayfasından, hesabın varsa hesabını silerek
(bkz. 7. bölüm). Bilgilerini satmayız ve reklam için kullanmayız.

## 3. Bilgiler nerede saklanır?

Bilgilerin önce cihazında saklanır ve uygulama internet olmadan da
çalışır. Giriş yapmadan kullandığın sürece ilaç, doz ve profil bilgilerin
bizim bulutumuza kopyalanmaz. Telefonunun kendi yedeği (Google veya iCloud)
açıksa bu bilgiler senin o yedeğine girebilir; ona biz erişemeyiz. E-posta,
Google veya Apple ile hesap açarsan ya da giriş yaparsan, cihazındaki bu
bilgiler hesabına bağlı güvenli bir bulut alanına (Google Firebase: Cloud
Firestore, Cloud Storage, Cloud Functions) kopyalanır. Firebase sunucuları Amerika Birleşik Devletleri'ndedir. Ses
ElevenLabs'e, abonelik bilgileri RevenueCat'e gönderilir; bu hizmetlerin
sunucuları da yurt dışında bulunabilir.

## 4. Bilgiler kimlerle paylaşılır?

- **Aile çevren:** Yalnızca senin davet ettiğin ve senin seçtiğin
  profilleri görmesine izin verdiğin kişiler. Bir kişiye düzenleme izni
  verirsen o kişi paylaştığın ilaçları değiştirebilir. Paylaşımı istediğin
  zaman kaldırabilirsin.
- **Hizmet sağlayıcılar:** Google (Firebase, Google ile giriş, Google
  Play), Apple (Apple ile giriş, App Store), ElevenLabs (sesten metne
  çeviri) ve RevenueCat (abonelik). Bu şirketler bilgileri yalnızca
  hizmeti sunmak için ve kendi gizlilik politikalarına uygun olarak
  işler.
- **Yasal zorunluluk:** Kanunen zorunlu olduğunda yetkili makamlar.

## 5. Ne kadar süre saklanır?

Bilgilerin, hesabını silene kadar saklanır. Hesabını sildiğinde buluttaki
ilaç, doz geçmişi, profil, fotoğraf, aile çevresi ve davet kayıtların
silinir. Cihazındaki bilgiler, uygulamayı kaldırdığında silinir. Çökme
raporları ve kullanım istatistikleri, Google'ın bu hizmetler için
belirlediği süreler boyunca tutulur ve hesabınla eşleştirilmez.

## 6. Güvenlik

Uygulama ile sunucular arasındaki tüm bağlantılar şifrelidir. Bulut
verilerine yalnızca sen ve paylaşım yaptığın kişiler erişebilir; bu kural
sunucu tarafında uygulanır. Ücretli hizmetlerin anahtarları uygulamanın
içinde değil, sunucuda tutulur. Kilit ekranında ilaç adının görünmesini
istemezsen Bildirim Ayarları'ndan gizleyebilirsin.

## 7. Hakların

Kişisel Verilerin Korunması Kanunu'nun 11. maddesi ve uygulanabilen diğer
mevzuat (ör. GDPR) kapsamında; bilgilerinin işlenip işlenmediğini
öğrenme, bilgi isteme, düzeltilmesini veya silinmesini isteme, işlemeye
itiraz etme ve zarara uğradıysan giderilmesini talep etme haklarına
sahipsin.

Bilgilerini uygulama içinden istediğin zaman düzeltebilir ve
silebilirsin. Hesabını ve tüm bulut verilerini silmek için:
[Hesap ve veri silme](../delete-account/).

## 8. Çocuklar

Pillassist 18 yaşından küçüklerin kendi başına kullanması için
tasarlanmamıştır. Bir ebeveyn veya bakıcı, baktığı kişiler için kendi
hesabında profil oluşturabilir.

## 9. Değişiklikler

Bu politikayı değiştirirsek güncel hâlini bu sayfada yayınlar ve
"Son güncelleme" tarihini değiştiririz.

## 10. İletişim

Soruların ve veri taleplerin için bize yazabilirsin:
[pillassist.support@gmail.com](mailto:pillassist.support@gmail.com)

Bilgilerini uygulama içinden de düzeltebilir ve silebilirsin.

---

## English

# Pillassist Privacy Policy

Last updated: 27 December 2026

This policy explains what the Pillassist mobile app (Android and iOS)
processes, why and how. The data controller is Pillassist.

Pillassist is not a medical device. It does not diagnose, treat, cure or
prevent any medical condition and never suggests a dose. Ask your doctor
or pharmacist for medical advice; in an emergency, call your local
emergency number.

### 1. What we process

**Medication and health information.** The medicine names you enter, their
strength (e.g. 500 mg), the amount and unit you take per dose, dose times
and frequency, stock, the history of doses you took, skipped or snoozed,
and your notes. This is health data, a special category of personal data.

**Profile information.** The name, relationship and, if you add one, photo
of yourself and of the people whose medicines you track (e.g. your
mother).

**Account information.** On first launch the app creates an anonymous user
ID for you. If you sign in with email, Google or Apple, your email address
and (if given) your name are added to your account.

**Family sharing.** When you invite someone, the email address or phone
number you type for them is used. The invite code keeps it only as a
one-way hash and a masked hint (e.g. a\*\*\*@gmail.com). Once the person
joins, their email or phone is written to the membership record, which only
you and that person can read. Which profiles each person sees, and whether
they may edit, is stored too.

**Voice.** If you add a medicine by voice, the microphone audio is sent,
only while you speak, directly to ElevenLabs to be turned into text.
Pillassist does not store recordings. The medicine name that was heard is
sent to our server to find its correct spelling.

**Device and technical information.**
- Your device's push token, for family notifications (Firebase Cloud
  Messaging).
- A device integrity check that requests come from the real app (Firebase
  App Check: Play Integrity on Android, DeviceCheck on iOS).
- Crash reports (Firebase Crashlytics): where in the code an error
  happened and device details. They contain no medication information.
- Usage statistics (Google Analytics for Firebase): which screens and
  options are used and your answers from the first launch (who you use the
  app for and why, and how you are related). They contain no medicine names
  and are not linked to your account. No advertising ID is used. Google
  derives your approximate location (e.g. country or city) from the IP
  address; the app does not access your phone's location.

**Subscriptions.** If you buy Premium, purchases and subscription status go
through Google Play or the App Store and RevenueCat. Your payment details
never reach us; RevenueCat receives no medication information.

### 2. Why we process it

- To schedule medication reminders and show your dose history
- To back up your information and move it to a new phone
- To share what you choose with your family circle and notify them (e.g.
  when a dose is missed; by default these notifications don't name the
  medicine)
- To run voice entry
- To manage subscriptions
- To keep the app secure and find and fix errors
- To see, in aggregate, how the app is used and improve it

We process health data based on your explicit consent. The app asks for it
when you want to add a medicine by voice or open an account; without it,
voice entry and accounts stay off and the rest of the app works. You can withdraw it at any time: on the Profile › Privacy
page in the app if you have no account, or by deleting your account if you
have one (see section 7). We do not sell your information or use it for
advertising.

### 3. Where it is stored

Your information is stored on your device first, and the app works
offline. While you use the app without signing in, your medicine, dose and
profile information is not copied to our cloud. If your phone's own backup
(Google or iCloud) is on, it may be included in that backup of yours, which
we cannot reach. If you open an account or sign in with email, Google or
Apple, that information is copied from your device to a secure cloud space
tied to your account (Google Firebase: Cloud Firestore, Cloud Storage, Cloud
Functions), on servers in the United States. Voice goes to ElevenLabs and
subscription data to RevenueCat, whose servers may also be outside your
country.

### 4. Who it is shared with

- **Your family circle:** only people you invite, and only the profiles you
  let them see. If you give someone edit rights, they can change the
  medicines you share. You can stop sharing at any time.
- **Service providers:** Google (Firebase, Google Sign-In, Google Play),
  Apple (Sign in with Apple, App Store), ElevenLabs (speech to text) and
  RevenueCat (subscriptions). They process information only to provide
  their service and under their own privacy policies.
- **Legal obligations:** authorities, where the law requires it.

### 5. How long it is kept

Until you delete your account. Deleting it removes your medicines, dose
history, profiles, photos, family circle and invites from the cloud. Data
on your device is removed when you uninstall the app. Crash reports and
usage statistics are kept for the periods Google sets for those services
and are not linked to your account.

### 6. Security

All connections between the app and the servers are encrypted. Only you
and the people you share with can reach your cloud data, enforced on the
server. Keys for paid services stay on the server, never in the app. If you
don't want medicine names on the lock screen, you can hide them in
Notification Settings.

### 7. Your rights

Under Article 11 of Turkey's Personal Data Protection Law (KVKK) and other
applicable law (e.g. the GDPR), you have the right to learn whether your
data is processed, to request information, correction or deletion, to
object to processing, and to seek compensation for damage.

You can correct and delete your information in the app at any time. To
delete your account and all cloud data, see
[Account and data deletion](../delete-account/#english).

### 8. Children

Pillassist is not designed for use by people under 18 on their own. A
parent or carer can create profiles for the people they look after in their
own account.

### 9. Changes

If we change this policy, we will publish the new version on this page and
update the "Last updated" date.

### 10. Contact

Write to us with questions or data requests:
[pillassist.support@gmail.com](mailto:pillassist.support@gmail.com)

You can also correct and delete your information in the app.
