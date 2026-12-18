Title: Arch Linux Üzerinde RetroArch Kurulumu ve Yapılandırılması
Date: 2025-03-01 10:00
Modified: 2026-12-18
Category: Oyun
Tags: archlinux, retroarch, emulator, oyun, yazılım, libretro, ppsspp, psp
Slug: arch-linux-uzerinde-retroarch-kurulumu
Authors: yuceltoluyag
Lang: tr
Translation: false
Status: published
Template: article
Image: images/retroarch-xl.webp
Summary: Arch Linux üzerinde RetroArch kurulumu, Libretro çekirdeklerinin Online Updater ile yönetimi, kontrolcü ayarları, BIOS yapılandırması ve PPSSPP ile PSP oyunlarının çalıştırılmasını adım adım anlatıyoruz.
toot: https://mastodon.social/@yuceltoluyag/114985335068268101
bluesky: https://bsky.app/profile/yuceltoluyag.github.io/post/3lvrrvi56r22d


Retro oyunları yeniden deneyimlemek veya farklı oyun konsollarına ait oyunları tek bir arayüz üzerinden çalıştırmak istiyorsanız RetroArch oldukça kullanışlı bir seçenek. Libretro altyapısını kullanan RetroArch, farklı emülatörleri çekirdekler (core) aracılığıyla tek bir arayüz altında bir araya getiriyor.

Bu rehberde RetroArch'ı Arch Linux üzerine kuracak, ilk yapılandırmasını yapacak ve ihtiyaç duyduğumuz emülatör çekirdeklerini RetroArch'ın kendi **Online Updater** aracı üzerinden yöneteceğiz. Kontrolcü profillerini, görsel iyileştirmeleri ve oyun listelerini de yine bu arayüz üzerinden yapılandıracağız.

Son bölümde ise PPSSPP çekirdeğini kullanarak bir PSP oyununu çalıştıracak ve yüksek çözünürlüklü doku paketi (texture pack) kurulumunu göstereceğiz.

## RetroArch nedir?

RetroArch, tek başına bir emülatör değildir. Libretro API'sini kullanan farklı emülatörleri ve oyun motorlarını ortak bir arayüz üzerinden çalıştırmamızı sağlayan bir ön uçtur (frontend).

RetroArch'ta her emülatör bir çekirdek olarak sunulur. Örneğin PlayStation Portable oyunları için PPSSPP, Game Boy Advance oyunları için mGBA gibi farklı çekirdekler kullanabiliriz.

Bu yapı sayesinde her konsol için ayrı bir emülatör arayüzüyle uğraşmak yerine oyunlarımızı tek bir merkezden yönetebiliriz.

## Arch Linux üzerine RetroArch kurulumu

Öncelikle sistemimizi güncelleyelim:

```bash
sudo pacman -Syu
```

Ardından RetroArch'ı ve arayüz için gerekli varlık paketlerini yükleyelim:

```bash
sudo pacman -S retroarch retroarch-assets-ozone retroarch-assets-xmb libretro-core-info
```

Burada kurduğumuz paketlerin görevleri şöyle:

- `retroarch`: RetroArch uygulamasının kendisi.
- `retroarch-assets-ozone`: Ozone arayüzü için gerekli görsel dosyalar.
- `retroarch-assets-xmb`: XMB arayüzü için gerekli görsel dosyalar.
- `libretro-core-info`: Çekirdeklerin RetroArch tarafından tanınmasını sağlayan bilgi dosyaları.

Kurulum tamamlandığında RetroArch'ı uygulama menüsünden açabilir veya terminalden şu komutla çalıştırabilirsiniz:

```bash
retroarch
```

## İlk açılış ve arayüz seçimi

RetroArch ilk açıldığında varsayılan arayüz olan Ozone menüsüyle karşılaşabilirsiniz. Ozone, kontrolcü ve klavye kullanımına uygun, sade bir arayüz sunar.

RetroArch farklı menü sürümleri de sunuyor. Bunlardan biri, PlayStation 3 arayüzünü andıran XMB menüsüdür.

Arayüzü değiştirmek için:

1. `Settings` menüsüne girin.
2. `User Interface` bölümünü açın.
3. `Menu` seçeneğini bulun.
4. Kullanmak istediğiniz arayüzü seçin.
5. Değişikliğin uygulanması için RetroArch'ı yeniden başlatın.

Bu rehberde menü isimlerini takip etmeyi kolaylaştırmak için Ozone arayüzünü esas alacağız.

## RetroArch dizinlerini yapılandırma

RetroArch; çekirdekler, BIOS dosyaları, kayıtlar, ekran görüntüleri ve diğer içerikler için farklı dizinler kullanır.

Bu dizinleri kontrol etmek için:

`Settings → Directory`

bölümünü açın.

Özellikle aşağıdaki konumları bilmek işimizi kolaylaştıracak:

- **System/BIOS:** BIOS ve sistem dosyalarının bulunduğu dizin.
- **Cores:** İndirilen emülatör çekirdeklerinin bulunduğu dizin.
- **Core Info:** Çekirdek bilgi dosyalarının bulunduğu dizin.
- **Save Files:** Oyun içi kayıt dosyalarının bulunduğu dizin.
- **Save States:** Anlık oyun kayıtlarının (save state) tutulduğu dizin.
- **Downloads:** RetroArch üzerinden indirilen dosyaların bulunduğu dizin.

Arch Linux üzerinde kullandığımız paketlerin ve RetroArch yapılandırmasının sürümüne göre varsayılan dizinler farklılık gösterebilir. Bu nedenle internette gördüğünüz bir dizini doğrudan kullanmak yerine kendi RetroArch kurulumunuzdaki `Settings → Directory` bölümünü kontrol edin.

## Emülatör çekirdeği indirme ve yönetme

RetroArch'ın oyun çalıştırabilmesi için ilgili sisteme ait bir çekirdeğe ihtiyacı vardır. Çekirdekleri yönetmek için RetroArch'ın kendi **Online Updater** aracını kullanacağız.

Ana menüden:

`Main Menu → Online Updater → Core Downloader`

yolunu izleyin.

Burada desteklenen sistemlere göre listelenmiş çekirdekleri görebilirsiniz. İhtiyacınız olan sistemi seçtiğinizde ilgili çekirdek indirilecek ve RetroArch tarafından kullanılabilir hâle gelecektir.

Örneğin PSP oyunları için:

`Sony - PlayStation Portable (PPSSPP)`

seçeneğini kullanabilirsiniz.

**Core Downloader seçeneğini göremiyorsanız** menü görünürlüğünü kontrol edin:

1. `Settings → User Interface` bölümüne girin.
2. `Menu Item Visibility` seçeneğini açın.
3. `Show Core Downloader` seçeneğini etkinleştirin.

Ardından Online Updater menüsünü tekrar kontrol edin.

Çekirdekleri bu şekilde yönetmek, RetroArch'ın kendi güncelleme ve dosya yönetimi düzenini kullanmamızı sağlar. Her oyun sistemi için ayrı ayrı paket aramak yerine yalnızca ihtiyacımız olan çekirdeği indiririz.

## Online Updater ile diğer bileşenleri güncelleme

Online Updater yalnızca çekirdek indirmek için kullanılmaz. RetroArch'ın farklı bileşenlerini de buradan güncelleyebiliriz.

Öne çıkan seçenekler:

- **Update Installed Cores:** Kurulu çekirdekleri günceller.
- **Update Core Info Files:** Çekirdek bilgi dosyalarını günceller.
- **Update Assets:** RetroArch arayüzünün ihtiyaç duyduğu varlıkları günceller.
- **Update Controller Profiles:** Kontrolcü profillerini günceller.
- **Update GLSL Shaders:** GLSL shader paketlerini günceller.
- **Update Slang Shaders:** Slang shader paketlerini günceller.
- **Update Cheats:** Hile veritabanını günceller.
- **Playlist Thumbnails Updater:** Oyun listelerindeki kapak ve görselleri indirir.

RetroArch kurulumunu güncel tutmak ve farklı sistemlere ait bileşenleri yönetmek için bu menüyü düzenli olarak kullanabilirsiniz.

## Oyunları RetroArch'a ekleme

Bir çekirdek indirdikten sonra oyunlarımızı çalıştırabiliriz. Bunun için iki temel yöntem bulunuyor.

### Load Content ile oyun çalıştırma

Ana menüden:

`Load Content`

seçeneğine girin. Oyun dosyanızın bulunduğu dizine ilerleyin ve çalıştırmak istediğiniz dosyayı seçin.

RetroArch, dosyanın uzantısına göre uygun çekirdeği önerebilir. Birden fazla uyumlu çekirdek varsa seçim yapmanız istenir.

### Oyun listesi oluşturma

Oyunlarınızı daha düzenli yönetmek için RetroArch'ın tarama özelliğini kullanabilirsiniz.

`Import Content → Scan Directory`

yolunu izleyerek oyunlarınızın bulunduğu klasörü seçin.

RetroArch, tanıdığı oyunları veritabanıyla eşleştirerek ilgili oyun listelerini oluşturabilir. Bu listeler üzerinden oyunlara daha hızlı ulaşabilirsiniz.

Oyun listelerinin kapak görsellerini indirmek için Online Updater içerisindeki `Playlist Thumbnails Updater` seçeneğini kullanabilirsiniz.

## BIOS dosyaları ve sistem gereksinimleri

Bazı emülatör çekirdekleri, ilgili konsolun BIOS dosyalarına ihtiyaç duyar. BIOS, emüle edilen donanımın sistem yazılımının bir kopyasıdır. Her çekirdek BIOS gerektirmez; bazıları ise belirli BIOS dosyaları olmadan düzgün çalışmayabilir.

Burada önemli olan, her çekirdeğin gereksinimini ayrı değerlendirmektir.

BIOS dosyaları için şu yolu izleyebilirsiniz:

1. Kullanacağınız çekirdeğin resmî Libretro dokümantasyonunu veya ilgili projenin wiki sayfasını inceleyin.
2. Gerekli BIOS dosyalarının adlarını, konumlarını ve varsa kontrol toplamlarını (hash) öğrenin.
3. Resmî dokümantasyonda yasal olarak edinilebilecek bir kaynak belirtilmişse o kaynağı kullanın.
4. Böyle bir kaynak yoksa kendi donanımınızdan yasal olarak yedeklediğiniz BIOS dosyalarını kullanın.

RetroArch ve Libretro, telif hakkıyla korunan BIOS dosyalarını veya oyun içeriklerini dağıtmaz. Bu dosyaları edinirken bulunduğunuz yerdeki yasal düzenlemelere dikkat etmelisiniz.

BIOS dosyalarının yerleştirileceği konumu kontrol etmek için:

`Settings → Directory → System/BIOS`

bölümünü açın.

RetroArch genellikle BIOS dosyalarını `system` dizininde arar. Ancak kesin konum ve dosya adları çekirdeğe göre değişebilir. Bu nedenle yalnızca dosyayı doğru klasöre koymak yeterli olmayabilir; dokümantasyonda belirtilen dosya adı ve hash değerleri de eşleşmelidir.

**Önemli:** BIOS dosyalarını rastgele paketlerden veya güvenilirliği belirsiz kaynaklardan indirmeyin. Ayrıca BIOS dosyalarını AUR ya da Pacman üzerinden kurmanız gerekmez. İhtiyacınız olan dosyaları çekirdeğin dokümantasyonuna göre temin edip RetroArch'ın belirlediğiniz System/BIOS dizinine yerleştirin.

## Kontrolcü yapılandırması

RetroArch klavye ve oyun kontrolcülerini destekler. Desteklenen bir kontrolcü bağlandığında çoğu zaman otomatik tanınır. Ancak tuş eşleştirmeleri doğru olmayabilir.

Kontrolcü ayarlarına ulaşmak için:

`Settings → Input → RetroPad Binds → Port 1 Controls`

bölümünü açın.

Buradan tuşları elle eşleştirebilirsiniz.

Kontrolcü profillerini güncellemek için:

`Main Menu → Online Updater → Update Controller Profiles`

seçeneğini çalıştırın.

Bu işlem RetroArch'ın kontrolcü veritabanını günceller. Kontrolcünüz tanınıyor ancak tuşları doğru çalışmıyorsa güncel profilleri indirmek faydalı olabilir.

## Shader ve görsel iyileştirmeler

RetroArch'ın en kullanışlı özelliklerinden biri shader desteğidir. Shader'lar sayesinde eski oyunların görüntüsüne CRT ekran efekti, tarama çizgileri veya farklı görüntü filtreleri uygulayabiliriz.

Shader paketlerini indirmek için:

`Main Menu → Online Updater → Update Slang Shaders`

seçeneğini kullanabilirsiniz.

Shader indirme işlemi tamamlandığında bir oyun açın. Ardından Quick Menu üzerinden:

`Shaders → Load`

yolunu izleyerek istediğiniz shader'ı seçin.

Shader seçenekleri kullandığınız video sürücüsüne ve donanıma göre değişebilir. Performans sorunu yaşarsanız daha hafif bir shader tercih edebilirsiniz.

## PPSSPP ile PSP oyunlarını çalıştırma

Şimdiye kadar RetroArch'ın genel yapılandırmasını yaptık. Bir örnek üzerinden ilerleyerek PSP oyunlarını çalıştıralım.

Öncelikle Online Updater üzerinden şu çekirdeği indirin:

`Sony - PlayStation Portable (PPSSPP)`

PPSSPP çekirdeği, PSP oyunlarını RetroArch içerisinden çalıştırmamızı sağlar. ISO ve CSO gibi yaygın PSP oyun dosyalarını destekler.

PPSSPP'nin çalışması için ayrıca bazı yardımcı varlık dosyalarına ihtiyaç vardır. Bunlar BIOS değildir; çekirdeğin bazı arayüz ve sistem işlevleri için kullandığı dosyalardır.

Bunları indirmek için Online Updater içerisinde `Core System Files Downloader` seçeneği bulunuyorsa açın ve `PPSSPP.zip` dosyasını indirin.

Ardından:

`Load Content`

menüsünden PSP oyun dosyanızı seçin ve PPSSPP çekirdeğiyle çalıştırın.

İlk çalıştırmada görüntü veya performans ayarlarını kontrol etmek isteyebilirsiniz.

## PPSSPP görüntü ve performans ayarları

Oyun çalışırken Quick Menu üzerinden `Core Options` bölümüne girebilirsiniz.

PPSSPP çekirdeği farklı görüntü işleme seçenekleri sunar. Bunlardan biri dahili çözünürlük ayarıdır (Internal Resolution).

Dahili çözünürlüğü yükselttiğinizde oyun daha yüksek çözünürlükte işlenir. Bu, özellikle yüksek çözünürlüklü ekranlarda görüntünün daha temiz görünmesini sağlayabilir. Ancak donanım üzerindeki yük de artar.

PPSSPP çekirdeği OpenGL ve Vulkan gibi görüntü sürücülerini destekler. Sisteminiz ve oyununuz için daha iyi çalışan sürücüyü tercih edebilirsiniz.

Vulkan ile sorun yaşarsanız OpenGL'i deneyebilirsiniz. Her oyunda aynı görüntü sürücüsünün en iyi sonucu vermesi beklenmemelidir.

## PPSSPP için HD Texture Pack kurulumu

PPSSPP'nin güzel özelliklerinden biri, oyunların dokularını yüksek çözünürlüklü dosyalarla değiştirebilmesidir. Böylece eski PSP oyunlarının görüntüsünü iyileştirebiliriz.

Örnek olarak *God of War: Ghost of Sparta* için HD Lite Texture Pack kullandım.

İndirdiğiniz doku paketini arşivden çıkarın. Paket içerisinde oyunun kimlik numarasına (Game ID) karşılık gelen bir klasör bulunur. Bu örnekte oyun kimliği `UCUS98737`.

PPSSPP çekirdeği, doku paketlerini RetroArch'ın **Save Files** dizini altında bulunan `PSP/TEXTURES` klasöründe arar.

Bu nedenle örnekte kullanacağımız tam konum şu şekilde:

```text
~/.config/retroarch/saves/PPSSPP/PSP/TEXTURES/UCUS98737/
```

Klasör yapısının aşağıdaki gibi olması gerekir:

```text
UCUS98737/
├── textures.ini
└── textures/
```

Burada önemli nokta, indirdiğiniz arşivi doğrudan `UCUS98737` klasörünün içine koymamak. Arşivi çıkardıktan sonra `textures.ini` dosyası ve `textures` klasörü doğrudan oyun kimliği klasörünün altında bulunmalıdır.

Doku paketini yerleştirdikten sonra oyunu açın. Quick Menu üzerinden:

`Core Options → Replace Textures`

seçeneğini etkinleştirin.

Doku paketinin yönergelerinde öneriliyorsa dahili çözünürlüğü de artırabilirsiniz. Kullandığınız pakete göre önerilen ayar değişebilir.

Bazı doku paketlerinde Vulkan ile görüntü bozulması veya titreme yaşanabilir. Böyle bir sorunla karşılaşırsanız PPSSPP'nin görüntü sürücüsünü OpenGL olarak değiştirmeyi deneyin.

## RetroAchievements kullanımı

RetroArch, desteklenen oyunlarda RetroAchievements sistemini kullanabilir. Bu sistem, klasik oyunlara başarımlar ekleyerek oynanışa farklı bir motivasyon kazandırır.

Kullanmak için öncelikle [RetroAchievements](https://retroachievements.org/user/babaisme) üzerinden bir hesap oluşturun.

Ardından RetroArch içerisinde:

`Settings → Achievements`

bölümüne girerek kullanıcı adınızı ve şifrenizi yapılandırın.

Başarımların çalışması için kullandığınız çekirdeğin ve oyunun RetroAchievements tarafından desteklenmesi gerekir. Ayrıca bazı çekirdeklerde donanım belleği izleme gibi özelliklerin etkin olması gerekebilir.

## Save State ve oyun kayıtları

RetroArch iki farklı kayıt yöntemini destekler:

- **Save Files:** Oyunun kendi kayıt sistemini kullanarak oluşturduğu kayıt dosyaları.
- **Save States:** Oyunun o anki durumunu doğrudan kaydeden anlık kayıtlar.

Save State özelliği sayesinde oyunun herhangi bir anında kayıt alabilir ve daha sonra aynı noktadan devam edebilirsiniz.

Quick Menu üzerinden `Save State` ve `Load State` seçeneklerini kullanabilirsiniz.

Save State özelliği oldukça kullanışlı olsa da oyunların kendi kayıt sisteminin yerine geçmemelidir. Özellikle farklı çekirdek sürümleri arasında kayıt uyumluluğu değişebilir.

## Sık kullanılan kısayollar

RetroArch'ın klavye kısayolları ve oyun içi hızlı erişim tuşları ayarlanabilir. Varsayılan kısayollar yapılandırmaya göre değişebileceğinden kendi kurulumunuzdaki `Settings → Input → Hotkeys` bölümünü kontrol etmeniz en doğrusu olacaktır.

Buradan menüyü açma, hızlı ileri sarma, kayıt alma ve benzeri işlemler için tuş atamaları yapabilirsiniz.

## Test ortamı

Bu rehberdeki kurulum ve yapılandırma adımlarını aşağıdaki sistem üzerinde uyguladım:

- **İşletim sistemi:** Arch Linux
- **Masaüstü ortamı:** KDE Plasma (Wayland)
- **İşlemci:** Intel Core i5-13400F
- **Ekran kartı:** NVIDIA GeForce RTX 4060 Ti 16 GB
- **RetroArch:** 1.22.2
- **PPSSPP:** Libretro çekirdeği
- **Oyun testi:** God of War: Ghost of Sparta

PSP oyununu Vulkan görüntü sürücüsüyle 1920×1080 çözünürlükte çalıştırdım. Ayrıca DragonRise kontrolcümü RetroArch'ın kontrolcü profillerini güncelleyerek yapılandırdım.

## Video rehberi

RetroArch kurulumunu ve yapılandırma adımlarını uygulamalı olarak görmek isterseniz hazırladığım video rehberine de göz atabilirsiniz.

<script type="module" src="https://cdn.jsdelivr.net/npm/@justinribeiro/lite-youtube@1/lite-youtube.min.js"></script>

<lite-youtube
    videoid="lljU6XsHgK0"
    title="Arch Linux Üzerinde RetroArch Kurulumu ve Yapılandırılması">
</lite-youtube>

*Video 19 Aralık 2026 tarihinde saat 20.00'de (Türkiye saati) yayımlanmak üzere planlanmıştır.*

## Sonuç

RetroArch, farklı oyun sistemlerini tek bir arayüz üzerinden yönetmek isteyen Linux kullanıcıları için oldukça esnek bir çözüm sunuyor.

Arch Linux üzerinde uygulamayı Pacman ile kurduktan sonra çekirdekleri, kontrolcü profillerini, shader'ları ve diğer bileşenleri RetroArch'ın Online Updater aracı üzerinden yönetebiliriz. Böylece yalnızca ihtiyacımız olan sistemleri ekleyerek daha sade bir kurulum elde ederiz.

BIOS gerektiren sistemlerde ise her çekirdeğin dokümantasyonunu incelemek, doğru dosyaları yasal yollarla edinmek ve RetroArch'ın belirlediğimiz BIOS dizinine yerleştirmek önemlidir.

PPSSPP örneğinde gördüğümüz gibi RetroArch yalnızca eski oyunları çalıştırmakla kalmıyor; yüksek çözünürlüklü dokular ve farklı görüntü seçenekleriyle bu oyunları günümüz sistemlerinde daha iyi bir deneyimle oynamamıza da yardımcı oluyor.

Retro oyunlara meraklıysanız RetroArch'a bir şans vermenizi öneririm. İyi oyunlar!