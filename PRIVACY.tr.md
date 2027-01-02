# Gizlilik

Son değişiklik: 2 Ocak 2027, Mac ve Windows için Deskfluff 1.4. Bu sayfanın [İngilizcesi](PRIVACY.md) asıl metindir; ikisi aynı şeyi söyler.

**Deskfluff interneti yalnızca iki şey için kullanır.** Günde bir kez GitHub'a yeni sürüm olup olmadığını sorar; bunu kapatabilirsin. Deskfluff Plus anahtarın varsa mağazaya anahtarın geçerli olup olmadığını sorar; o sırada ne gönderildiği "Plus satın alırsan" başlığında yazar. Microsoft Store'daki sürüm yalnız ikincisini yapar, çünkü güncellemeleri Store getirir. Hesap yok, reklam yok, takip yok. Aşağıdaki diğer her şey senin bilgisayarında olur.

Bu sayfa yerleri Mac'teki adlarıyla söyler. PC'de farklı olanlar "Windows'ta" başlığında yazar.

## Nelere bakar

- **Claude:** Deskfluff, Claude'un oturumları hakkında bilgisayarında tuttuğu dosyaları (`~/.claude/sessions`) okur: oturumun adı, klasörü, çalışıyor mu bekliyor mu. Claude çalışırken oturumun kendi kaydının (`~/.claude/projects`) sonunu da okur. Böylece en son hangi aracın kullanıldığını görür ve hayvan yazar, okur ya da arar; bir yanıt bitince de tamamlandı mı, hatayla mı kesildi, sen mi durdurdun, onu anlar. O kayıtta konuşman da bulunur. Deskfluff içindeki yazıların hiçbirini saklamaz. Bu, baştan açıktır; **Ayarlar > Yapay zekâlar** sekmesinde Claude'un yanındaki **Bağlantıyı kes** düğmesine basarsan Deskfluff bu dosyaların hiçbirini açmaz.
- **ChatGPT, Codex, Gemini (Antigravity), Grok Build uygulaması (Cursor), GitHub Copilot ve Ayarlar > Yapay zekâlar sekmesindeki diğer araçlar, onları bağlarsan:** Bir iş başladığında, bittiğinde ya da seni beklediğinde araç bunu Deskfluff'a bildirir. Gelen bilgide mesajın da bulunabilir; Deskfluff içinden yalnız klasörün adını, aracın türünü ve durumu alır.
- **Bu araçlardan hangileri bilgisayarında var:** Deskfluff, listeleyebilmek için uygulamalarının ya da ev klasöründeki klasörlerinin durup durmadığına bakar. Onlarla birlikte gelip gidebilmek ve bir dosyanın nereye gideceğini bilmek için de hangi uygulamaların açık olduğuna ve en son hangisinin kullanıldığına bakar. Bunun için içlerinde hiçbir şey açmaz. Bir aracın bağlı olup olmadığını anlamak için o aracın ayar dosyasında kendi satırlarını arar, başka hiçbir şeyini saklamaz.
- **Web sohbetleri, tarayıcı eklentisini eklersen:** Eklenti chatgpt.com, claude.ai, gemini.google.com, perplexity.ai, grok.com ya da chat.deepseek.com adresine giden bir isteğin başladığını ve bittiğini görür. İçinde ne olduğunu okumaz, sayfaya erişimi yoktur. Deskfluff'a üç şey verir: hangi site olduğu, sekme için bir numara ve çalışıyor, bitti ya da yarım kaldı bilgisi. Bu bilgi tarayıcının kendi köprüsüyle, Microsoft Store'daki sürümde ise bilgisayardan hiç çıkmayan `127.0.0.1` adresiyle doğrudan bilgisayarındaki uygulamaya gider. İnternetten hiç geçmez. Eklentinin kendisi hiçbir şey saklamaz. Öğrendikleri yalnız bunu sana göstermek ve biten yanıtları defterinde ve günlüğünde saymak için kullanılır, hiçbir zaman satılmaz ya da başkasına verilmez; gizli pencerelerde çalışmaz; verileri kullanışı, Sınırlı Kullanım koşulları dahil [Chrome Web Mağazası Kullanıcı Verileri Politikası'na](https://developer.chrome.com/docs/webstore/program-policies/limited-use) ve [Mozilla'nın Eklenti Politikaları'na](https://extensionworkshop.com/documentation/publish/add-on-policies/) uyar. Firefox'ta eklenti Mozilla'nın sitesinden gelir, Firefox güncellemelerini de oradan alır.
- **Pencerelerin yeri:** Pencerelere atlamasına izin verirsen, onu bir pencerenin üstüne bıraktığında, üzerine dosya bıraktığında ya da Sistem Ayarları'nın yanında sana yolu gösterirken Deskfluff sisteme pencerelerin nerede olduğunu sorar. İçlerinde ne olduğunu görmez, ekranı kaydetme izni de istemez.
- **Bilgisayarın başında biri var mı:** Gözleri fare imlecini izler, bunun için sisteme imlecin yerini sorar. Yeni hafta ya da bir bardak su için kendiliğinden konuşmadan önce son bir dakikada farenin ya da klavyenin kullanılıp kullanılmadığını da sorar, boş sandalyeyle konuşmasın diye. Hangi tuşlara basıldığını hiçbir zaman öğrenmez. Bunların hiçbiri saklanmaz.
- **İlk adın:** Sana selam vermek için, bilgisayardaki hesabında yazdığı gibi. Saklanmaz.
- **Ona verdiğin dosyalar:** Bir yerde dosya sürüklediğinde Deskfluff hangi dosya olduğunu değil, yalnız bir dosya olduğunu fark eder ve başını kaldırır. Üzerine bıraktığın ya da **Ayarlar > Dosyalar** sekmesinde seçtiğin dosyaları sohbet uygulaması için panoya koyar, izin verdiysen orada senin yerine ⌘V'ye basar, sistem izin verdiğinde de önceden panoda olanı geri koyar; parola yöneticisinden gelen bir parolayı geri koymaz. Açık sohbet yoksa sohbet uygulamasını açar ve dosyaları orada verir. Dosyaları kendisi açmaz ve kaydını tutmaz.

## Neleri saklar

Yalnız senin bilgisayarında; Mac'te `io.github.deskfluff` ayarlarında ve `~/Library/Application Support/Deskfluff` klasöründe:

- seçimlerin: örneğin dil, hayvan, ona verdiğin ad, boyut, kıyafet, hayvanın yanında duran eşya; bilgisayarınla birlikte başlasın mı diye bir kez sorana kadar o sorunun günü ve GitHub'da yıldız vermeni bir kez isteyebileceği gün
- en yeni sürümün numarası, en son ne zaman bakıldığı ve hangi haberlerin sana söylendiği; aynı şey iki kez söylenmesin diye
- defter ve günlük için biten işler: **oturumun ya da klasörün adı**, ne zaman olduğu, ne kadar sürdüğü ve hazine
- odak turları: gün, sayı ve dakika
- Plus için: ücretsiz günlerinin ne zaman başladığı ve en son ne zaman kullanıldığı, anahtarın, mağazanın bu bilgisayara verdiği numara ve anahtarın en son ne zaman kontrol edildiği. Bu iki yerde durur: ayarlarda ve veri klasöründeki `plus` adlı küçük dosyada
- bağlı yapay zekâların o anki durumu: araç, klasörün adı, durum, ne zaman başladığı ve en son ne zaman değiştiği, aracın oturuma verdiği numara ve bilgisayarındaki işleminin numarası. Artık gerekmediklerinde silinir.
- bağlı her yapay zekâdan en son ne zaman haber geldiği; ayarlar bağlantının çalışıp çalışmadığını gösterebilsin diye. Yalnız saat, boş bir dosyanın tarihi olarak tutulur. Bağlantıyı kesince silinir.

İşlerin adları senin hakkında bir şey söyleyebilir; defter ve günlük bu adları gösterir. Bunların resmini paylaşırken aklında olsun. Balon da gösterir; **Ayarlar > Genel** sekmesinde yalnız aracın adını söylemesini seçebilirsin.

**Haftanın resminde** iş adı yoktur: yalnız günler, sayılar, hazineler, hayvan ve ona verdiğin ad vardır. Deskfluff o sayfayı açtığında resmi bilgisayarında çizer ve hiçbir yere göndermez. Kopyala, Kaydet ve Paylaş senin seçtiğini yapar; Paylaş için bilgisayarının geçici klasörüne bir dosya konur, onu yalnız sistemin listesinden seçtiğin uygulama alır.

## Windows'ta

Bu sayfadaki her şey PC için de geçerlidir. Farklı olanlar şunlar:

- **Nerede saklar:** Hepsi tek bir klasördedir: `%LOCALAPPDATA%\Deskfluff`; ayarlar da `settings.plist` dosyasındadır. Microsoft Store'daki sürümde Windows bu klasörü uygulamanın kendi alanında tutar.
- **Ona verdiğin dosyalar:** Deskfluff sohbet uygulamasında Ctrl+V'ye basar; yalnız sen bir dosya bıraktıktan ya da seçtikten hemen sonra ve yalnız o uygulama öndeyken. Windows bunun için senden izin istemez.
- **Plus için anahtar kullanırsan:** PC'nin üreticisinin verdiği model adını ve karıştırılmış bir numarayı gönderir. Bu numara, Windows'un kurulurken kendine verdiği numaradan ve hesabının numarasından yapılır. Asılları ondan çıkarılamaz.
- **Neyi değiştirir:** Web sohbetlerini bağlarsan kayıt defterindeki bir girdi, tarayıcının Deskfluff'ı bulmasını sağlar. GitHub'dan gelen dosya kendini Başlat menüsüne ve yüklü uygulamalar listesine de ekler. Microsoft Store'daki sürüm böyle bir girdi yazmaz; web sohbetleri bağlıyken eklenti için `127.0.0.1` adresini dinler ve başka kimseye yanıt vermez.

**Microsoft Store'dan aldıysan,** Microsoft bana uygulamayla ilgili sayılar gösterir, örneğin kaç kez kurulduğu ve çöküp çökmediği, bir de insanların yazdığı yorumlar. Bunlar Deskfluff'tan değil Microsoft'tan gelir ve onlar için [Microsoft'un gizlilik bildirimi](https://privacy.microsoft.com/privacystatement) geçerlidir.

## Yeni sürüme bakmak

Deskfluff aşağı yukarı günde bir kez GitHub'a son sürümün numarasını sorar. Soru herkes için aynıdır: yalnız Deskfluff'ın sorduğunu söyler; senin, bilgisayarının, dilinin, yapay zekânın ya da sendeki sürümün hakkında hiçbir şey söylemez. Her internet bağlantısında olduğu gibi GitHub internet adresini görür. Deskfluff yanıttan yalnız sürüm numarasını ve o sürümün bir güvenlik açığını kapatıp kapatmadığını alır, karşılaştırmayı senin bilgisayarında yapar.

Daha yeni bir sürüm varsa hayvan bunu bir kez söyler; sürüm bir güvenlik açığını kapatıyorsa, sen kurana kadar üç günde bir yeniden söyler. Hiçbir şey kendiliğinden indirilmez ya da kurulmaz. Habere tıklarsan Deskfluff yeni sürümü GitHub'dan getirir, bizim anahtarımızla imzalanmış mı diye bakar ve onun yerine geçer; o zaman da seninle ilgili hiçbir şey gönderilmez. Bunu **Ayarlar > Hakkında > Yeni sürümleri haber versin** satırından kapatabilirsin; o zaman Deskfluff sormaz. Microsoft Store'daki sürüm hiç sormaz.

## Plus satın alırsan

Anahtarı tarayıcında, satıcı olarak ödemeyi de alan [Polar'dan](https://polar.sh) satın alırsın. Oraya yazdıkların [Polar'ın gizlilik politikası](https://polar.sh/legal/privacy-policy) altında Polar'a gider. Deskfluff'ı yapan kişi orada siparişi adın, e-posta adresin ve ülkenle birlikte görür, kart numaranı görmez. Anahtarı kullandıktan sonra bilgisayarlarının modelini ve karıştırılmış numarasını, anahtarın ne zaman kontrol edildiğini de görür. Bunlara yalnız sen benden yardım istediğinde bakarım. Polar, ABD'de bir şirkettir.

Deskfluff'ın kendisi bundan sonra Polar'a yalnız şunları gönderir:

- anahtarı yazdığında: anahtar, bilgisayarının modeli (örneğin `Mac16,12`) ve karıştırılmış bir numara; Mac'te bu, donanım numarasından ve oradaki hesap numarandan yapılır. Numara anahtarı bu bilgisayara bağlar; aslı ondan çıkarılamaz. Mağaza bilgisayarı tanısın diye bu bilgisayar için hep aynı kalır
- aşağı yukarı günde bir kez, arka planda ve sana bir şey sormadan: anahtar, karıştırılmış numara ve mağazanın o bilgisayara verdiği numara
- anahtarı bir bilgisayardan kaldırdığında: anahtar ve mağazanın o bilgisayara verdiği numara

Her internet bağlantısında olduğu gibi Polar da internet adresini görür. Adın, işlerin, dosyaların ve hangi yapay zekâyı kullandığın gönderilmez. İnternet olmadan Plus 30 gün açık kalır.

## Neyi değiştirir

Yalnız evet dediğin şeyleri: bir yapay zekâ aracının ayar dosyasında birkaç satır, yanında da dosyanın önceki hâlinin bir kopyası, ya da o araç için kendine ait küçük bir dosya (Deskfluff sana sorarken dosyanın adını söyler); tarayıcının Deskfluff'la konuşmasını sağlayan küçük bir dosya; ve Deskfluff'ı bilgisayarınla birlikte başlatan girdi. Her biri ayarlardan kapatılabilir. Bir aracın bağlantısını kestiğinde kopya da gider, çünkü içinde senin anahtarların olabilir. Yalnız araç bu arada dosyasını değiştirdiyse kopya orada kalır; adı `.deskfluff-backup` ile biter, onu silebilirsin.

## Ne kadar saklanır, verdiğin izni nasıl geri alırsın

Deskfluff'ın sakladıkları sen silene kadar bilgisayarında kalır; yalnız yapay zekâların o anki durumu ve günlükte 60 haftadan eski günler kendiliğinden gider. İstediğin zaman yukarıda yazan yerlerde bakabilir ve silebilirsin. Deskfluff kimseye kopya vermez, ama bilgisayardaki hesabını kullanabilen kişi de okuyabilir. Gönderdiği az şey şifreli bağlantıyla gider.

Verdiğin her izni ayarlardan geri alabilirsin:

- **Bir yapay zekâ aracı ya da web sohbetleri:** **Yapay zekâlar** sekmesinde **Bağlantıyı kes** düğmesine bas. Bundan sonra Deskfluff'a hiçbir şey söylemez. Oradaki son satır hepsini birden geri alır.
- **Yeni sürüme bakmak:** **Hakkında** sekmesinden kapat. Bundan sonra Deskfluff GitHub'a sormaz.
- **Anahtarın:** **Deskfluff Plus** sayfasında **Bu Mac'ten kaldır** ya da **Bu bilgisayardan kaldır** düğmesine bas. Bundan sonra Deskfluff mağazaya sormaz.

Bilgisayarındaki Claude'un bağlanması gerekmez: Deskfluff çalıştığı sürece dosyalarına bakar; Claude'un yanındaki **Bağlantıyı kes** düğmesine basana ya da Deskfluff'tan çıkana kadar.

## Her şeyi silmek

Adımlar [README](README.md#questions) sayfasında, "How do I remove Deskfluff?" sorusunun altında yazar (İngilizce).

## E-posta yazarsan

[deskfluff.app@gmail.com](mailto:deskfluff.app@gmail.com) bir Gmail adresidir. Oraya gönderdiklerin yalnız sana yanıt vermek için kullanılır ve son yanıttan bir yıl sonra, istersen daha önce silinir.

## Kim sorumlu, neye dayanıyor, hakların neler

Deskfluff'ı Türkiye'de tek bir kişi yapıyor, demirbase: [deskfluff.app@gmail.com](mailto:deskfluff.app@gmail.com). Bilgisayarında kalanları ben dahil kimse almaz. Bana ulaşanlar şunlar:

- **Siparişin ve anahtarın,** satın aldığını sana verebilmek için kullanılır. Anahtar çalıştığı sürece, sonra da yasanın siparişlerin saklanmasını istediği süre boyunca tutulur.
- **E-postaların,** sen sorduğun için, sana yanıt vermekte kullanılır.
- **Yeni sürüme bakmak,** düzeltmelerden haberin olsun diye vardır. Kapatabilirsin.

Senin hakkında bende ne olduğunu sorabilir; düzeltilmesini, silinmesini, sınırlanmasını ya da sana verilmesini isteyebilir, buna itiraz edebilirsin. Yukarıdaki adrese yaz; 30 gün içinde yanıt alırsın ve ücretsizdir. Ülkendeki veri koruma kurumuna da şikâyet edebilirsin. Türkiye'de bu, Kişisel Verileri Koruma Kurumu'dur (KVKK).

Deskfluff, yapay zekâ araçlarıyla çalışan insanlar için yapıldı, 13 yaşından küçük çocuklar için değil.

## Web sitesi

Deskfluff'ın web sitesi çerez koymaz, kimseyi saymaz ve başkalarından bir şey yüklemez. GitHub Pages'te durur; GitHub güvenlik için ziyaretçilerin internet adreslerini not eder.

## Diğerleri

Deskfluff'ı GitHub'dan ya da Microsoft Store'dan indirirsin; sorular GitHub'da sorulur. Bunun için [GitHub'ın kendi gizlilik bildirimi](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) geçerlidir.

Sonraki bir sürüm başka bir şey gönderecek olursa, bu sayfa bunu o sürüm çıkmadan önce söyler; nelerin yeni olduğu da sürümün notlarında yazar.
