Title: SteamGridDB ile Steam Oyun Kapaklarını Değiştirme: Linux, Heroic ve SGDBoop
Date: 2026-12-30 00:00
Modified: 2026-12-30 00:01
Category: Oyun
Tags: SteamGridDB, SGDBoop, Linux, Arch Linux, Steam, Heroic Games Launcher, Epic Games, Oyun Özelleştirme
Slug: steamgriddb-linux-steam-sgdboop-heroic
Authors: yuceltoluyag
Summary: Steam kütüphanenizdeki oyun kapaklarını SteamGridDB ile özelleştirin. Heroic Games Launcher entegrasyonunu kullanın, Arch Linux üzerinde SGDBoop kurarak Steam oyunlarına özel Grid, Hero, Logo ve Icon görselleri ekleyin.
Lang: tr
Translation: false
Status: published
Template: article

Steam kütüphanenizde onlarca oyun varsa bir süre sonra görsel düzen de önemli hâle geliyor. Özellikle Epic Games, GOG veya başka platformlardan oynadığınız oyunları Steam'e kısayol olarak ekliyorsanız, bazı oyunların kapak görsellerinin eksik olması kütüphaneyi biraz dağınık gösterebiliyor.

Bir takipçim de SteamGridDB'nin Linux üzerinde nasıl kullanılabileceğini sormuştu. Faugus Launcher üzerine konuşurken bu konuyu da anlatacağımdan bahsetmiştim. Bu rehberde hem Heroic Games Launcher'ın kendi SteamGridDB entegrasyonunu hem de Steam tarafında kullanacağımız SGDBoop uygulamasını anlatacağım.

Benim kullanım amacım oldukça basit: Epic Games'te bulunan oyunlarımı Heroic Games Launcher üzerinden çalıştırıyorum. Ardından Steam'e harici oyun olarak ekliyorum. Ancak bu oyunların görselleri her zaman otomatik gelmiyor. Birkaç oyun için sorun olmayabilir ama kütüphane büyüdükçe aradığınızı bulmak zorlaşabiliyor.

İşte SteamGridDB tam da bu noktada devreye giriyor.

## SteamGridDB nedir?

[SteamGridDB](https://www.steamgriddb.com/){: target="_blank" rel="noopener noreferrer"}, oyun kütüphanelerini özelleştirmek için farklı boyutlarda ve türlerde görseller bulabileceğiniz bir platform. Yalnızca Steam oyunlarıyla sınırlı değil; Steam'e harici oyun olarak eklediğiniz yapımlar için de görsel bulabilirsiniz.

Sitede dört temel görsel kategorisi bulunuyor:

- **Grids:** Steam kütüphanesindeki dikey oyun kapakları.
- **Heroes:** Oyun sayfasında kullanılan geniş arka plan görselleri.
- **Logos:** Oyun görselinin üzerinde kullanılabilen şeffaf logolar.
- **Icons:** Oyunun simgesi.

Bu görsellerin kullanım alanları Steam arayüzüne göre değişiyor. Örneğin kütüphane görünümünde dikey kapak kullanırken oyun sayfasında geniş Hero görseliyle karşılaşabilirsiniz.

!!! tip "Home ile Grid aynı şey değil"
    SteamGridDB sitesindeki Home bağlantısı ana sayfaya götürür. Bir görsel türü değildir. Görsel ararken Grids, Heroes, Logos ve Icons kategorilerini kullanacağız.

## Heroic Games Launcher için API anahtarı alma

İlk olarak Heroic Games Launcher tarafına bakalım.

Heroic, SteamGridDB üzerinden oyun kapaklarını arayabilmek için kendi arayüzünde API anahtarı kullanıyor. Bu anahtar SGDBoop'un kurulumu için gerekli değil; iki yöntemi birbirine karıştırmayalım.

API anahtarını almak için [SteamGridDB API ayarları sayfasını](https://www.steamgriddb.com/profile/preferences/api){: target="_blank" rel="noopener noreferrer"} açın. SteamGridDB hesabınızla oturum açtıktan sonra yeni bir API anahtarı oluşturabilirsiniz.

Ardından Heroic Games Launcher'ı açın:

1. **Settings** bölümüne girin.
2. **Advanced** sekmesini açın.
3. SteamGridDB API Key alanına oluşturduğunuz anahtarı yapıştırın.
4. Ayarınızı kaydedin.

!!! warning "API anahtarınızı paylaşmayın"
    API anahtarı hesabınıza ait bir erişim bilgisidir. Ekran görüntülerinde, video kayıtlarında veya herkese açık paylaşımlarda anahtarınızı göstermeyin. Yanlışlıkla paylaştıysanız SteamGridDB hesabınızdan anahtarı yenileyin.

## Heroic üzerinden oyun görseli değiştirme

API anahtarını ekledikten sonra Heroic kütüphanenize dönün.

Görselini değiştirmek istediğiniz oyunu seçin ve **Edit Game** bölümünü açın. API anahtarı doğru tanımlanmamışsa Heroic burada anahtarı girmenizi isteyen bir uyarı gösterebilir.

Oyun için uygun sürümü seçtikten sonra SteamGridDB üzerinden bulunan görseller listelenir. Beğendiğiniz görseli seçerek kullanabilirsiniz.

Benim denememde Heroic arayüzünde listelenen görseller, SteamGridDB web sitesinde gördüğüm seçeneklerin tamamını göstermiyordu. Bu yüzden aradığınız görsel listede yoksa doğrudan web sitesinden arama yapmayı da deneyebilirsiniz.

Görseli seçtikten sonra Heroic tarafındaki değişiklik anında yansıyor. Ekstra bir uygulama kurmanız veya Steam'i yeniden başlatmanız gerekmiyor.

!!! tip "Heroic ve SGDBoop'u ayrı düşünün"
    Heroic'in kendi görsel seçicisi, Heroic kütüphanesindeki oyunları düzenlemek içindir. Steam'e eklediğiniz harici oyunların Steam arayüzündeki görsellerini yönetmek içinse aşağıda anlatacağım SGDBoop yöntemini kullanacağız.

## Arch Linux üzerinde SGDBoop kurulumu

Şimdi Steam tarafına geçelim.

Steam'in kendisinde de oyun görsellerini değiştirme seçenekleri bulunuyor. Bir oyuna sağ tıklayıp özelliklerine girdiğinizde görsel ve simge gibi alanları elle düzenleyebilirsiniz. Ancak çok sayıda oyununuz varsa her görseli tek tek indirip doğru yere yerleştirmek pek pratik değil.

Bu işi kolaylaştıran araçlardan biri **SGDBoop**.

SGDBoop, SteamGridDB üzerindeki görselleri doğrudan Steam kütüphanenize uygulamanızı sağlayan küçük bir yardımcı uygulama. Web sitesindeki BOOP bağlantılarına tıkladığınızda `sgdb://` protokolü üzerinden çalışıyor.

Projenin resmî deposunda Windows, Linux ve macOS desteği bulunuyor. Linux tarafında Flatpak, manuel kurulum ve Arch Linux için AUR seçenekleri mevcut.

- [SGDBoop resmî GitHub deposu](https://github.com/SteamGridDB/SGDBoop){: target="_blank" rel="noopener noreferrer"}
- [SGDBoop kurulum sayfası](https://www.steamgriddb.com/boop){: target="_blank" rel="noopener noreferrer"}

Arch Linux üzerinde AUR paketini kullanabiliriz. Benim tercih ettiğim yöntem de bu.

```bash
yay -S sgdboop
```

Kurulum sırasında AUR paketinin derleme ve kurulum adımlarını onaylayın. AUR paketleri Arch Linux'un resmî depolarından gelmez; topluluk tarafından hazırlanır. Bu nedenle özellikle yeni bir AUR paketini kurmadan önce PKGBUILD dosyasını incelemek iyi bir alışkanlıktır.

Paket sayfası: [AUR – sgdboop](https://aur.archlinux.org/packages/sgdboop){: target="_blank" rel="noopener noreferrer"}

## SGDBoop'u SteamGridDB ile etkinleştirme

Uygulamayı kurduktan sonra [SGDBoop kurulum sayfasını](https://www.steamgriddb.com/boop){: target="_blank" rel="noopener noreferrer"} açın.

Burada uygulamanın düzgün çalışıp çalışmadığını kontrol etmek için bir test düğmesi bulunuyor. Test işlemini başlatın. Tarayıcınız `sgdb://` bağlantısını hangi uygulamayla açacağını sorarsa SGDBoop'u seçin ve izin verin.

Test başarılı olduğunda artık SteamGridDB üzerindeki BOOP düğmeleri kullanılabilir hâle gelir.

Bu adım önemli. Çünkü SGDBoop, görselleri tarayıcıdan indirip sizin elle bir klasöre taşımanız için tasarlanmış bir araç değil. SteamGridDB sitesindeki özel bağlantıları yakalayarak seçtiğiniz görseli Steam'e uyguluyor.

!!! tip "Test düğmesi çalışmıyorsa"
    SGDBoop'un kurulu olduğunu kontrol edin. Ardından masaüstü ortamınızın `sgdb://` protokolünü doğru uygulamayla ilişkilendirdiğinden emin olun. Sorun devam ederse [SGDBoop GitHub Issues](https://github.com/SteamGridDB/SGDBoop/issues){: target="_blank" rel="noopener noreferrer"} sayfasındaki hata kayıtlarını inceleyebilirsiniz.

## Steam'e eklenen oyunlara görsel uygulama

Artık SteamGridDB üzerinden oyun arayabiliriz.

Örneğimde Epic Games'te bulunan bir oyunu Heroic Games Launcher üzerinden çalıştırıp Steam kütüphaneme harici oyun olarak ekledim. Steam'de bu oyun için başlangıçta herhangi bir kapak görseli bulunmuyordu.

SteamGridDB sitesinde oyunun adını aratın. Doğru oyun sayfasına girdiğinizden emin olun. Ardından kullanmak istediğiniz görsel kategorisini açın.

Görselin altında bulunan BOOP düğmesine tıklayın. SGDBoop açıldığında görseli hangi Steam oyununa uygulayacağınızı seçmeniz gerekebilir.

Burada iki seçeneğe dikkat edin:

- **Steam:** Steam üzerinden edinilmiş veya Steam kütüphanenizde normal oyun olarak bulunan yapımlar için.
- **Non-Steam:** Steam'e harici oyun olarak eklediğiniz kısayollar için.

Benim örneğim Epic Games oyunu olduğu için **Non-Steam** seçeneğini kullanıyorum.

Doğru oyunu seçtikten sonra SGDBoop görseli Steam'e uygular. Böylece görseli indirip dosya yöneticisinden elle taşımanıza gerek kalmaz.

## Grid, Hero, Logo ve Icon görselleri

SteamGridDB'de farklı görsel türleri bulunmasının sebebi, Steam arayüzünde her alanın aynı boyutta olmaması.

### Grid – Dikey oyun kapağı

Grid görselleri, Steam kütüphanesindeki oyun kartlarında gördüğümüz dikey kapaklardır. Kütüphaneyi görsel olarak düzenlemek istiyorsanız ilk bakmanız gereken kategori burası.

### Hero – Geniş oyun arka planı

Hero görselleri, oyun sayfasında kullanılan geniş yatay arka planlardır. Steam'in geniş arayüzlerinde ve Big Picture benzeri görünümlerde de bu görsellerle karşılaşabilirsiniz.

### Logo – Oyun logosu

Logo kategorisindeki görseller genellikle şeffaf arka plana sahip olur. Hero görselinin üzerine yerleştirildiğinde oyun sayfasının görünümünü tamamlar.

### Icon – Oyun simgesi

Icon, oyunun küçük simgesidir. Steam kütüphanesinde ve kısayolun kullanıldığı bazı arayüz alanlarında karşınıza çıkabilir.

!!! tip "Hangi görseli seçmeliyim?"
    Kütüphanedeki dikey kapak için Grid, oyun sayfasındaki geniş arka plan için Hero, başlık görseli için Logo ve simge için Icon kullanabilirsiniz. Hepsini değiştirmek zorunda değilsiniz; kütüphanenizin görünümünü nasıl seviyorsanız öyle düzenleyin.

## Hareketli oyun görselleri

SteamGridDB'de hareketli görseller de bulunabiliyor. Görsel ararken uygun filtreleri kullanarak bunları diğer seçeneklerden ayırabilirsiniz.

Ben hareketli görselleri her oyunda kullanmayı tercih etmiyorum. Çok sayıda oyunda animasyonlu görsel kullanacaksanız Steam arayüzünün kaynak tüketimini ve kendi sisteminizdeki performansı gözlemlemenizi öneririm.

Burada herkes için geçerli kesin bir performans sınırı vermek doğru olmaz. Görsellerin boyutu, sayısı ve Steam'in çalıştığı sistem gibi etkenler sonucu değiştirebilir.

SteamGridDB'de ayrıca yetişkinlere yönelik veya rahatsız edici içerikleri filtrelemeye yarayan seçenekler de bulunuyor. Arama sonuçlarında görmek istemediğiniz içerikleri bu filtrelerle gizleyebilirsiniz.

## Steam görselleri hemen yenilenmezse

Heroic Games Launcher'da görseli değiştirdiğimde değişiklik hemen görünmüştü. Steam tarafında ise aynı davranışı her zaman göremedim.

Benim denememde görsellerin tamamı, Steam'i tamamen kapatıp yeniden açtıktan sonra kütüphanede görünür hâle geldi.

Bu nedenle SGDBoop ile görsel uyguladıktan sonra Steam arayüzünde değişikliği göremiyorsanız önce Steam'i tamamen kapatıp yeniden başlatmayı deneyin.

Icon tarafında da bir ayrıntı var: Simge değişikliğinin görünmemesi, görselin hiç uygulanmadığı anlamına gelmeyebilir. Önce SGDBoop sürümünü ve uygulama sonucunu kontrol edin. SGDBoop 1.4.4 sürümünün yayımlanan değişiklikleri arasında simgelerin uygulanmasıyla ilgili bir düzeltme de bulunuyor.[^1]

[SGDBoop sürüm notları](https://github.com/SteamGridDB/SGDBoop/releases){: target="_blank" rel="noopener noreferrer"}

Benim videodaki denememde kısayolu yeniden gönderme yöntemi de bir çözüm olarak gösterilmişti. Ancak bunu her sistemde uygulanması gereken zorunlu bir adım olarak düşünmeyin. Önce Steam'i yeniden başlatıp uygulamanın güncel sürümünü kullandığınızdan emin olun.

## SteamGridDB görsellerini yedekleme ve geri yükleme

Gelelim bence bu rehberin önemli noktalarından birine.

Diyelim ki yüzlerce oyunun görselini değiştirdiniz. Daha sonra sisteme format atmanız veya başka bir bilgisayara geçmeniz gerekti. Bütün görselleri baştan seçmek istemezsiniz.

Steam'in Linux üzerindeki yerel kurulumunda özel oyun görselleri genellikle şu dizinde tutulur:

```text
~/.local/share/Steam/userdata/<Steam kullanıcı klasörü>/config/grid/
```

Buradaki `<Steam kullanıcı klasörü>` bölümünde Steam'in kullanıcıya ait sayısal klasörünü göreceksiniz. Bu numara her kullanıcıda aynı değildir.

Benim videodaki örneğimde kullandığım yol şuydu:

```text
/home/friday13/.local/share/Steam/userdata/228214602/config/grid/
```

Bu yalnızca benim sistemimdeki örnek yol. Kendi bilgisayarınızda aynı numarayı kullanmayın.

### Yedekleme

Aşağıdaki komut, Steam'in yerel kurulum dizinindeki `userdata` klasörünü tarar ve bulduğu hesaplara ait `config/grid` klasörlerini tarih-saat bilgisi içeren ayrı bir yedek dizinine kopyalar.

```bash
STEAM_ROOT="$HOME/.local/share/Steam"
USERDATA="$STEAM_ROOT/userdata"
BACKUP="$HOME/SteamGridDB-yedek-$(date +%Y%m%d-%H%M%S)"

if [[ ! -d "$USERDATA" ]]; then
    echo "Steam userdata dizini bulunamadı: $USERDATA"
    exit 1
fi

shopt -s nullglob
grid_dirs=( "$USERDATA"/*/config/grid )

if (( ${#grid_dirs[@]} == 0 )); then
    echo "Yedeklenecek grid klasörü bulunamadı."
    exit 1
fi

for grid_dir in "${grid_dirs[@]}"; do
    relative_path="${grid_dir#"$STEAM_ROOT"/}"
    destination="$BACKUP/$(dirname "$relative_path")"

    mkdir -p "$destination"
    cp -a "$grid_dir" "$destination/"
done

echo "Yedekleme tamamlandı:"
echo "$BACKUP"
```

Yedekleme tamamlandığında dizin yapısı kabaca şöyle olacaktır:

```text
SteamGridDB-yedek-20261227-200000/
└── userdata/
    └── <Steam kullanıcı klasörü>/
        └── config/
            └── grid/
```

Tarih ve saat bilgisi örnektir; komut çalıştığı anın tarihini kendisi kullanır.

### Geri yükleme

Format sonrası Steam'i yeniden kurduğunuzu ve yedek klasörünüzün hâlâ ana dizininizde bulunduğunu düşünelim.

Önce Steam'i tamamen kapatın. Ardından `BACKUP` değişkenini kendi yedek klasörünüzün gerçek yolu ile değiştirin.

```bash
STEAM_ROOT="$HOME/.local/share/Steam"
BACKUP="$HOME/SteamGridDB-yedek-YYYYMMDD-HHMMSS"

if [[ ! -d "$BACKUP/userdata" ]]; then
    echo "Yedek userdata dizini bulunamadı."
    exit 1
fi

while IFS= read -r -d '' grid_dir; do
    relative_path="${grid_dir#"$BACKUP"/}"
    destination="$STEAM_ROOT/$relative_path"

    mkdir -p "$(dirname "$destination")"
    cp -a "$grid_dir" "$(dirname "$destination")/"
done < <(find "$BACKUP/userdata" -type d -path '*/config/grid' -print0)

echo "Geri yükleme tamamlandı."
```

Bu işlem yedekte bulunan Grid klasörlerini Steam dizinine geri kopyalar. Aynı isimli dosyalar varsa yedekteki dosyalar hedefteki dosyaların üzerine yazılabilir; hedefte bulunan diğer dosyalar otomatik olarak silinmez.

!!! warning "Geri yüklemeden önce Steam'i kapatın"
    Steam açıkken dosyaları geri yüklemek, istemcinin kendi dosya güncellemeleriyle çakışabilir. İşleme başlamadan önce Steam'i tamamen kapatın. Ayrıca geri yükleme yapmadan önce mevcut `grid` klasörlerinizi de yedeklemek iyi bir fikirdir.

!!! note "Steam Flatpak kullanıyorsanız"
    Bu rehberde Arch Linux üzerinde yerel Steam kurulumunu esas aldım. Steam'i Flatpak üzerinden kurduysanız dizin yapısı farklı olabilir. Örneğin Flatpak kurulumunda Steam verileri `~/.var/app/com.valvesoftware.Steam/` altında tutulur.[^2]

## Sonuç

SteamGridDB, oyun kütüphanesini kişiselleştirmek isteyenler için oldukça kullanışlı bir platform. Heroic Games Launcher'ın kendi entegrasyonu sayesinde oyun kapaklarını doğrudan Heroic içerisinden değiştirebilir, SGDBoop ile de Steam kütüphanenize eklediğiniz harici oyunların görsellerini kolayca düzenleyebilirsiniz.

Benim açımdan en kullanışlı tarafı, Epic Games gibi farklı platformlardan eklediğim oyunların Steam kütüphanesinde de düzgün görünmesini sağlaması. Özellikle çok sayıda oyunu Steam üzerinden yönetiyorsanız görsel düzen gerçekten fark yaratıyor.

Bir de yedekleme konusunu unutmayın. Uzun uğraşlarla düzenlediğiniz görselleri format sonrasında yeniden hazırlamak zorunda kalmamak için `config/grid` klasörünüzü yedeklemek iyi bir fikir.

Videoda gösterdiğim adımlarla ilgili farklı bir yönteminiz veya daha pratik bir yedekleme aracınız varsa yorumlarda paylaşabilirsiniz. Ben de öğrenmiş olurum. Hatasız bash olmaz; bir komutta veya adımda gözümden kaçan bir şey varsa düzeltmekten çekinmeyin.

İzlediğiniz ve okuduğunuz için teşekkürler.
<script type="module" src="https://cdn.jsdelivr.net/npm/@justinribeiro/lite-youtube@1/lite-youtube.min.js"></script>

## Videolu Rehber
<lite-youtube
    videoid="hzWeEfmdF5w"
    title="Linux'ta Battlefield 3: Lutris, EA App, Battlelog ve PunkBuster Rehberi">
</lite-youtube>   

!!! note "Rehber Videosu Görünmüyorsa"
    Türkiye Saatiyle 30 Aralık 2026 tarihinde saat 20:00 da yayınlanacaktır. Kanalımı takip ederek bildirimleri açarsanız yayınlandığında haberdar olabilirsiniz. [YouTube Kanalı](https://www.youtube.com/dolorisback?sub_confirmation=1)
---

## Kaynaklar

- [SteamGridDB](https://www.steamgriddb.com/){: target="_blank" rel="noopener noreferrer"}
- [SteamGridDB – API anahtarı oluşturma](https://www.steamgriddb.com/profile/preferences/api){: target="_blank" rel="noopener noreferrer"}
- [SteamGridDB – SGDBoop kurulum sayfası](https://www.steamgriddb.com/boop){: target="_blank" rel="noopener noreferrer"}
- [SGDBoop – GitHub deposu ve kurulum talimatları](https://github.com/SteamGridDB/SGDBoop){: target="_blank" rel="noopener noreferrer"}
- [SGDBoop – Sürümler ve değişiklik notları](https://github.com/SteamGridDB/SGDBoop/releases){: target="_blank" rel="noopener noreferrer"}
- [Flathub – SGDBoop](https://flathub.org/en/apps/com.steamgriddb.SGDBoop){: target="_blank" rel="noopener noreferrer"}
- [Arch Linux AUR – sgdboop](https://aur.archlinux.org/packages/sgdboop){: target="_blank" rel="noopener noreferrer"}
- [Heroic Games Launcher – GitHub](https://github.com/Heroic-Games-Launcher/HeroicGamesLauncher){: target="_blank" rel="noopener noreferrer"}

[^1]: SGDBoop 1.4.4 sürüm notlarında simgelerin uygulanmamasıyla ilgili bir hata düzeltmesi bulunuyor. Bu nedenle eski sürümlerde yaşanan simge sorunlarında uygulamayı güncellemek ilk kontrol edilmesi gereken adımlardan biri.
[^2]: Flatpak uygulamalarının kullanıcı verileri genellikle `~/.var/app/<uygulama-kimliği>/` altında saklanır. Steam'in gerçek veri konumunu kurulum türünüze göre kontrol edin.