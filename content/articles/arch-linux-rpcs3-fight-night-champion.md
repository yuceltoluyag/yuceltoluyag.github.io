Title: Arch Linux'ta RPCS3 Kurulumu ve Fight Night Champion Ayarları
Date: 2026-12-20 16:45
Modified: 2026-12-20 22:00
Category: Oyun
Tags: archlinux, rpcs3, playstation-3, emulasyon, fight-night-champion, linux, vulkan, rusty-psn
Slug: arch-linux-rpcs3-fight-night-champion
Authors: yuceltoluyag
Lang: tr
Status: published
Template: article
Summary: Arch Linux üzerinde RPCS3 kurulumunu ve Fight Night Champion yapılandırmasını anlatıyorum. PS3 sistem yazılımı, Vulkan ayarları, SDL kontrolcü desteği, Rusty-PSN ile oyun güncellemesi, FPS Unlock yaması ve mod kurulumu dâhil kendi test ettiğim süreci adım adım ele alıyorum.


PlayStation 3 oyunlarını Linux üzerinde çalıştırmak istiyorsanız RPCS3, değerlendirebileceğiniz en önemli projelerden biri. Ancak emülatörü kurup oyunu başlatmak her zaman yeterli olmuyor. PS3 sistem yazılımının yüklenmesi, oyun dosyalarının doğru tanıtılması ve oyuna özel ayarların yapılması gerekiyor.

Bu rehberde Arch Linux üzerinde RPCS3 kurulumunu gerçekleştireceğiz. Örnek olarak da Fight Night Champion'ı kullanacağım. Kurulumun ardından oyuna özel CPU ve GPU ayarlarını paylaşacak, Rusty-PSN ile güncelleme işlemini gerçekleştirecek ve FPS Unlock yamasını etkinleştireceğiz.

Son olarak Bare modunu da kullanarak oyunu kendi sistemimde test edeceğim. Yani yalnızca teorik kurulum adımlarını değil, gerçekten kullandığım yapılandırmayı ve karşılaştığım ayrıntıları da aktaracağım.

## Test Sistemi

Öncelikle test yaptığım sistemi paylaşayım. RPCS3, PS3'ün donanım mimarisini yazılım üzerinden taklit ettiği için işlemci ve ekran kartı performansı önemli.

| Bileşen | Yapılandırma |
|---|---|
| İşletim sistemi | Arch Linux |
| Masaüstü ortamı | KDE Plasma |
| Görüntü sunucusu | Wayland |
| İşlemci | Intel Core i5-13400F |
| Ekran kartı | NVIDIA GeForce RTX 4060 Ti 16 GB |
| NVIDIA sürücüsü | 620.85.02 |
| Bellek | 32 GB DDR5 6000 MHz |
| Grafik API | Vulkan |
| RPCS3 sürümü | 0.0.44.20776 |
| Oyun | Fight Night Champion (USA) |
| Oyun kimliği | BLUS30608 |
| Test edilen oyun sürümü | 1.2 |

## RPCS3 Nedir?

[RPCS3](https://rpcs3.net/){: target="_blank" rel="noopener noreferrer"}, PlayStation 3 oyunlarını bilgisayar üzerinde çalıştırmayı amaçlayan açık kaynaklı bir emülatör. Windows, Linux ve diğer desteklenen platformlarda kullanılabiliyor.

PS3'ün kendine özgü işlemci ve grafik mimarisi nedeniyle her oyun aynı uyumluluk seviyesine sahip değil. Bazı oyunlar sorunsuz çalışırken bazıları grafik hataları, ses problemleri veya performans sorunları gösterebiliyor.

Bu yüzden oyun bazında araştırma yapmak önemli. RPCS3'ün uyumluluk listesi ve Wiki sayfaları, bir oyuna başlamadan önce incelemeniz gereken kaynakların başında geliyor.

- [RPCS3 resmî web sitesi](https://rpcs3.net/){: target="_blank" rel="noopener noreferrer"}
- [RPCS3 uyumluluk listesi](https://rpcs3.net/compatibility){: target="_blank" rel="noopener noreferrer"}
- [RPCS3 Wiki](https://wiki.rpcs3.net/){: target="_blank" rel="noopener noreferrer"}

## Arch Linux Üzerinde RPCS3 Kurulumu

Arch Linux kullanıyorsanız RPCS3'ü AUR üzerinden kurabilirsiniz. Ben bu rehberde `rpcs3-bin` paketini tercih ettim.

```bash
yay -S rpcs3-bin
```

Kurulum tamamlandıktan sonra emülatörü terminalden başlatabilirsiniz:

```bash
rpcs3
```

Ben ilk çalıştırmalarda terminal üzerinden başlatmayı tercih ediyorum. Böylece emülatör açılırken veya oyun çalıştırılırken oluşabilecek hata mesajlarını doğrudan görebiliyorum. Elbette RPCS3'ün kendi günlük (log) sistemi de bulunuyor.

Kullandığım AUR paketi uygulamayı `/opt/rpcs3` altında kuruyor ve çalıştırılabilir dosyaya `/usr/bin/rpcs3` üzerinden erişilebiliyor.

RPCS3'ün kullanıcı yapılandırmaları ise ev dizininde tutuluyor:

```text
~/.config/rpcs3/
```

Önbellek dosyaları da şu dizinde bulunuyor:

```text
~/.cache/rpcs3/
```

Burada küçük ama önemli bir ayrıntı var: Uygulamanın sistem dizinine kurulması, kullanıcı ayarlarının da root tarafından yönetildiği anlamına gelmiyor. Kendi kurulumumda yapılandırma dosyaları ve firmware verileri kullanıcı dizinimde tutuldu.

!!! tip "İpucu ⚡️ Emülatörü normal kullanıcı hesabıyla çalıştırın."
    RPCS3'ü başlatmak için `sudo rpcs3` kullanmayın. Kullanıcı yapılandırmalarının ve oyun verilerinin kendi hesabınız altında kalması için emülatörü normal kullanıcı olarak çalıştırın.

## PS3 Sistem Yazılımını (Firmware) Yükleme

RPCS3'ün oyunları çalıştırabilmesi için PlayStation 3 sistem yazılımına ihtiyacı var. Bu dosya `PS3UPDAT.PUP` olarak adlandırılıyor.

Sistem yazılımını Sony'nin resmî destek sayfasından indirebilirsiniz:

[PlayStation 3 sistem yazılımı indirme sayfası](https://www.playstation.com/support/hardware/ps3/system-software/){: target="_blank" rel="noopener noreferrer"}

Dosyayı indirdikten sonra RPCS3'ü açın ve şu menü yolunu izleyin:

**File → Install Firmware**

İndirdiğiniz `PS3UPDAT.PUP` dosyasını seçerek kurulumu başlatın. RPCS3 gerekli dosyaları hazırlayacak ve firmware kurulumunu tamamlayacaktır.

Ben testlerimde 4.93 sürümünü kullandım.

Kurulumun doğru gerçekleştiğini kontrol etmek için şu dosyaya bakabilirsiniz:

```bash
cat ~/.config/rpcs3/dev_flash/vsh/etc/version.txt
```

Benim sistemimde çıktı şu şekildeydi:

```text
release:0
4.93
```

Burada iki farklı kavramı birbirine karıştırmamak gerekiyor. PS3 sistem yazılımı, emülatörün ihtiyaç duyduğu konsol yazılımını sağlıyor. Oyun güncellemeleri ise belirli bir oyuna ait ayrı paketler. Birini kurmak diğerinin yerine geçmiyor.

## Fight Night Champion Oyununu RPCS3'e Ekleme

Bu rehberde kullandığım oyun Fight Night Champion'ın ABD sürümü.

Oyun kimliği:

```text
BLUS30608
```

PS3 disk oyunları RPCS3'e eklenirken oyun dosyalarının doğru klasör yapısında bulunması gerekiyor. Elinizde sıkıştırılmış bir arşiv varsa dosyaları önce dışarı çıkartın.

Örneğin oyun klasörünün içerisinde `PS3_GAME` dizinini görmeniz gerekir. Arşiv yöneticisinde oyun klasörünün içine girip dosyaları orada bırakmak yerine, oyun klasörünü bir bütün olarak dışarı çıkartın.

Ardından RPCS3 içerisinden **File → Add Games** seçeneğini kullanarak oyunların bulunduğu dizini gösterin.

Oyun kimliğini ve sürümünü RPCS3 üzerinden kontrol edebilirsiniz. Benim kullandığım kopyanın kimliği `BLUS30608`, ilk kurulumdaki sürümü ise `1.00` idi.

!!! warning "Dikkat! Oyun dosyalarının kaynağına dikkat edin."
    RPCS3 bir oyun dağıtım aracı değildir. Kendi yasal oyun kopyanızdan oluşturduğunuz dosyaları kullanın. Oyun dosyalarının doğru ve değiştirilmemiş bir disk dökümü olması, sorun giderme aşamasında da önemlidir.

Oyunların hazırlanması ve RPCS3'e eklenmesi hakkında daha fazla bilgi için [RPCS3 Quickstart rehberini](https://rpcs3.net/quickstart){: target="_blank" rel="noopener noreferrer"} inceleyebilirsiniz.

## Oyun Uyumluluğu: Unplayable Etiketi Her Şey Demek Değil

Fight Night Champion, RPCS3 uyumluluk listesinde `Unplayable` olarak işaretlenmiş durumda. Ancak bu etiketi tek başına oyunun hiçbir koşulda çalışmayacağı şeklinde yorumlamamak gerekiyor.

Ben bu oyunu kendi sistemimde çalıştırıp oynayabildim. Dolayısıyla uyumluluk listesinde gördüğünüz sınıflandırma önemli bir referans olsa da her donanım ve yapılandırma için kesin bir sonuç anlamına gelmiyor.

Bunu biraz ProtonDB'ye benzetebilirsiniz. Kullanıcılar farklı sistemlerdeki deneyimlerini paylaşıyor ve bu bilgiler oyunun mevcut durumunu anlamaya yardımcı oluyor. RPCS3 tarafında da uyumluluk listesine ek olarak oyun Wiki sayfasını incelemenizi öneririm.

Bir oyun için yeterli bilgi bulamazsanız YouTube üzerinde farklı kullanıcıların testlerine de bakabilirsiniz. Ancak başka bir sistemde sorunsuz çalışan oyunun sizin bilgisayarınızda da aynı sonucu vereceğini varsaymayın.

- [RPCS3 uyumluluk listesi](https://rpcs3.net/compatibility){: target="_blank" rel="noopener noreferrer"}
- [RPCS3 Wiki](https://wiki.rpcs3.net/){: target="_blank" rel="noopener noreferrer"}

## Fight Night Champion İçin Oyuna Özel Yapılandırma

RPCS3'ün kullanışlı özelliklerinden biri, her oyun için ayrı yapılandırma oluşturabilmeniz. Böylece bir oyunda yaptığınız değişiklikler diğer oyunların ayarlarını etkilemiyor.

Bunun için oyun listesinde Fight Night Champion'a sağ tıklayın ve şu seçeneği kullanın:

**Create custom configuration from default settings**

Bu seçenek, varsayılan ayarlardan oyuna özel bir yapılandırma oluşturuyor. Bundan sonra CPU, GPU ve diğer ayarlarda yaptığınız değişiklikler yalnızca Fight Night Champion için geçerli oluyor.

Ben de bu rehberdeki ayarları oyun için oluşturduğum özel yapılandırmada kullandım.

### CPU Ayarları

İşlemci sekmesinde kullandığım yapılandırma şu şekilde:

| Ayar | Değer |
|---|---|
| PPU Decoder | Recompiler (LLVM) |
| SPU Decoder | Recompiler (LLVM) |
| SPU XFloat Accuracy | Approximate XFloat |
| SPU Block Size | Safe |
| Preferred SPU Threads | Auto |
| Thread Scheduler | Operating System |
| Max Power Saving CPU-preemptions | 0 |

Bu değerler benim Fight Night Champion için kullandığım yapılandırmayı gösteriyor. Farklı işlemci mimarilerinde veya farklı oyunlarda aynı ayarların aynı sonucu vereceğini varsaymayın.

### GPU Ayarları

Grafik tarafında Vulkan kullanıyorum. Ekran kartım NVIDIA GeForce RTX 4060 Ti.

Kullandığım GPU ayarları:

| Ayar | Değer |
|---|---|
| Renderer | Vulkan |
| Graphics Device | NVIDIA GeForce RTX 4060 Ti |
| Default Resolution | 720p (Recommended) |
| Resolution Scale | 150% (1920x1080) |
| Resolution Scale Threshold | 16x16 (Default) |
| Output Scaling | Bilinear |
| Aspect Ratio | 16:9 |
| Framelimit | Auto |
| Anisotropic Filter | 16x |
| Anti-Aliasing (MSAA) | Auto |
| ZCULL Accuracy | Precise (Slowest) |
| Shader Quality | High |
| VSync | Disabled |
| Enable 3D Support | Kapalı |
| VR Headset (OpenXR) | Disabled |
| Shader Mode | Async Recompiler (multi-threaded) |

Burada özellikle çözünürlük ölçeklendirmesine dikkat çekmek istiyorum. PS3 oyunlarının varsayılan çözünürlüğü 720p olsa da RPCS3 üzerinden bu değeri yükseltebilirsiniz.

Benim monitörüm 1920x1080 çözünürlüğünde olduğu için Resolution Scale değerini %150 olarak ayarladım. Böylece oyunu 1920x1080 çözünürlükte görüntülüyorum.

VSync seçeneğini kapalı tutuyorum. Ancak oyun sırasında görüntü yırtılması (tearing) yaşarsanız bu seçeneği etkinleştirerek deneyebilirsiniz.

### Ek Grafik Ayarları

GPU sekmesindeki Additional Settings bölümünde kullandığım değerler:

| Ayar | Durum |
|---|---|
| Write Color Buffers | Açık |
| Asynchronous Texture Streaming | Açık |
| Strict Rendering Mode | Kapalı |
| Stretch To Display Area | Kapalı |
| Multithreaded RSX | Kapalı |

Write Color Buffers ve Asynchronous Texture Streaming seçeneklerini Fight Night Champion için oyun Wiki'sinde belirtilen öneriler doğrultusunda etkinleştirdim.

Bu seçenekleri her oyun için gelişigüzel açmak yerine, ilgili oyunun Wiki sayfasındaki tavsiyeleri kontrol etmenizi öneririm.

### Ses Ayarları

Ses tarafında FAudio kullanıyorum. Kendi testimde sesle ilgili bir problem yaşamadım.

Ancak oyun sırasında çatırdama, cızırtı veya kesilme gibi sorunlarla karşılaşırsanız RPCS3'ün ses ayarlarını inceleyip farklı ses seçeneklerini deneyebilirsiniz. Her sistemde aynı ses yapılandırması en iyi sonucu vermeyebilir.

## Gamepad Yapılandırması

RPCS3 üzerinden oyun kolunuzu tanımlamak için **Pads** bölümüne girmeniz gerekiyor.

Burada farklı kontrolcü işleyicileri (handler) bulunuyor. Arch Linux Wiki'de evdev seçeneği önerilse de bu, SDL seçeneğinin çalışmayacağı anlamına gelmiyor.

Ben kendi sistemimde SDL seçeneğini kullandım ve Xbox 360 kontrolcüm sorunsuz şekilde algılandı. Oyun sırasında da herhangi bir kontrol problemi yaşamadım.

Markası veya modeli net olmayan kontrolcülerde SDL ya da evdev seçeneklerini deneyebilirsiniz. Hangi seçeneğin daha iyi çalışacağı kullandığınız kontrolcüye ve sistem yapılandırmasına bağlı olabilir.

## Rusty-PSN ile Fight Night Champion Güncellemesi

RPCS3'te oyun güncellemelerini kurmak için ilgili oyuna ait güncelleme paketine ihtiyacınız var. Ben bu işlemde Rusty-PSN aracını kullandım.

Daha önce oyun güncellemeleri için Discord üzerinden çalışan bir bot kullanıyordum. Ancak alternatif arayışım sırasında Rusty-PSN ile karşılaştım.

Rusty-PSN, PS3, PS4 ve PS Vita oyunlarının güncellemelerini Sony'nin sunucularından indirebilen bir araç. Linux ve Windows desteği bulunuyor; ayrıca hem komut satırı hem de grafik arayüzü sürümü mevcut.

Ben grafik arayüzünü tercih ediyorum.

[Rusty-PSN GitHub deposu](https://github.com/RainbowCookie32/rusty-psn){: target="_blank" rel="noopener noreferrer"}

### Rusty-PSN Kurulumu ve Kullanımı

Rusty-PSN'in [GitHub Releases sayfasından](https://github.com/RainbowCookie32/rusty-psn/releases){: target="_blank" rel="noopener noreferrer"} işletim sisteminize uygun paketi indirebilirsiniz.

Linux için grafik arayüz sürümünü tercih edecekseniz `rusty-psn-egui-linux.zip` dosyasını indirin. Arşivi çıkarttıktan sonra içerisindeki çalıştırılabilir dosyayı başlatabilirsiniz.

Projenin GitHub sayfasında Arch Linux için `libxcb` ve `libxkbcommon` bağımlılıkları da belirtiliyor. Grafik arayüz açılmazsa proje deposundaki güncel kurulum notlarını kontrol edin.

Benim kullandığım grafik arayüzündeki işlem sırası şöyle:

1. Rusty-PSN'i açın.
2. **Pick folder** seçeneğini kullanarak indirilen güncellemelerin kaydedileceği klasörü belirleyin.
3. Güncellemesini aradığınız oyunun seri numarasını girin.
4. Fight Night Champion için `BLUS30608` kimliğini kullanın.
5. Arama sonucunda listelenen güncellemeyi seçip indirin.

Benim kullandığım Fight Night Champion kopyası başlangıçta 1.0 sürümündeydi. Rusty-PSN üzerinden oyunun 1.2 güncellemesini bulup indirdim.

İndirme tamamlandıktan sonra RPCS3'e dönün ve şu menüyü açın:

**File → Install Packages/Raps/Edats**

Rusty-PSN'in indirdiği oyun güncelleme paketini seçerek kurulumu başlatın. Kurulum tamamlandığında RPCS3 güncellemeyi ilgili oyunla eşleştirir.

Ben de bu işlemden sonra Fight Night Champion'ı 1.2 sürümüne yükselttim.

### Oyun Sürümü ve Bölge Uyumluluğuna Dikkat

Oyun güncellemelerinde en önemli ayrıntılardan biri seri numarasıdır.

Fight Night Champion'ın ABD sürümünü kullandığım için `BLUS30608` kimliğine ait güncellemeyi indirdim. Farklı bölgeye ait bir güncelleme veya yama kullanmamalısınız. Avrupa sürümü gibi farklı bölge kimlikleriyle hazırlanan paketler sizin kopyanızla uyumlu olmayabilir.[^1]

!!! warning "Dikkat! Yanlış bölgeye ait güncellemeyi kurmayın."
    Güncelleme paketinin oyun kimliği ve bölgesi, elinizdeki oyun kopyasıyla eşleşmeli. Yalnızca sürüm numarasına bakarak paket seçmeyin. Önce seri numarasını kontrol edin.

## FPS Unlock Yamasını Etkinleştirme

RPCS3, desteklenen oyunlar için çeşitli yamalar sunuyor. Bunlar arasında FPS sınırını değiştiren yamalar, grafik düzeltmeleri ve farklı oyun davranışlarını değiştiren seçenekler bulunabiliyor.

Yama listesini açmak için RPCS3 içerisindeki **Manage → Game Patches** bölümünü kullanabilirsiniz. İlk kullanımda yama listesini indirmeniz veya güncellemeniz istenebilir.

Ardından yalnızca sahip olduğunuz oyunları gösterecek şekilde filtreleme yapabilirsiniz.

Fight Night Champion için `BLUS30608` kimliğine ait FPS Unlock yamasını burada buldum. Ancak ilk kontrolüm sırasında yamanın 1.2 sürümü için hazırlandığını, benim oyun kopyamın ise 1.0 olduğunu gördüm. Bu nedenle o aşamada yamayı etkinleştirmedim.

Önce Rusty-PSN üzerinden oyunu 1.2 sürümüne güncelledim. Güncelleme sonrasında tekrar yama listesine dönerek FPS Unlock seçeneğini etkinleştirdim.

Buradaki önemli nokta şu: Bir yamanın listede görünmesi, her oyun sürümüyle uyumlu olduğu anlamına gelmez. Yama açıklamasında belirtilen sürüm ve oyun kimliğini kontrol etmeden etkinleştirmeyin.

## Fight Night Champion Modları

Oyunu biraz daha farklı bir hâle getirmek için modlardan da yararlanabilirsiniz.

Benim kullandığım modlardan biri Bare modu. Bu mod, boksörlerin eldivenlerini kaldırarak karşılaşmaları farklı bir görünüme kavuşturuyor.

Bunun dışında Forever Team tarafından hazırlanan, daha fazla boksörün kilidini açan ve oyuna farklı içerikler ekleyen modlu sürümler de bulunuyor.

Modları araştırırken geliştiricilerin paylaştığı kaynakları ve modun hangi oyun sürümü için hazırlandığını kontrol edin. Ben bu modları araştırırken geliştiricilerin topluluk paylaşımlarından yararlandım.

!!! warning "Dikkat! Mod sürümünü oyun kimliğiyle eşleştirin."
    Modun oyun bölgesi ve sürümüyle uyumlu olduğundan emin olun. Farklı seri numarası veya sürüm için hazırlanmış dosyaları kullanmak oyunun çalışmamasına ya da beklenmeyen sorunlara yol açabilir.

## İlk Çalıştırma ve Önbellek Oluşturma

RPCS3'te bir oyunu ilk kez başlattığınızda bazı modüllerin ve shader verilerinin önbelleğe alınması gerekebilir.

Bu işlem sırasında oyun açılacakmış gibi görünse de emülatör arka planda hazırlık yapıyor olabilir. İşlemin tamamlanmasını bekleyin. Gereken süre bilgisayarınızın donanımına ve oyuna bağlı olarak değişebilir.

İlk çalıştırmadaki bu hazırlık sürecini doğrudan oyun performansındaki bir problem olarak değerlendirmeyin. Sonraki çalıştırmalarda bazı hazırlık işlemlerinin tekrar yapılmasına gerek kalmayabilir.

## Fight Night Champion Performans Testi

Kurulum, oyun ayarları ve güncelleme işlemlerini tamamladıktan sonra Fight Night Champion'ı kendi sistemimde test ettim.

Test sırasında kullandığım yapılandırma şöyleydi:

- Vulkan grafik API'si.
- 1920x1080 çözünürlük.
- SDL üzerinden Xbox 360 kontrolcüsü.
- Fight Night Champion 1.2 sürümü.
- Etkinleştirilmiş FPS Unlock yaması.
- Eldivenleri kaldıran Bare modu.

Oynadığım bölümde grafik veya ses problemiyle karşılaşmadım. Oyun sırasında takılma ya da donma da yaşamadım.

Elbette bu sonuçlar benim donanımım ve kullandığım yapılandırma için geçerli. RPCS3'ün oyun uyumluluğu ve performansı sistemden sisteme değişebilir. Bu nedenle kendi sisteminizde de oyun bazında test yapmanızı öneririm.
<script type="module" src="https://cdn.jsdelivr.net/npm/@justinribeiro/lite-youtube@1/lite-youtube.min.js"></script>

- ilk video budur. Bu video ve reddit'de gelen talepler üzerine rehber videosuda hazırlanmıştır.
<lite-youtube
    videoid="pDagcCWBBr0"
    title="Linux'ta Efsane Boks Maçım: Fight Night Champion">
</lite-youtube>

- Bu rehber videosudur. Videoda kurulum ve test sürecini adım adım gösteriyorum. Yazılı rehberle birlikte takip edebilirsiniz.
<lite-youtube
    videoid="lZTR1QQkrn4"
    title="Arch Linux'ta RPCS3 Kurulumu ve Fight Night Champion Ayarları - Rehber Videosu">
</lite-youtube>   

!!! note "Rehber Videosu Görünmüyorsa"
    Türkiye Saatiyle 23 Aralık 2026 tarihinde saat 20:00 da yayınlanacaktır. Kanalımı takip ederek bildirimleri açarsanız yayınlandığında haberdar olabilirsiniz. [YouTube Kanalı](https://www.youtube.com/dolorisback?sub_confirmation=1)
    
## Sonuç

Arch Linux üzerinde RPCS3 kurarak Fight Night Champion'ı çalıştırdım. PS3 sistem yazılımını yükledikten sonra oyunu emülatöre ekledim, oyuna özel CPU ve GPU ayarlarını yapılandırdım ve Rusty-PSN ile oyunu 1.2 sürümüne güncelledim.

Güncelleme sonrasında FPS Unlock yamasını da etkinleştirdim. SDL kontrolcü yapılandırması ve Bare modu ile yaptığım testlerde herhangi bir sorun yaşamadım.

RPCS3 kullanırken akılda tutulması gereken en önemli nokta, her oyunun farklı ayar ve uyumluluk gereksinimlerine sahip olması. Bu nedenle yalnızca genel emülatör ayarlarına bağlı kalmayıp oyun Wiki sayfalarını ve diğer kullanıcıların deneyimlerini de incelemenizi öneriyorum.

Videoda gösterdiğim kurulum ve oyun testini yazılı olarak da takip edebilmeniz için süreci burada bir araya getirdim. Umarım rehber, Arch Linux üzerinde RPCS3 kullanmak isteyenlere yardımcı olur.

## Kaynaklar

- [RPCS3 resmî web sitesi](https://rpcs3.net/){: target="_blank" rel="noopener noreferrer"}
- [RPCS3 Quickstart – Kurulum ve kullanım rehberi](https://rpcs3.net/quickstart){: target="_blank" rel="noopener noreferrer"}
- [RPCS3 uyumluluk listesi](https://rpcs3.net/compatibility){: target="_blank" rel="noopener noreferrer"}
- [RPCS3 Wiki](https://wiki.rpcs3.net/){: target="_blank" rel="noopener noreferrer"}
- [Arch Linux Wiki – RPCS3](https://wiki.archlinux.org/title/RPCS3){: target="_blank" rel="noopener noreferrer"}
- [Sony – PlayStation 3 sistem yazılımı](https://www.playstation.com/support/hardware/ps3/system-software/){: target="_blank" rel="noopener noreferrer"}
- [Rusty-PSN GitHub deposu](https://github.com/RainbowCookie32/rusty-psn){: target="_blank" rel="noopener noreferrer"}
- [Rusty-PSN sürümleri](https://github.com/RainbowCookie32/rusty-psn/releases){: target="_blank" rel="noopener noreferrer"}

[^1]: RPCS3 Quickstart rehberinde oyun güncellemelerinin ilgili oyun kimliği ve bölgesiyle eşleşmesi gerektiği belirtiliyor. Farklı bölgelere ait güncelleme paketlerini karıştırmak oyun verilerinde sorunlara yol açabilir. Ayrıntılar için [RPCS3 Quickstart – oyun güncellemeleri](https://rpcs3.net/quickstart){: target="_blank" rel="noopener noreferrer"} bölümüne bakabilirsiniz.