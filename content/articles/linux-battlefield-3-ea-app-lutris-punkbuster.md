Title: Linux'ta Battlefield 3: Lutris, EA App, Battlelog ve PunkBuster Rehberi
Date: 2026-12-22 23:09
Modified: 2026-12-23 19:00
Category: Oyun
Tags: linux, battlefield-3, archlinux, lutris, ea-app, wine, battlelog, punkbuster, oyun
Slug: linux-battlefield-3-ea-app-lutris-punkbuster
Authors: yuceltoluyag
Lang: tr
Status: published
Template: article
Summary: Battlefield 3'ü Linux üzerinde Lutris ve EA App kullanarak çalıştırmayı, Battlelog üzerinden çok oyunculu sunuculara bağlanmayı ve PunkBuster sorunlarını çözmeyi anlatıyorum. User Agent uyumluluğu ve Wine sürücü harfi eşleştirmesi gibi önemli ayrıntıları kendi deneyimim üzerinden ele alıyorum.


Battlefield serisinin bende ayrı bir yeri var. Özellikle üçüncü oyunun ses tasarımı, yıkılabilir çevresi ve müzikleri hâlâ aklımda. Ancak aradan geçen yıllar, oyunu Linux üzerinde çalıştırmak isteyenlerin karşısına birkaç eski teknoloji kaynaklı engel çıkarabiliyor.

Bu rehberde Battlefield 3'ü Linux üzerinde **Lutris ve EA App aracılığıyla** nasıl çalıştırabileceğimizi, Battlelog üzerinden çok oyunculu sunuculara nasıl bağlanabileceğimizi ve PunkBuster nedeniyle oyundan atılma sorununu nasıl ele alabileceğimizi anlatıyorum.

Anlatım, kendi sistemimde yaptığım kurulum ve testlere dayanıyor. Özellikle Battlelog ve User Agent bölümünde tarayıcı sürümlerine bağlı farklılıklar olabileceğini unutmayın.

## 🎮 Başlamadan önce

Öncelikle Battlefield 3'ün EA hesabınızda bulunması gerekiyor. Ben oyuna yıllar önce EA Origin üzerinden sahip olmuştum. Bu rehberde de o hesabımdaki oyunu Linux üzerinde çalıştırıyorum.

Kullanacağımız temel bileşenler:

- **Lutris:** Windows oyunlarını ve oyun istemcilerini Linux üzerinde yönetmek için.
- **EA App:** Oyunun sahipliğini doğrulamak ve başlatmak için.
- **Wine:** Windows uygulamalarının Linux üzerinde çalışmasını sağlayan uyumluluk katmanı.
- **Battlelog:** Battlefield 3'ün çok oyunculu sunucu tarayıcısı.
- **PunkBuster:** Oyunun çevrim içi modunda kullanılan hile önleme sistemi.

> **Not:** Bu rehberdeki kurulum akışı Lutris üzerinden EA App kullanımı üzerine kurulu. Steam/Proton kurulumu ayrı bir senaryo; burada iki yöntemi birbirine karıştırmıyorum.

## 1. Lutris üzerinden EA App kurulumu

İlk olarak Lutris'i kurup çalışır durumda olduğundan emin olun. Lutris'in resmî indirme sayfasında dağıtımınıza uygun kurulum seçeneklerini bulabilirsiniz.

- [Lutris indirme sayfası](https://lutris.net/downloads/){:target="_blank" rel="noopener noreferrer"}
- [Lutris EA App yükleyicisi](https://lutris.net/games/install/36644/view){:target="_blank" rel="noopener noreferrer"}

Lutris'in EA App yükleyicisi, gerekli Wine prefix'ini oluşturup EA App kurulumunu gerçekleştirmek için hazırlanmış bir kurulum betiği kullanıyor.[^1]

Lutris üzerinden EA App yükleyicisini çalıştırın ve kurulumun tamamlanmasını bekleyin. Ardından EA hesabınızla oturum açın.

Burada önemli olan nokta, Battlefield 3'ün bulunduğu EA hesabıyla giriş yapmanız. Oyunun başka bir hesapta bulunması hâlinde istemci üzerinden sahiplik doğrulaması yapılamayabilir.

Kurulum tamamlandıktan sonra EA App üzerinden oyunun kütüphanenizde göründüğünü kontrol edin.

## 2. Battlelog ve User Agent sorunu

Battlefield 3'ün çok oyunculu tarafı, günümüzde alışık olduğumuz oyun içi sunucu tarayıcısından biraz farklı çalışıyor. Oyunun eski yapısında sunuculara Battlelog üzerinden ulaşılıyor.

Eskiden EA Origin'i açtığınızda tarayıcıda Battlelog sekmesi açılır, buradan sunucu seçerek oyuna bağlanırdınız. Bugün de Battlefield 3'ün çok oyunculu akışında Battlelog önemli bir yere sahip.

[Battlelog Battlefield 3 sayfası](https://battlelog.battlefield.com/bf3/){:target="_blank" rel="noopener noreferrer"}

Linux üzerinde karşılaşabileceğimiz sorunlardan biri, tarayıcının kendisini Linux olarak tanıtması ve Battlelog'un bu tarayıcı bilgisiyle uyumsuz davranması.

Benim videoda kullandığım yöntem, **User Agent Switcher** türündeki bir tarayıcı eklentisiyle tarayıcının kendisini farklı bir işletim sistemi ve tarayıcı profili kullanıyormuş gibi tanıtmasıydı.

### User Agent nasıl değiştirilir?

1. Tarayıcınıza uygun bir User Agent değiştirme eklentisi kurun.
2. Eklentinin profil listesinden Windows olarak tanımlanan bir tarayıcı profili seçin.
3. Battlelog sayfasını yeniden yükleyin.
4. Sunucuya bağlanmayı tekrar deneyin.

Videoda Internet Explorer 10 ve eski Firefox/Chrome profillerinden bahsediyorum. Ancak burada önemli bir ayrıntı var: **Bu profiller her güncel tarayıcıda aynı sonucu vermeyebilir.**

User Agent değiştirmek, tarayıcının gerçek motorunu eski bir sürüme dönüştürmez. Yalnızca sitenin tarayıcıdan aldığı kimlik bilgisini değiştirir. Ayrıca güncel tarayıcılarda bazı eski User Agent değiştirme yöntemleri artık çalışmayabilir; Battlelog yalnızca User Agent bilgisini değil, başka tarayıcı özelliklerini de kontrol edebilir.[^2]

!!! warning "Her tarayıcıda aynı sonucu beklemeyin"
    Videoda kullandığım yöntem kendi test ortamımda işe yaradı. Ancak tarayıcıların güncellenmesiyle uyumluluk değişebilir. Bir profili seçtiğiniz hâlde bağlantı kurulamıyorsa sorun yalnızca User Agent olmayabilir.

!!! tip "Oyun bittikten sonra eklentiyi kapatın"
    User Agent değişikliğini sürekli açık bırakmanızı önermiyorum. Bazı web siteleri tarayıcınızı yanlış tanıyabilir veya uyumluluk sorunları çıkarabilir. Ben yalnızca Battlefield 3 oynarken etkinleştirip işim bittiğinde kapatıyorum.

## 3. PunkBuster kurulumu ve oyundan atılma sorunu

Battlelog üzerinden bir sunucuya bağlandığınızda karşılaşabileceğiniz bir diğer sorun PunkBuster.

PunkBuster, çok oyunculu oyunlarda hile kullanımını tespit etmek ve engellemek için kullanılan bir anti-cheat sistemidir. Battlefield 3 de hâlâ PunkBuster desteği bulunan oyunlar arasında yer alıyor.[^3]

Videoda özellikle bu durumu göstermek için PunkBuster'ı ilk bağlantı denememde kurmuyorum. Sunucuya bağlanmayı denediğimde oyun beni PunkBuster nedeniyle sunucudan çıkarıyor. Ardından kurulumu yapıp yeniden bağlanıyorum ve bu kez oyuna girebiliyorum.

### PBSetup ile PunkBuster kurulumu

PunkBuster'ın resmî yardımcı aracı PBSetup, istemci dosyalarını kurmak ve güncellemek için kullanılıyor.

[Even Balance – PBSetup](https://evenbalance.com/en/pbsetup){:target="_blank" rel="noopener noreferrer"}

Genel işlem sırası şöyle:

1. Even Balance'ın resmî sayfasından işletim sisteminize uygun PBSetup sürümünü indirin.
2. PBSetup'ı çalıştırın.
3. **Add a Game** seçeneğiyle Battlefield 3'ü listeye ekleyin.
4. Oyunun kurulu olduğu dizini kontrol edin.
5. **Check for Updates** seçeneğiyle PunkBuster dosyalarını güncelleyin.

PBSetup'ın resmî kullanım açıklamasında da oyun ekleme ve güncelleme adımları bu şekilde tarif ediliyor.[^4]

### ⚠️ Wine sürücü harflerine dikkat edin

Burada özellikle altını çizmek istediğim bir ayrıntı var.

Linux üzerinde birden fazla diskiniz varsa oyun dosyalarınız sistem diskinizden farklı bir konumda bulunabilir. Bu diskler Linux dosya sistemi üzerinde olsa bile Wine prefix'i içerisinden baktığınızda sürücü harfleri farklı görünebilir.

Örneğin:

- Windows tarafında alışık olduğunuz oyun yolu `C:` olabilir.
- Wine prefix'i içerisinde ikinci disk `S:` olarak eşleştirilmiş olabilir.

Bu nedenle PBSetup üzerinden oyun dizinini seçerken yalnızca `C:` sürücüsüne bakıp geçmeyin. **Battlefield 3'ün gerçekten kurulu olduğu dizini seçtiğinizden emin olun.**

!!! warning "Yanlış oyun dizini PunkBuster sorununu çözmez"
    PunkBuster dosyalarını yanlış konuma kurarsanız oyun, gerekli dosyaları bulamayabilir ve sizi sunucudan çıkarmaya devam edebilir. Oyun hangi Wine prefix'i ve sürücü eşleştirmesi üzerinden çalışıyorsa, seçtiğiniz yolun da bu kurulumla eşleşmesi gerekir.

Bu ayrıntı özellikle oyunlarını farklı disklerde tutan Linux kullanıcıları için önemli. Benim de birden fazla diskim olduğu için kurulum sırasında dikkat ettiğim noktalardan biri buydu.

## 4. Battlefield 3 hâlâ oynanır mı?

Gelelim işin en keyifli kısmına.

Kendi testimde PunkBuster kurulumunu tamamladıktan sonra sunucuya yeniden bağlandım ve saatlerce oynadım. Yani Linux üzerinde kurulum ve bağlantı tarafını geçtikten sonra oyunun çok oyunculu tarafında vakit geçirmek mümkün oldu.

2026 yılında Battlefield 3'ün sunucularında hâlâ oyuncularla karşılaşabiliyorsunuz. Özellikle düşük pingli sunucular bulduğunuzda hafta sonu birkaç el oynamak için hâlâ güzel bir seçenek.

Ancak oyunun yaşını da hesaba katmak gerekiyor. Karşılaşabileceğiniz en can sıkıcı sorunlardan biri hileciler. Aktif yönetici bulunmayan sunucularda bu durum oyun keyfini ciddi biçimde azaltabiliyor.

Kısacası oyun hâlâ oynanabilir; fakat her sunucudan aynı kaliteyi beklememek gerekiyor.

## Sonuç

Battlefield 3'ü Linux üzerinde çalıştırmak için Lutris ve EA App ile başlayıp Battlelog ve PunkBuster tarafındaki engelleri aşmanız gerekiyor. Kurulumun en önemli ayrıntıları tarayıcı uyumluluğu ve PunkBuster'ın doğru oyun dizinine kurulması.

Benim testimde bu adımları tamamladıktan sonra oyuna bağlanabildim ve sorunsuz şekilde oynayabildim. Özellikle Battlefield 3'ün ses atmosferini ve oynanışını özleyenler için Linux üzerinde yeniden şans vermeye değer.

Bir yerde takılırsanız kullandığınız dağıtımı, tarayıcıyı ve aldığınız hata mesajını yorumlarda paylaşabilirsiniz. Böylece sorunun hangi aşamada ortaya çıktığını birlikte değerlendirebiliriz.

İyi oyunlar!

<script type="module" src="https://cdn.jsdelivr.net/npm/@justinribeiro/lite-youtube@1/lite-youtube.min.js"></script>

## Videolu Rehber
<lite-youtube
    videoid="WkS25gPlcEc"
    title="Linux'ta Battlefield 3: Lutris, EA App, Battlelog ve PunkBuster Rehberi">
</lite-youtube>   

!!! note "Rehber Videosu Görünmüyorsa"
    Türkiye Saatiyle 26 Aralık 2026 tarihinde saat 20:00 da yayınlanacaktır. Kanalımı takip ederek bildirimleri açarsanız yayınlandığında haberdar olabilirsiniz. [YouTube Kanalı](https://www.youtube.com/dolorisback?sub_confirmation=1)

---
## Kaynaklar ve ek okumalar

[^1]: [Lutris – EA App kurulum betiği](https://lutris.net/games/install/36644/view){:target="_blank" rel="noopener noreferrer"}. Lutris'in EA App için sunduğu Wine tabanlı kurulum akışı.

[^2]: [Battlefield 3 Linux kurulum notları](https://github.com/wehrwolfmann/bf3-linux-setup){:target="_blank" rel="noopener noreferrer"}. Güncel tarayıcılarda User Agent bilgisinin tek başına yeterli olmayabileceğine ilişkin teknik açıklamalar. Bu projedeki yöntemler bu rehberde uyguladığım yöntemle aynı değildir.

[^3]: [Even Balance – Desteklenen oyunlar](https://evenbalance.com/en/games){:target="_blank" rel="noopener noreferrer"}. Battlefield 3'ün PunkBuster destekli oyunlar arasında listelendiği resmî sayfa.

[^4]: [Even Balance – PBSetup](https://evenbalance.com/en/pbsetup){:target="_blank" rel="noopener noreferrer"}. PBSetup indirme seçenekleri ve kurulum/güncelleme adımları.