# Jüpiter Efsaneleri / Jüpiter Chronicles — Evren Tasarım Dokümanı

> [!NOTE]
> Bu doküman, Jüpiter'in yaşanabilir bir dev gezegen olarak kurgulandığı ana konsepti, bilinen fantezi evrenlerinin enlem bazlı haritalandırmasını ve özgün ana hikâyenin geçeceği **Devler Diyarı** kıtasını tek bir kaynakta toplar.

---

## 1. Temel Konsept

- **Proje Adı (Geçici):** Jüpiter Efsaneleri / *Jüpiter Chronicles*
- **İlham Kaynağı:** Jüpiter gezegeni
- **Dünya Tasarımı:** Jüpiter, devasa yüzey alanına ve çok sayıda uyduya sahip yaşanabilir bir gezegen olarak tasarlanır. Muazzam ölçeği sayesinde farklı fantezi evrenleri aynı gezegen üzerinde, birbirinden geniş okyanuslar ve coğrafi engellerle ayrılmış hâlde bir arada var olabilir.

---

## 2. Fiziksel ve Kozmolojik Özellikler

| Özellik | Tasarım Kararı | Evrene Etkisi |
| :--- | :--- | :--- |
| **Yerçekimi** | Dünya ile benzer | İnsanlar ve fantastik ırklar alışıldık fiziksel koşullarda yaşar. |
| **Atmosfer** | Dünya benzeri, yaşanabilir | Kıtalar arası ölçek nedeniyle yerel fırtına sistemleri ve karanlık/değişken hava kuşakları barındırır. |
| **Mevsimler** | Dünya benzeri eksen eğikliği | Kutuplardan ekvatora doğru belirgin ve geniş iklim kuşakları oluşur. |
| **Gün / Gece Döngüsü** | Dünya benzeri | Uygarlıkların gündelik ritmi ve takvimleri tanıdık bir döngüde işler. |
| **Büyüklük** | Gezegenin devasa boyutu | Kıtalar ve imparatorluklar uçsuz bucaksız mesafelerle ayrılır; keşfedilmemiş bölgeler yüzyıllarca gizli kalabilir. |
| **Uydular** | Çok sayıda uydu | Gece gökyüzünde benzersiz bir görsel şölen yaratır; güçlü ve karmaşık **gelgitler** denizciliği, kıyı kültürlerini ve büyü döngülerini şekillendirir. |

---

## 3. Harita Tasarımı ve Bölgeler

```mermaid
flowchart TD
    N["Kuzey Kutbu<br/>Westeros"]
    M["Orta Kuşak & Kıyılar<br/>Lankhmar • Elderlings Evreni"]
    E["Ekvator Kuşağı<br/>Orta Dünya • Yerdeniz (Okyanus ve Adalar)"]
    D["Karanlık Bölgeler<br/>Elric Evreni"]
    G["Geniş Çeşitli Bölgeler & Dolaşım Alanı<br/>Malazan İmparatorluğu • Kara Bölük"]
    U["Bilinmeyen Bölge<br/>DEVLER DİYARI (Orijinal Kıta & Ana Hikâye)"]

    N --- M --- E --- G
    M --- D
    E -. "Keşfedilmemiş denizler ve doğal engeller" .- U
```

### Harita Yerleşim Özeti

- **Kuzey Kutbu:** Westeros
- **Ekvator:** Orta Dünya, Yerdeniz *(Okyanus ve Adalar)*
- **Orta Kuşak:** Lankhmar
- **Karanlık Bölgeler:** Elric Evreni
- **Dolaşım Alanı:** Kara Bölük
- **Deniz Kıyıları ve İç Bölgeler:** Yaşlılar Evreni *(Elderlings)*
- **Geniş Çeşitli Bölgeler:** Malazan İmparatorluğu
- **Bilinmeyen Bölge:** **Devler Diyarı** *(Orijinal Kıta)*

---

## 4. Bilinen Fantastik Evrenlerin Detaylı Haritalandırılması

### Westeros *(Buz ve Ateşin Şarkısı)*
- **Konum:** Kuzey Kutbu'na yakın, yüksek enlemlerde; soğuk ve sert iklimine birebir uyumlu.
- **Coğrafya:** Karlı dağlar, buzlu ovalar, soğuk denizler ve fırtınalı kıyılarla çevrili. Kuzeydeki Duvar, Jüpiter ölçeğinde çok daha devasa ve tehlikeli bir buz duvarı olarak yükselir.
- **Etkisi:** Aşırı soğuk iklim, krallıklar arasındaki taht mücadelesini ve hayatta kalma savaşını daha da acımasız kılar.

### Orta Dünya *(Yüzüklerin Efendisi)*
- **Konum:** Ekvatora yakın, ılıman bir bölgede.
- **Coğrafya:** Shire gibi yerleşimler verimli vadilerde ve ovalarda bulunur. Rohan'ın otlakları geniş çayırlarla kaplıdır. Mordor ise güneydoğuya doğru, volkanik dağların ve lav akıntılarının hâkim olduğu bir bölgede yer alır.
- **Etkisi:** Ilıman iklim yaşamı ve tarımı beslerken, güneydoğudaki Mordor'un varlığı sürekli bir gölge ve tehdit unsuru olarak kalır.

### Yerdeniz *(Earthsea)*
- **Konum:** Jüpiter'in ekvator bölgesinde, geniş bir okyanus ve adalar topluluğu olarak yayılır.
- **Coğrafya:** Devasa denizlerle birbirinden ayrılan farklı boyutlarda adalar; rüzgârlı kıyılar, gizemli ormanlar ve yüksek dağlar.
- **Etkisi:** Denizcilik kültürü ve adaların büyü geleneği, bu uçsuz bucaksız okyanusların ve uyduların yarattığı gelgitlerin bilgisiyle şekillenir.

### Lankhmar *(Fafhrd ve Gray Mouser)*
- **Konum:** Orta kuşakta, büyük ve karmaşık bir metropol.
- **Coğrafya:** Farklı katmanlarda inşa edilmiş, labirent gibi sokaklara ve tehlikeli mahallelere sahip; kıyıya yakın devasa bir liman şehri/ülkesi.
- **Etkisi:** Kaotik ve tekinsiz kent dokusu, hikâyelerin kurnazlık, hayatta kalma ve sokak macerası etrafında dönmesini sağlar.

### Elric Evreni *(Melniboné'li Elric)*
- **Konum:** Jüpiter'in daha gizemli ve karanlık bölgelerinde.
- **Coğrafya:** Kaotik yapılar, büyülü kaleler, antik harabeler, değişken hava koşulları ve tehlikeli manzaralar.
- **Etkisi:** Karanlık ve gizemli coğrafya, Elric'in lanetli ve trajik öyküsünün atmosferini derinleştirir.

### Kara Bölük *(The Black Company)*
- **Konum:** Sabit tek bir kıta yerine farklı bölgeler boyunca uzanan bir dolaşım alanı; paralı askerler sürekli hareket hâlindedir.
- **Coğrafya:** Savaş bölgeleri, şehirler, ormanlar, bataklıklar ve sınır çatışma alanları.
- **Etkisi:** Hikâyeler, Jüpiter'in farklı köşelerindeki büyük savaşlarda paralı askerlerin mücadelesi ve hayatta kalma refleksine odaklanır.

### Yaşlılar Evreni *(Robin Hobb — Realm of the Elderlings)*
- **Konum:** Deniz kıyıları boyunca veya denizlere yakın alanlarda; iç bölgelerde farklı şehirler ve eyaletler barındırır.
- **Coğrafya:** Denizler ve kıyılar merkezdedir; nehirler, ormanlar ve dağlar iç kesimlerin zenginliğini artırır.
- **Etkisi:** Denizcilik, gemi yolculukları, kıyı ticareti ve deniz canavarları anlatının ana damarını oluşturur.

### Malazan İmparatorluğu *(Malazan Düşmüşlerin Kitabı)*
- **Konum:** Jüpiter'in geniş ve farklı iklim özelliklerine sahip çoklu bölgelerinde.
- **Coğrafya:** Şehirler, imparatorluklar, antik kalıntılar, çöller, dağlar ve ormanlar gibi büyük çeşitlilik gösteren alanlar.
- **Etkisi:** Dev imparatorluklar, farklı ırklar, tanrılar ve büyü sistemleri arasındaki çarpışmalar gezegen ölçeğinde yaşanır.

---

## 5. Yeni Kıta ve Orijinal Ana Hikâye: Devler Diyarı

> [!IMPORTANT]
> **Devler Diyarı**, diğer bilinen hikâye evrenlerinden tamamen ayrı duran ve **kendi özgün hikâyemizin ana sahnesi** olacak keşfedilmemiş dev kıtadır.

- **Konum:** Bilinen hikâye evrenlerinden ayrı, Jüpiter'in en az keşfedilmiş uzak bölgesinde.
- **Coğrafya:** Dev dağlar, baş döndürücü derinlikte vadiler, uçsuz bucaksız ormanlar, tehlikeli nehirler ve devasa uçurumlar. Bitki örtüsü ve yaban hayatı diğer kıtalardakilerden belirgin biçimde farklı ve sıra dışıdır.
- **Ayırt Edici Özellikler:**
  - **Devasa Yapılar:** Diğer kıtalara kıyasla çok daha yüksek, Jüpiter'in ölçeğini doğrudan hissettiren dağ silsileleri ve doğal oluşumlar.
  - **Sıra Dışı Canlılar:** Bu kıtaya özgü devasa yaratıklar ve alışılmadık ekosistemler.
  - **Antik Kalıntılar:** Çok eski çağlarda bu topraklarda hüküm sürmüş **devasa ırkların** geride bıraktığı muazzam harabeler ve anıtlar.
- **Hikâye Potansiyeli:** Keşfedilmeyi bekleyen büyük bir gizem olarak kurgulanır. Jüpiter'in devasa ölçeğinden ve sıra dışı doğasından beslenen tamamen özgün karakterler, maceralar, antik sırlar ve hayatta kalma öyküleri burada şekillenir.

---

## 6. Stil, Atmosfer ve Görsel Dil

- **Genel Stil:** Epik fantezi, kılıç ve büyü (*sword & sorcery*) ile karanlık fantezi (*dark fantasy*) bileşimi.
- **Atmosfer:** Jüpiter'in ezici büyüklüğü ve çoklu uyduların gökyüzünde oluşturduğu görkemli, gizemli ve tekinsiz hissiyat.
- **Görsel Stil (Yapay Zeka İçin):** Detaylı, canlı, eski ve büyülü bir harita estetiği (eskitilmiş parşömen, altın/bakır varak çizgiler, pusula gülleri, deniz canavarları, kıtaların simgesel çizimleri ve harita köşelerinde uyduların astronomik evreleri).

### Örnek Harita Görseli Promptu (AI Görsel Üretimi İçin)
```text
An intricate, vibrant, ancient magical fantasy world map of a colossal Jupiter-sized habitable planet on weathered parchment. Hand-drawn cartography with gold and copper latitude lines, ornate compass roses, and sea serpents. Northern frozen wastes with a colossal ice wall, temperate equatorial valleys and a volcanic southeast, vast equatorial archipelagos, a layered coastal metropolis, shadowy chaotic realms, sprawling empires, and one massive uncharted continent of titanic mountains and ancient giant ruins ("Land of Giants"). Ornate celestial borders illustrating multiple moons in different phases. Rich colors, epic dark fantasy aesthetic, museum-grade antique atlas detail, 8k.
```

---

## 7. Alternatif / Genişletilmiş Konsept: Battleworld-Jüpiter (Yırtılmalar)

> [!NOTE]
> Bu bölüm, aynı Jüpiter fikrinin **kozmolojik olay ve çatışma odaklı** ikinci varyantını (*Battleworld-Jüpiter*) kaydeder. İlk konseptle ayrı tutulabileceği gibi, iki konsept hibrit bir ana evrende birleştirilebilir.

### Temel Mekanik ve Yönetici Güç
- **Yırtılmalar (Realite Çatlakları):** Farklı evrenlerden kopan kıta ve krallıklar, Jüpiter'in mistik enerjisiyle bir arada tutulan bağımsız "bölgeler" olarak gezegene eklenir. Gerilim arttıkça yeni bölgeler (*Skyrim*, *The Witcher — Toussaint* vb.) gezegene düşebilir.
- **Yönetici Güç — Jüpiter'in Titanı *(Yırtıcı Tanrı)*:** Bölgeler arası kuralları koyan gizemli varlık. **Büyük Sır:** Aslında ölümsüz bir çocuktur ve tüm gezegeni kendi oyun alanı olarak görür.
- **Ana Kural:** Bölgeler arası geçişler sınırlı ve tehlikelidir; ancak **Sınır Kapıları** üzerinden veya özel yeteneklerle aşılabilir.

### Battleworld Bölge Dağılımı *(Dairesel / Pasta Dilimi Yapısı)*
- **A. Kuzey Buz Diyarları (Westeros):** Kuzey kutbu. Duvar, Jüpiter'in atmosferindeki devasa bir enerji kalkanıdır. Ak Gezenler, Jüpiter'in enerjisiyle mutasyona uğramıştır.
- **B. Orta Diyarlar (Orta Dünya):** Ekvatora yakın ılıman bölge. Mordor volkanik bir Jüpiter bölgesine dönüşmüş; Tek Yüzük, Jüpiter enerjisiyle yeniden şekillenip farklı bir amaç kazanmıştır.
- **C. Savaş Krallıkları (Malazan İmparatorluğu):** Güney yarımküre. Antik tanrılar ve büyülü patlamalar eşliğinde Malazan orduları diğer bölgeleri fethetmeye çalışır.
- **D. Büyülü Takımadalar (Earthsea):** Batı okyanusu üzerinde yüzen adalar; her ada bir büyü okulu veya ejderha yuvasıdır. Ged *(Sparrowhawk)*, Jüpiter'in enerji kaynaklarını ele geçirmeye çalışan büyücülere karşı savaşır.
- **E. Karanlık Laboratuvarlar *(Özgün Bölge)*:** Jüpiter atmosferinde yüzen, bilim ve büyünün birleştiği yapay ada. Jüpiter'in enerjisini çalmaya çalışan **Deli Bilimci**, diğer bölgelerden kaçırdığı karakterleri *(bir Stark, bir Hobbit, bir Büyücü vb.)* kobay olarak kullanır.

### Özel Mekânlar, Gruplar ve Ana Hikâye Kancaları
- **Özel Mekânlar:** Atmosferde süzülen **Yüzen Şehirler**, çekirdeğe açılan **Enerji Kuyuları** ve tehlikeli yaratıklarla korunan **Sınır Kapıları**.
- **Özgün Karakterler & Faktörler:** Bölgeler arası geçiş yapabilen **Jüpiterli Hırsız**, Titan'a isyan eden **Evrenlerin Bekçisi**, gezegenin enerjisinden doğan **Enerji Canavarları** ve farklı evrenlerden kaçanların kurduğu **Kaçaklar** direnişi *(Jon Snow, Geralt of Rivia, Frodo vb.)*.
- **Ana Olaylar:**
  - **Bölgeler Savaşı / Turnuvası:** Titan'ın her 100 yılda bir düzenlediği, kazanana Jüpiter enerjisini kontrol hakkı veren büyük savaş.
  - **Kurtuluş Projesi:** Kendi evrenlerine dönmek için Titan'ı yenmeye çalışan bir grubun yolculuğu.
  - **Kısa Hikâye Başlangıçları:** Bölgeler arası küçük gerilim ve ittifak hikâyeleri *(ör. "Lannisterlar, Malazan İmparatorluğu'na Altın Karşılığında Ne Teklif Etti?")*.

---

## 8. İki Konseptin Karşılaştırması ve Hibrit Fırsat

| Boyut | Versiyon A: Doğal Süper-Gezegen | Versiyon B: Battleworld-Jüpiter | Hibrit Sentez Önerisi |
| :--- | :--- | :--- | :--- |
| **Varoluş Nedeni** | Dev gezegen, çoklu uydular, doğal enlemler | Yırtılmalar ve ölümsüz çocuk Titan | Gezegen fiziksel olarak dev ve çoklu uyduludur; ancak kıtaları bir araya getiren şey kadim **Yırtılmalar**dır |
| **Özgün Alan** | **Devler Diyarı** (antik dev kıta) | **Karanlık Laboratuvarlar** (yüzen yapay ada) | Yüzeyde keşfedilmemiş **Devler Diyarı**, gökyüzünde ise orayı sömürmeye çalışan **Karanlık Laboratuvarlar** |
| **Ana Çatışma** | Keşif, gizem ve hayatta kalma | 100 yıllık Bölgeler Turnuvası & Titan'a isyan | **Devler Diyarı**, Titan'ın bile kontrol edemediği veya unuttuğu yasak bölge olabilir |

