Title: Linux'ta Red Dead Redemption 1 ve 2 Türkçe Yama Kurulumu
Date: 2027-01-02 00:00
Modified: 2027-01-02 00:01
Category: Oyun
Tags: Red Dead Redemption, RDR1, RDR2, Arch Linux, Linux, Steam, Lutris, Proton, Wine, Türkçe Yama
Slug: linux-red-dead-redemption-1-2-turkce-yama
Authors: yuceltoluyag
Summary: Arch Linux üzerinde Red Dead Redemption 1 ve 2 Türkçe yama kurulumu. Steam, Proton, Lutris ve Wine ayarlarını, DLL Overrides yapılandırmasını ve oyunların Türkçe çalışması için gereken adımları öğrenin.
Lang: tr
Translation: false
Status: published
Template: article


Red Dead Redemption serisini Linux'ta Türkçe oynamak mümkün. Fakat Windows için hazırlanan Türkçe yamaları Linux üzerinde kullanırken yalnızca dosyaları oyun klasörüne kopyalamak her zaman yeterli olmayabiliyor. Özellikle Proton, Wine ve DLL tabanlı mod bileşenleri devreye girdiğinde birkaç ek yapılandırma yapmak gerekiyor.

Bu rehberde Arch Linux üzerinde Red Dead Redemption 1 ve Red Dead Redemption 2 için kullandığım başlatma ve uyumluluk ayarlarını anlatıyorum. İlk oyunda Steam ve Proton, ikinci oyunda ise Lutris ve Wine kullanıyorum.

İki oyunun yapılandırması birbirinden farklı. Bu nedenle RDR1'in Steam komutunu RDR2'ye, RDR2'nin Lutris ayarlarını da RDR1'e uygulamaya çalışmayın.

## Gereksinimler ve hazırlık

İşlemlere başlamadan önce oyunların Linux üzerinde çalışır durumda olması gerekiyor.

Kullanılan yapılandırmalar:

| Oyun | Başlatıcı | Uyumluluk aracı |
|---|---|---|
| Red Dead Redemption 1 | Steam | Proton 9.04 |
| Red Dead Redemption 2 | Lutris | wine-10.8-staging-tkg-ntsync |

Ayrıca oyunlarla uyumlu Türkçe yama dosyalarına ihtiyacınız var. Yamayı indirirken hangi oyun sürümünü desteklediğini ve kurulum dosyalarının hangi klasöre kopyalanması gerektiğini kontrol edin.

!!! warning "Dikkat! Yama kurmadan önce yedek alın."
    Türkçe yamalar oyun dosyalarını değiştirebilir veya yeni DLL ve ASI dosyaları ekleyebilir. Kurulumdan önce orijinal dosyalarınızı yedekleyin. Daha önce başka bir yama kurduysanız eski yamadan kalan dosyaları temizlemeden yeni yamayı üzerine kurmayın.

Linux'ta genel Türkçe yama kurulum yöntemleri için [Linux'ta Oyunlara Türkçe Yama Nasıl Kurulur? rehberime](https://yuceltoluyag.github.io/linux-oyunlara-turkce-yama-kurulumu/){: target="_blank" rel="noopener noreferrer"} de göz atabilirsiniz.

## 1. Red Dead Redemption 1 – Steam ve Proton yapılandırması

İlk oyunu Steam üzerinden çalıştırıyorum. Kullandığım uyumluluk aracı Proton 9.04.

Türkçe yama ve ilgili DLL dosyalarının Proton tarafından doğru şekilde ele alınması için Steam'in başlatma seçeneklerine özel bir komut ekliyorum.

### Steam başlatma seçenekleri nerede?

1. Steam kütüphanesini açın.
2. Red Dead Redemption oyununa sağ tıklayın.
3. **Özellikler** seçeneğine girin.
4. **Genel** sekmesini açın.
5. **Başlatma Seçenekleri** alanına aşağıdaki komutu yapıştırın.

### Kullanılacak komut

```bash
WINEDLLOVERRIDES="dxgi=n,b;dinput8=n,b" taskset -c 0-7 %command%
```

Komutu tek satır hâlinde kullanın. Steam başlatma seçenekleri alanına yapıştırdıktan sonra özellikler penceresini kapatabilirsiniz.

### Komutun açıklaması

**WINEDLLOVERRIDES**

Wine ve Proton, Windows uygulamalarının ihtiyaç duyduğu DLL dosyalarını kendi yerleşik bileşenleriyle karşılayabilir. Ancak bazı oyun yamaları ve modlar, Windows için hazırlanmış DLL dosyalarının kullanılmasını gerektirir.

`WINEDLLOVERRIDES` değişkeni, bu DLL dosyalarının hangi sırayla kullanılacağını belirler.

Komutumuzda iki DLL için kural tanımlanıyor:

```text
dxgi=n,b
dinput8=n,b
```

Buradaki değerlerin anlamı:

- `n`: Native, yani Windows uygulamasıyla birlikte gelen DLL.
- `b`: Builtin, yani Wine'ın kendi yerleşik DLL karşılığı.
- `n,b`: Önce native DLL'yi, gerektiğinde builtin DLL'yi dene.

İki DLL için kuralların arasına noktalı virgül konuluyor. Böylece aynı ortam değişkeni içerisinde birden fazla DLL tercihi tanımlanabiliyor.

**taskset -c 0-7**

Bu bölüm oyunun işlemci çekirdekleri üzerindeki çalışma alanını sınırlar.

`taskset -c 0-7` ifadesi, oyunun 0 ile 7 arasındaki mantıksal işlemcilerde çalışmasına izin verir. Burada önemli olan nokta, bu seçeneğin doğrudan FPS artıran bir komut olmamasıdır. İşlemci çekirdekleri üzerindeki çalışma alanını sınırlar; performansa etkisi sisteme göre değişebilir.

**%command%**

Steam'in oyunu başlatmak için kullandığı asıl komutun yer tutucusudur. Başlatma seçeneklerinde özel komutların ardından oyunun normal başlatma işleminin de devam etmesini sağlar.

!!! note "Not: Komutu değiştirmeden kullanın."
    `WINEDLLOVERRIDES` içindeki noktalı virgül, virgül ve tırnak işaretleri önemlidir. Komutu kopyalarken bu karakterleri silmeyin veya birbirleriyle değiştirmeyin.

## 2. Red Dead Redemption 2 – Lutris ve Wine yapılandırması

Red Dead Redemption 2 tarafında Lutris kullanıyorum. Bu oyunda Türkçe yama ve mod bileşenleri nedeniyle Lutris'in üç farklı yapılandırma bölümü önem kazanıyor:

1. Game Options
2. System Options
3. Runner Options

Kullandığım Wine sürümü:

```text
wine-10.8-staging-tkg-ntsync
```

Lutris'te Red Dead Redemption 2 üzerine sağ tıklayıp **Configure** seçeneğini açarak ayarlara ulaşabilirsiniz.

### 2.1. Game Options – Arguments

İlk olarak **Game Options** sekmesine geçin. Buradaki **Arguments** alanına aşağıdaki parametreleri girin:

```bash
-fullscreen -cpuLoadRebalancing -ignorepipelinecache
```

Parametrelerin görevlerini birbirinden ayırmak gerekiyor. Çünkü hepsi aynı amaçla kullanılan seçenekler değil.

**`-fullscreen`**

Oyunun tam ekran modunda başlatılmasını sağlar. Red Dead Redemption 2 için belgelenmiş bir başlatma parametresidir.

**`-cpuLoadRebalancing`**

RDR2 için belgelenmiş bir başlatma parametresidir. İşlemci üzerindeki iş yükünün çekirdekler arasında yeniden dengelenmesine yardımcı olur. Bazı sistemlerde oyun sırasında yaşanan takılmaları azaltmak amacıyla kullanılır.

Bunun her işlemcide FPS artışı sağlayacağını düşünmeyin. Donanım ve sürücü yapılandırmasına göre etkisi değişebilir.

**`-ignorepipelinecache`**

Oyunun mevcut `sga_` ve `pipelineCache` dosyalarını kullanmasını engeller. Bazı sistemlerde görülen `ERR_GFX_STATE` hatasının çözümüne yardımcı olabilecek bir parametredir.

Bu seçenek genel bir performans artırma komutu değildir. Sorun yaşamayan sistemlerde gereksiz yere kullanılması önbelleğin sağladığı avantajların kaybedilmesine neden olabilir.

!!! tip "İpucu: Her parametre performans artırmaz."
    `-cpuLoadRebalancing` ve `-ignorepipelinecache` farklı sorunlara yönelik seçeneklerdir. Bunları evrensel FPS artırma komutları gibi değerlendirmeyin.

RDR2 komut satırı seçenekleri hakkında daha fazla bilgi için [PCGamingWiki Red Dead Redemption 2 teknik rehberini](https://www.pcgamingwiki.com/wiki/Red_Dead_Redemption_2){: target="_blank" rel="noopener noreferrer"} inceleyebilirsiniz.

### 2.2. System Options – Environment Variables

Lutris'in **System Options** sekmesindeki **Environment Variables** alanı, oyun başlatılırken kullanılacak ortam değişkenlerini tanımlamak için kullanılır.

Bu alanı DLL Overrides ile karıştırmamak gerekiyor. Ortam değişkenleri oyun sürecinin çalışma ortamını etkilerken DLL Overrides, Wine'ın belirli DLL dosyalarını nasıl yükleyeceğini belirler.

`PROTON_ENABLE_NVAPI` ve `PROTON_HIDE_NVIDIA_GPU` gibi değişkenler Proton'a özgü yapılandırmalardır. RDR2'yi Lutris üzerinden doğrudan Wine ile çalıştırırken bunları genel Wine ayarları gibi eklemek doğru değildir. Bu nedenle Proton'a özel değişkenleri Lutris'teki Wine yapılandırmasına taşımayın.

!!! warning "Dikkat! Donanımınıza ve uyumluluk aracınıza uygun ayarları kullanın."
    İnternette gördüğünüz ortam değişkenlerini sırf başka bir sistemde kullanılmış diye eklemeyin. İhtiyaç duyulmayan değişkenler yerine bu alanı yalnızca gerçekten gerekli seçenekler için kullanın.

### 2.3. Runner Options – DLL Overrides

RDR2 yapılandırmasının önemli bölümlerinden biri de **Runner Options → DLL Overrides** alanıdır.

Kullandığım DLL listesi:

```text
EasyHook,EasyHook64,EasyLoad64,NativeInterop,version,dinput8,ScriptHookRDR2,ModManager.Core,ModManager.NativeInterop,NLog,vulkan-1=n,b
```

Bu liste, Wine'ın ilgili DLL dosyalarını hangi öncelikle kullanacağını belirleyen override kurallarını içerir.

Özellikle şu bileşen adları dikkat çekiyor:

- `EasyHook` ve `EasyHook64`: Hook işlemleriyle ilişkili bileşenler.
- `dinput8`: DirectInput ile ilişkili DLL.
- `ScriptHookRDR2`: RDR2 modlarının çalışması için kullanılan bileşen.
- `ModManager.Core` ve `ModManager.NativeInterop`: Mod yöneticisiyle ilişkili bileşenler.
- `vulkan-1`: Vulkan grafik API'siyle ilişkili DLL.

Listenin sonundaki `=n,b` ifadesi, bu DLL grubunun native sürümünün önce denenmesini, ardından builtin sürüme geçilmesini belirtir.

**Lutris arayüzünde önemli bir ayrıntı:** Runner Options içindeki DLL Overrides bölümü, Lutris sürümüne göre DLL adı ve override değerinin ayrı satırlarda girildiği bir eşleme alanı olarak gösterilebilir. Böyle bir arayüz kullanıyorsanız listedeki DLL adlarını ayrı girdiler olarak ekleyip her birine `n,b` değerini verin. Yukarıdaki tek satır, Wine'ın `WINEDLLOVERRIDES` sözdizimindeki karşılığıdır; arayüzün beklediği biçimle karıştırmayın.

Lutris'in DLL override kuralları için [resmî Lutris kurulum belgesini](https://github.com/lutris/lutris/blob/master/docs/installers.rst){: target="_blank" rel="noopener noreferrer"} inceleyebilirsiniz.

## 3. Türkçe yama dosyalarının kurulumu

Başlatma seçenekleri ve Wine yapılandırması, yama dosyalarının kendisinin yerine geçmez. Türkçe yamayı ayrıca oyun dosyalarına uygulamanız gerekir.

### Red Dead Redemption 1

1. Steam kütüphanesinden oyunun özelliklerini açın.
2. Yüklü dosyaların bulunduğu klasöre ulaşmak için yerel dosyaları görüntüleme seçeneğini kullanın.
3. Türkçe yama arşivini geçici bir klasöre çıkartın.
4. Yama içindeki kurulum açıklamasını okuyun.
5. Yama dosyalarını, açıklamada belirtilen oyun dizinine kopyalayın.
6. Gerekli dosyaların üzerine yazma uyarısı çıkarsa bunun yama talimatlarında belirtilip belirtilmediğini kontrol edin.
7. Steam üzerinden oyunu Proton 9.04 ile başlatın.

Red Dead Redemption 1 için paylaşılan Türkçe çeviri, resmî Rockstar yerelleştirmesi değil, topluluk tarafından hazırlanmış bir çeviridir. Çeviri ve yama bilgileri için [PCGamingWiki Red Dead Redemption sayfasına](https://www.pcgamingwiki.com/wiki/Red_Dead_Redemption){: target="_blank" rel="noopener noreferrer"} bakabilirsiniz.

### Red Dead Redemption 2

RDR2 Türkçe yama kurulumunda da temel yaklaşım, yama arşivindeki dosyaları doğru oyun klasörüne yerleştirmektir.

1. Lutris üzerinden oyunun yapılandırmasını açın.
2. Game Options bölümündeki oyun çalıştırma yolunu kontrol edin.
3. Oyunun kurulu olduğu ana klasörü bulun.
4. Türkçe yama arşivini geçici bir klasöre çıkartın.
5. Yama içindeki README veya kurulum açıklamasını kontrol edin.
6. Dosyaları talimatlarda belirtilen oyun dizinine kopyalayın.
7. Lutris üzerinden oyunu başlatıp Türkçe karakterleri ve menüleri kontrol edin.

RDR2 için topluluk tarafından hazırlanmış bir örnek yama deposu: [RDR2_TR_Yama – GitHub](https://github.com/ru1ns/RDR2_TR_Yama){: target="_blank" rel="noopener noreferrer"}. Bu depodaki dosyalar arasında `ScriptHookRDR2.dll`, `dinput8.dll` ve çeviri bileşenleri bulunuyor. Depodaki kurulum açıklaması, daha önce kurulmuş başka bir yamadan kalan dosyaların temizlenmesini ve oyun dosyalarının doğrulanmasını özellikle öneriyor.

Bu örnek, kullandığınız yama paketiyle aynı olmak zorunda değil. Farklı yamaların dosya yapısı ve kurulum yöntemi değişebilir; kendi arşivinizdeki kurulum talimatlarını esas alın.

## 4. Karşılaşılabilecek sorunlar

Yama kurulumundan sonra oyun açılmıyorsa veya Türkçe karakterler düzgün görünmüyorsa bütün ayarları aynı anda değiştirmeyin. Önce yapılan son değişikliği kontrol edin.

| Sorun | Kontrol edilmesi gerekenler |
|---|---|
| Oyun hiç açılmıyor | Proton/Wine sürümünü, oyun dosyalarını ve DLL override girdilerini kontrol edin. |
| Türkçe karakterler bozuk görünüyor | Yama dosyalarının doğru kopyalandığını ve kullanılan grafik API'siyle ilgili bilinen bir sorun olup olmadığını kontrol edin. |
| Mod bileşenleri yüklenmiyor | Gerekli DLL dosyalarının oyun klasöründe bulunduğunu ve Wine override ayarlarını kontrol edin. |
| Yama sonrası oyun hata veriyor | Eski yamadan kalan dosyaları temizleyip orijinal oyun dosyalarını doğrulayın. |
| Performans veya takılma sorunu oluşuyor | `taskset` ve RDR2 başlatma parametrelerini tek tek devre dışı bırakarak karşılaştırın. |

!!! note "Not: Vulkan ve DirectX 12"
    RDR2 Türkçe yama topluluk paylaşımlarında bazı karakter sorunları için Vulkan yerine DirectX 12 denenmesi öneriliyor. Bu, her sistemde geçerli bir çözüm değildir. Grafik API'sini değiştirmeden önce mevcut ayarlarınızı not edin; sorunun kaynağını anlamak için tek değişken üzerinden ilerleyin.

Sorun giderirken oyun dosyalarını rastgele silmeyin. Özellikle DLL ve ASI dosyalarının başka modlar tarafından da kullanılıyor olabileceğini unutmayın.

## Sonuç

Arch Linux üzerinde Red Dead Redemption 1 ve Red Dead Redemption 2'yi Türkçe oynamak için yalnızca yama dosyalarını kopyalamakla yetinmemek gerekiyor. Steam, Proton, Lutris ve Wine tarafındaki yapılandırmalar da yamaların ve mod bileşenlerinin çalışmasında önemli rol oynayabiliyor.

RDR1 tarafında Steam başlatma seçeneklerine `WINEDLLOVERRIDES` ve `taskset` içeren komutu ekliyorum. RDR2 tarafında ise Lutris üzerinden `wine-10.8-staging-tkg-ntsync` sürümünü, oyun argümanlarını ve DLL Overrides ayarlarını kullanıyorum.

Burada paylaşılan komutların tamamı aynı türde bir performans ayarı değil. Bazıları DLL yükleme davranışını, bazıları işlemci çekirdeklerinin kullanımını, bazıları da oyunun grafik önbelleği davranışını etkiliyor. Bu nedenle her parametrenin ne yaptığını bilerek kullanmak önemli.

Linux'ta oyun oynamanın güzel taraflarından biri de bu: Biraz yapılandırma ve doğru uyumluluk araçlarıyla Windows oyunlarını kendi Linux sistemimizde istediğimiz dilde oynayabiliyoruz.

<script type="module" src="https://cdn.jsdelivr.net/npm/@justinribeiro/lite-youtube@1/lite-youtube.min.js"></script>

## Videolu Rehber

<lite-youtube
    videoid="VxVos-n6Iao"
    title="Red Dead Redemption 1 ve 2'de Türkçe Oynama Rehberi">
</lite-youtube>

!!! note "Rehber Videosu Görünmüyorsa"
    Türkiye Saatiyle 2 Ocak 2027 tarihinde saat 20:00'da yayınlanacaktır. Kanalımı takip ederek bildirimleri açarsanız yayınlandığında haberdar olabilirsiniz. [YouTube Kanalı](https://www.youtube.com/dolorisback?sub_confirmation=1){: target="_blank" rel="noopener noreferrer"}

## Kaynaklar

- [PCGamingWiki – Red Dead Redemption](https://www.pcgamingwiki.com/wiki/Red_Dead_Redemption){: target="_blank" rel="noopener noreferrer"}
- [PCGamingWiki – Red Dead Redemption 2](https://www.pcgamingwiki.com/wiki/Red_Dead_Redemption_2){: target="_blank" rel="noopener noreferrer"}
- [Lutris – Installer ve DLL Overrides belgeleri](https://github.com/lutris/lutris/blob/master/docs/installers.rst){: target="_blank" rel="noopener noreferrer"}
- [Lutris – Wine Runner kaynak kodu](https://github.com/lutris/lutris/blob/master/lutris/runners/wine.py){: target="_blank" rel="noopener noreferrer"}
- [RDR2_TR_Yama – GitHub](https://github.com/ru1ns/RDR2_TR_Yama){: target="_blank" rel="noopener noreferrer"}

