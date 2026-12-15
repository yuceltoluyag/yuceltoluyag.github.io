Title: GitHub Actions Workflow'larını Yerelde Test Etmek: act ile Adım Adım Rehber
Date: 2026-05-08 22:45
Modified: 2026-12-15 22:45
Category: Geliştirme Araçları
Tags: github actions, act, docker, devops, git
Slug: github-actions-yerelde-test-etme-act
Authors: yuceltoluyag
Summary: GitHub Actions workflow'larınızı her değişiklikte commit ve push yapmadan test edin. act ile Docker üzerinde yerel GitHub Actions çalıştırmayı, runner seçimini, secrets yönetimini ve gerçek bir Pelican projesi üzerinden uygulamayı öğrenin.
Image: images/github-actions-yerelde-test-etme-act-lg.webp
Lang: tr
Translation: false
toot: https://mastodon.social/@yuceltoluyag/116592318710524886
bluesky: https://bsky.app/profile/did:plc:lu4xdq66ovwpakyavsmdvqbc/post/3mm3giuby3s2v
Status: published


Bir GitHub Actions workflow'u hazırlarken veya mevcut bir YAML dosyasında değişiklik yaparken her seferinde commit atıp GitHub'ın sonucu göstermesini beklemek zorunda mıyız?

Bazen gerçekten öyleymiş gibi hissediyoruz. Küçük bir YAML hatası, yanlış yazılmış bir komut veya eksik bir bağımlılık yüzünden workflow başarısız oluyor. Sonra yeni bir commit, tekrar push, yeniden bekleme... Derken Git geçmişi de bir anda `test`, `test-2`, `fix-workflow`, `please-work` gibi mesajlarla dolmaya başlıyor.

Oysa bu döngüyü azaltmanın bir yolu var: **[nektos/act](https://github.com/nektos/act){: target="_blank" rel="noopener noreferrer"}**.

`act`, GitHub Actions workflow'larını yerel bilgisayarımızda çalıştırmamızı sağlayan açık kaynaklı bir araç. Docker üzerinden runner konteynerleri oluşturuyor ve workflow adımlarını bu ortamda yürütüyor. Böylece her küçük değişiklikte GitHub'a göndermeden önce önemli bir test yapabiliyoruz.

Bu rehberde `act` kurulumundan runner seçimine, secrets kullanımından belirli bir job'u çalıştırmaya kadar temel konuları ele alacağız. Son bölümde ise kendi Pelican tabanlı blogumun GitHub Pages workflow'unu Arch Linux üzerinde nasıl test ettiğimi göstereceğim.

## `act` nedir, nasıl çalışır?

`act`, `.github/workflows` dizinindeki GitHub Actions YAML dosyalarını okuyarak çalıştırılacak workflow ve job'ları belirler. Ardından Docker API üzerinden gerekli konteynerleri hazırlar ve ilgili adımları yürütür.

Buradaki önemli ayrıntı şu: `act`, GitHub Actions'ın kullandığı ortamı birebir bilgisayarımıza kopyalamaz. GitHub-hosted runner'lar sanal makineler üzerinde çalışırken `act` çoğunlukla Docker konteynerlerinden yararlanır.

Yani amaç, GitHub'ın bütün altyapısını yerelde yeniden oluşturmak değil; workflow'ların önemli bir bölümünü hızlıca deneyebilmek ve hataları daha erken yakalamaktır.

Örneğin bir workflow içerisinde:

- Python veya Node.js kurulumu,
- Bağımlılıkların yüklenmesi,
- Test komutlarının çalıştırılması,
- Projenin derlenmesi,
- Dosya ve yapılandırma kontrolleri

gibi adımlar varsa bunları GitHub'a push yapmadan önce yerelde deneyebilirsiniz.

## Başlamadan önce: Docker gerekiyor

`act` kullanabilmek için Linux üzerinde Docker Engine gerekir. Yalnızca Docker komut satırı aracının kurulu olması yeterli değildir; çalışan bir Docker daemon'a da erişebilmeniz gerekir.

Arch Linux üzerinde Docker kurulumunu henüz yapmadıysanız [Arch Linux Docker Kurulumu](/arch-linux-docker-kurulumu/) rehberime göz atabilirsiniz.

Docker'ın çalışıp çalışmadığını şu komutla kontrol edin:

```bash
docker info
```

Komut Docker sunucusuna ait bilgileri de gösteriyorsa bağlantı kurulmuş demektir. Yalnızca istemci bilgileri görüntüleniyor veya daemon bağlantısı hatası alıyorsanız önce Docker servisinin ve erişim izinlerinin durumunu kontrol etmelisiniz.

!!! warning "Dikkat! Docker soketi ve kullanıcı izinleri"
    Docker daemon soketine erişim yetkisi, çoğu kurulumda oldukça geniş ayrıcalıklar sağlayabilir. Kullanıcıyı doğrudan `docker` grubuna eklemek bu nedenle sıradan bir izin düzenlemesi gibi değerlendirilmemelidir. Önce Docker'ın gerçekten çalıştığını, doğru Docker context'inin seçildiğini ve kullanılan soketin erişilebilir olduğunu kontrol edin.

## act kurulumu

Kurulum yöntemi kullandığınız işletim sistemine göre değişiyor. Arch Linux kullanıyorsanız `act`, resmi depolarda bulunuyor.

### Arch Linux

```bash
sudo pacman -S act
```

Kurulumdan sonra sürümü kontrol edebilirsiniz:

```bash
act --version
```

Benim kurulumumda paket yöneticisi üzerinden gelen sürüm `0.2.99` idi.

### macOS ve Windows

macOS tarafında Homebrew, Windows tarafında ise WinGet ve Chocolatey gibi paket yöneticileri kullanılabiliyor. Güncel kurulum seçenekleri için [act resmî kurulum dokümantasyonunu](https://nektosact.com/installation/index.html){: target="_blank" rel="noopener noreferrer"} kontrol edebilirsiniz.

## İlk çalıştırma: `act` ile tanışalım

Kurulum tamamlandıktan ve Docker bağlantısı doğrulandıktan sonra projenizin kök dizinine geçin:

```bash
cd /projenizin/dizini
```

Ardından:

```bash
act
```

Herhangi bir event belirtmezseniz `act`, varsayılan olarak `push` event'ini çalıştırır. Yani bu event'e bağlı workflow'ları ve uygun job'ları yürütmeye çalışır.

İlk çalıştırmada kullanacağınız runner imajını seçmeniz istenir. Bu seçim önemlidir; çünkü imajın içerdiği araçlar, boyutu ve hazırlık süresi çalışma deneyimini doğrudan etkiler.

### Runner imajları: Large, Medium ve Micro

`act`, GitHub-hosted runner etiketleri için farklı Docker imajı seçenekleri sunar. Genel olarak üç boyutla karşılaşırsınız:

| Seçenek | İmaj | Kullanım amacı |
|---|---|---|
| Micro | `node:16-buster-slim` | Çok temel ve sınırlı işler |
| Medium | `catthehacker/ubuntu:act-latest` | Günlük workflow testleri |
| Large | `catthehacker/ubuntu:full-latest` | Daha kapsamlı araç ve bağımlılık ihtiyacı olan işler |

Bu imajların içerikleri ve boyutları zamanla değişebilir. Dolayısıyla internette karşılaşabileceğiniz sabit indirme veya disk alanı rakamlarını kesin değerler olarak kabul etmeyin.

**Micro**, oldukça sınırlı bir imajdır. Workflow'unuzun ihtiyaç duyduğu araçları kendiniz kurmanız gerekebilir.

**Medium**, günlük kullanım için daha dengeli bir seçenektir. Ancak GitHub-hosted runner'da bulunan bütün araçların bu imajda da hazır olacağını varsaymayın.

**Large** ise daha kapsamlı bir ortam sunar. Bunun karşılığında daha fazla disk alanı ve indirme süresi gerektirebilir.

Benim önerim, önce Medium ile başlamak. Workflow'unuz eksik bir sistem aracına veya özel bir bağımlılığa ihtiyaç duyuyorsa imaj seçimini ve kurulum adımlarını buna göre değiştirebilirsiniz.

### Runner imajını komut satırından seçmek

İmaj seçimini her çalıştırmada yapmak istemiyorsanız `-P` parametresini kullanabilirsiniz:

```bash
act -P ubuntu-latest=catthehacker/ubuntu:act-latest
```

Burada `ubuntu-latest`, workflow dosyanızdaki `runs-on` değeridir. Sağ tarafındaki değer ise bu platform için kullanılacak Docker imajını belirtir.

Kullandığınız workflow farklı runner etiketleri içeriyorsa her platform için uygun imajı ayrıca tanımlamanız gerekebilir.

## Workflow ve job seçimi

Büyük projelerde birden fazla workflow ve job bulunabilir. Her seferinde hepsini çalıştırmak hem gereksiz zaman kaybına hem de daha fazla kaynak tüketimine neden olabilir.

`act`, belirli event, workflow veya job seçerek çalıştırma imkânı sunuyor.

### Workflow listesini görüntülemek

Önce projenizdeki workflow'ları ve job kimliklerini görmek için:

```bash
act --list
```

Kısa biçimi:

```bash
act -l
```

Bu komut, workflow dosyalarını ve bunların hangi event'lerle tetiklendiğini görmenizi sağlar.

### Belirli bir event çalıştırmak

Örneğin yalnızca `push` event'ine bağlı workflow'ları çalıştırmak için:

```bash
act push
```

Pull request event'ini test etmek için:

```bash
act pull_request
```

Manuel tetiklenen workflow'lar için:

```bash
act workflow_dispatch
```

`act`, event türünü kullanarak hangi workflow'ların çalıştırılacağını belirler.

### Belirli bir workflow dosyasını çalıştırmak

Projenizde birden fazla workflow varsa `-W` parametresiyle doğrudan dosya seçebilirsiniz:

```bash
act push -W .github/workflows/build.yml
```

Böylece diğer workflow dosyalarını çalıştırmadan yalnızca belirttiğiniz dosya üzerinde test yapabilirsiniz.

### Belirli bir job çalıştırmak

Bazen workflow'un tamamını değil, yalnızca tek bir job'u denemek istersiniz.

Örneğin job kimliği `build` ise:

```bash
act -j build
```

Buradaki `build`, YAML dosyasındaki `jobs` bölümünün altında tanımlanan job kimliğidir. `name` alanında görünen açıklayıcı başlıkla karıştırmayın.

İsterseniz workflow ve job seçimlerini birlikte kullanabilirsiniz:

```bash
act workflow_dispatch \
  -W .github/workflows/pelican.yml \
  -j deploy
```

Bu komut yalnızca belirtilen workflow dosyasındaki `deploy` job'unu manuel tetikleme event'i üzerinden çalıştırır.

## Secrets ve değişkenleri yerelde kullanmak

GitHub Actions içerisinde API anahtarları, erişim token'ları veya parola gibi hassas bilgiler kullanıyorsanız bunlar genellikle GitHub Secrets üzerinden sağlanır.

Yerel bilgisayarınızda çalıştırdığınız `act`, GitHub hesabınızdaki Secrets değerlerini kendiliğinden alamaz. İhtiyaç duyduğu değerleri yerel olarak sağlamanız gerekir.

### `.secrets` dosyası oluşturmak

Projenizin kök dizininde `.secrets` adında bir dosya oluşturabilirsiniz:

```env
MY_TOKEN=example-test-token
API_KEY=example-api-key
```

Ardından:

```bash
act --secret-file .secrets
```

Bu dosya, GitHub Actions içerisindeki `${{ secrets.MY_TOKEN }}` gibi ifadelerin yerel testte karşılık bulmasını sağlar.

Ancak burada önemli bir güvenlik ayrıntısı var: Yerel test için mümkünse gerçek üretim anahtarları yerine sahte veya kısıtlı test değerleri kullanın.

`.secrets` dosyasını Git deposuna göndermemek için `.gitignore` içerisine ekleyin:

```gitignore
.secrets
```

!!! warning "Dikkat! Secrets dosyasını Git'e göndermeyin"
    `.secrets` dosyası hassas bilgiler içerebilir. Dosyanın `.gitignore` içerisinde bulunması ve yanlışlıkla commit edilmediğinin kontrol edilmesi gerekir. Gerçek bir anahtarın yanlışlıkla depoya gönderilmesi durumunda yalnızca dosyayı silmek yeterli değildir; ilgili anahtarı iptal edip yenilemeniz gerekir.

### Komut satırından secret vermek

Tek bir değer için `-s` parametresini de kullanabilirsiniz:

```bash
act -s MY_TOKEN=example-test-token
```

Bir ortam değişkeninin değerini kullanmak veya terminal üzerinden güvenli giriş yapmak için de `act -s MY_TOKEN` biçimini tercih edebilirsiniz.

Hassas değerleri doğrudan komut satırına yazmak shell geçmişine kaydedilebilir. Bu nedenle gerçek secret değerlerini komut satırında açık biçimde kullanmaktan kaçının.

### Repository değişkenleri

GitHub Actions içerisinde `${{ vars.MY_VARIABLE }}` biçiminde kullanılan repository değişkenlerini yerelde sağlamak için `--var` veya `--var-file` seçenekleri kullanılabilir:

```bash
act --var MY_VARIABLE=example-value
```

Bir dosyadan yüklemek için:

```bash
act --var-file .vars
```

Bu dosyanın biçimi `.env` benzeri anahtar-değer yapısındadır.

## `.actrc` ile varsayılan ayarları belirlemek

Her seferinde uzun komutlar yazmak istemiyorsanız `act` ayarlarını `.actrc` dosyasında tutabilirsiniz.

Linux üzerinde kullanıcı seviyesindeki yapılandırma dosyası:

```text
~/.actrc
```

Örneğin:

```text
-P ubuntu-latest=catthehacker/ubuntu:act-latest
```

Bundan sonra `act` komutunu çalıştırdığınızda bu runner imajı varsayılan olarak kullanılabilir.

`.actrc` dosyasında her seçenek ayrı bir satırda bulunur. Komut satırında verdiğiniz seçenekler de yapılandırma dosyasındaki varsayılanların üzerine eklenebilir.

!!! warning "Proje içindeki .actrc dosyalarına dikkat"
    Proje kökündeki `.actrc`, güvenilmeyen bir depodan geldiğinde hassas kaynaklara erişebilecek seçenekler içerebilir. Güncel `act` sürümlerinde proje yapılandırmasındaki riskli seçeneklerin uygulanması için ayrıca `--trust-project-actrc` onayı gerekir. Tanımadığınız bir projenin `.actrc` dosyasını incelemeden güvenilir kabul etmeyin.

## Hata ayıklama: Workflow neden başarısız oluyor?

`act` çalıştırıldığında bir adım başarısız olursa önce hangi job ve step üzerinde durduğunu belirleyin. Çıktıdaki hata mesajı çoğu zaman sorunun nerede olduğunu gösterir.

Daha ayrıntılı çıktı almak için `-v` parametresini kullanabilirsiniz:

```bash
act -v
```

Yalnızca workflow yapısını doğrulamak ve konteynerleri başlatmadan kontrol yapmak istiyorsanız:

```bash
act --validate
```

veya:

```bash
act -n
```

`--validate`, workflow dosyalarının doğrulanmasına yönelik kontrolü; `-n` ise dry-run modunu ifade eder. Bunlar gerçek job adımlarının başarıyla çalıştığını kanıtlamaz.

### Docker bağlantısı kurulamıyorsa

Aşağıdaki gibi bir hata alırsanız:

```text
Couldn't get a valid docker connection
```

önce Docker daemon bağlantısını kontrol edin:

```bash
docker info
```

Docker context bilgisini görmek için:

```bash
docker context show
```

Docker Engine çalışmıyorsa servis durumunu inceleyin. Docker servisinin çalışıyor olması tek başına yeterli değildir; kullandığınız kullanıcının doğru Docker soketine erişebilmesi gerekir.

`DOCKER_HOST` gibi ortam değişkenleri veya farklı Docker context'leri de bağlantının nereye yönlendirildiğini etkileyebilir.

Sorunu çözmeden rastgele izin değişiklikleri yapmak yerine önce hangi Docker daemon'ına bağlanmaya çalıştığınızı belirleyin.

## Gerçek bir proje üzerinde test: Pelican blogumu `act` ile çalıştırmak

Teorik örnekler güzel ama bir aracın gerçek değerini kendi projemizde denediğimizde anlıyoruz.

Ben de Arch Linux üzerinde çalışan Pelican tabanlı blogumun GitHub Actions workflow'unu `act` ile test ettim.

Projemdeki ilgili workflow dosyası:

```text
.github/workflows/pelican.yml
```

Bu workflow'un görevi, Python ortamını hazırlamak, bağımlılıkları kurmak, gerekli dil paketlerini yüklemek ve Pelican ile siteyi derlemek. Son aşamada ise GitHub Pages için artifact hazırlayıp siteyi yayımlamak.

Önce `act` tarafından görülen workflow listesini kontrol ettim:

```bash
act --list
```

Ardından yalnızca `pelican.yml` dosyasındaki `deploy` job'unu çalıştırdım.

### Kullandığım komut

```bash
act workflow_dispatch \
  -W .github/workflows/pelican.yml \
  -j deploy \
  -P ubuntu-latest=catthehacker/ubuntu:act-latest
```

Komuttaki parametrelerin görevleri:

- `workflow_dispatch`: Manuel tetikleme event'ini seçer.
- `-W .github/workflows/pelican.yml`: Çalıştırılacak workflow dosyasını belirtir.
- `-j deploy`: Yalnızca `deploy` job'unu çalıştırır.
- `-P ubuntu-latest=...`: GitHub'ın `ubuntu-latest` runner etiketi yerine kullanılacak Docker imajını belirler.

Ben burada Medium sınıfındaki `catthehacker/ubuntu:act-latest` imajını kullandım.

### Workflow hangi adımlardan geçti?

Yerel test sırasında aşağıdaki adımlar başarıyla tamamlandı:

1. **Checkout:** Proje dosyaları çalışma ortamına aktarıldı.
2. **Setup Python:** Python 3.12 ortamı hazırlandı.
3. **Install dependencies:** `requirements.txt` içerisindeki Python bağımlılıkları kuruldu.
4. **Install language packs:** Türkçe ve İngilizce dil paketleri yüklendi.
5. **Inject Turkish language files:** Docutils için Türkçe dil dosyaları ilgili Python paket dizinine kopyalandı.
6. **Build site:** Pelican ile Türkçe ve İngilizce site çıktıları oluşturuldu.

Özellikle son adım önemliydi. Çünkü yalnızca YAML dosyasının okunabildiğini değil, gerçek içeriklerin de derleme sürecinden geçtiğini görmek istiyordum.

### Derleme sonucu

Test çıktısında Pelican şu içerikleri işledi:

| Dil | Makale | Taslak | Sayfa |
|---|---:|---:|---:|
| Türkçe | 126 | 0 | 4 |
| İngilizce | 125 | 1 | 4 |

Bunlar yerel test sırasında terminalde gördüğüm gerçek derleme sonuçlarıdır.

İşin sonunda `act` şu mesajı verdi:

```text
Job succeeded
```

Yani checkout, Python kurulumu, bağımlılıklar, dil paketleri ve Pelican derlemesi yerel ortamda başarıyla tamamlandı.

### GitHub Pages dağıtımını neden atladım?

Burada küçük ama önemli bir ayrıntı var.

Workflow'un son iki adımı GitHub Pages için artifact yükleme ve dağıtım işlemlerini gerçekleştiriyor:

```yaml
- name: Upload Pages artifact
  uses: actions/upload-pages-artifact@v5
  with:
    path: output
    include-hidden-files: true

- name: Deploy to GitHub Pages
  id: deployment
  uses: actions/deploy-pages@v5
```

Bu adımlar GitHub'ın kendi çalışma ortamına ve OIDC yetkilendirme mekanizmasına ihtiyaç duyuyor. `act` yerel çalıştırmada GitHub'ın OIDC token hizmetini sağlamadığı için dağıtım adımı `ACTIONS_ID_TOKEN_REQUEST_URL` hatasıyla başarısız olabiliyor.

Benim çözümüm, bu iki adımı yerel test sırasında atlamak oldu.

`act`, yerel çalıştırma sırasında `ACT` ortam değişkenini sağlıyor. Bu değişkeni kullanarak workflow adımlarına koşul ekleyebiliyoruz:

```yaml
- name: Upload Pages artifact
  if: ${{ !env.ACT }}
  uses: actions/upload-pages-artifact@v5
  with:
    path: output
    include-hidden-files: true

- name: Deploy to GitHub Pages
  if: ${{ !env.ACT }}
  id: deployment
  uses: actions/deploy-pages@v5
```

Böylece `act` çalışırken bu iki adım atlanıyor; GitHub Actions üzerinde gerçek bir workflow çalıştırıldığında ise `ACT` değişkeni bulunmadığından normal dağıtım akışı devam ediyor.

!!! note "Yerel test ile gerçek dağıtım aynı şey değil"
    Bu testte Pelican derlemesini ve workflow'un hazırlık adımlarını doğruladım. GitHub Pages artifact yükleme, OIDC yetkilendirmesi ve canlı dağıtım işlemlerini yerelde test etmedim. `act` testinin başarılı olması, GitHub üzerindeki dağıtımın da kesinlikle başarılı olacağı anlamına gelmez.

Bu deneyimin bana gösterdiği şey şu: `act`, özellikle derleme, bağımlılık kurulumu ve test gibi adımları GitHub'a göndermeden önce kontrol etmek için oldukça kullanışlı. Ancak GitHub'a özgü servisler ve izinler devreye girdiğinde gerçek ortamda ayrıca doğrulama yapmak gerekiyor.

## act ile GitHub Actions arasındaki farklar

`act` ve GitHub Actions aynı workflow dosyalarını temel alsa da çalışma ortamları ve sundukları imkânlar birebir aynı değil.

| Özellik | act | GitHub Actions |
|---|---|---|
| Çalışma ortamı | Genellikle Docker konteynerleri | GitHub-hosted veya self-hosted runner |
| Geri bildirim | Yerel terminal çıktısı | GitHub Actions arayüzü |
| Commit/push ihtiyacı | Yerel test için gerekmez | Workflow'un tetiklenmesine göre gerekir |
| Kaynak kullanımı | Yerel bilgisayarın kaynakları | Runner kaynakları |
| GitHub servisleri | Bazı özellikler sınırlı veya farklı olabilir | GitHub platformuyla bütünleşik |
| OIDC ve dağıtım | GitHub ortamındaki token hizmeti yerelde bulunmaz | Uygun izinlerle desteklenir |

Bu tabloya bakarak `act` için yüzde üzerinden bir doğruluk oranı vermek doğru olmaz. Çünkü uyumluluk, workflow'un kullandığı action'lara, servis konteynerlerine, izinlere ve runner ortamına bağlıdır.

`act` bir GitHub Actions alternatifi değil; geliştirme sırasında geri bildirim süresini kısaltan tamamlayıcı bir araçtır.

## Sonuç: Her küçük değişiklik için commit atmak zorunda değilsiniz

GitHub Actions kullanırken her değişiklikten sonra commit ve push yapmak zorunda kalmak geliştirme sürecini gereksiz yere uzatabiliyor.

`act` sayesinde workflow'ların önemli bir bölümünü yerel Docker ortamında çalıştırabilir, eksik bağımlılıkları veya komut hatalarını GitHub'a göndermeden önce fark edebilirsiniz.

Benim Pelican blogum üzerindeki denememde de Python kurulumu, bağımlılıkların yüklenmesi, dil paketleri ve site derlemesi başarıyla tamamlandı. GitHub Pages dağıtımını ise OIDC gereksinimi nedeniyle yerel testin dışında tuttum.

Kısacası `act`, GitHub Actions geliştirirken elinizin altında bulunması gereken kullanışlı araçlardan biri. Yalnızca yerel testin sınırlarını bilmek ve GitHub'a özgü adımları gerçek ortamda doğrulamayı unutmamak gerekiyor.

## İlgili yazılar

- [GitHub Commit Atma Rehberi](/github-commit-atma-rehberi/)
- [Arch Linux Docker Kurulumu](/arch-linux-docker-kurulumu/)
- [Git SSH Key Oluşturma](/git-ssh-key-olusturma/)

## Kaynaklar

- [nektos/act GitHub deposu](https://github.com/nektos/act){: target="_blank" rel="noopener noreferrer"}
- [act resmî kurulum dokümantasyonu](https://nektosact.com/installation/index.html){: target="_blank" rel="noopener noreferrer"}
- [act kullanım rehberi](https://nektosact.com/usage/index.html){: target="_blank" rel="noopener noreferrer"}
- [act runner imajları dokümantasyonu](https://nektosact.com/usage/runners.html){: target="_blank" rel="noopener noreferrer"}
- [catthehacker Docker imajları](https://github.com/catthehacker/docker_images){: target="_blank" rel="noopener noreferrer"}

[^1]: `act`, nektos tarafından geliştirilen açık kaynaklı bir GitHub Actions yerel çalıştırma aracıdır. Projenin kaynak koduna [GitHub üzerinden](https://github.com/nektos/act){: target="_blank" rel="noopener noreferrer"} ulaşabilirsiniz.


