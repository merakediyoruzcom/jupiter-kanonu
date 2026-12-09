# Rünler ve Yüzük — League of Legends × Yüzüklerin Efendisi Evren Taslağı

> [!NOTE]
> Bu doküman, Jüpiter konseptinden tamamen bağımsız olarak **Runeterra (LoL)** ile **Orta Dünya (LotR)** evrenlerinin kendi iç kurallarını ve temalarını koruyarak nasıl çarpışabileceğini kurgular.

---

## 1. İki Evreni Birleştiren Ortak Kök: *Gece Kapısı ve Hiçlik*

İki evrenin mitolojisinde şaşırtıcı derecede örtüşen bir kırılma noktası vardır:
- **Orta Dünya'da** Morgoth, çağlar önce **Gece Kapısı**'ndan dışarı, **Zamansız Boşluk**'a sürülmüştür.
- **Runeterra'da** ise gerçekliği yutmaya çalışan **Hiçlik (The Void)** ve Gözcüler, dünyanın altındaki çatlaklardan sızmaktadır.

**Kırılma Olayı:** Runeterra'da bir **Dünya Rünü**'nün kontrolsüzce çatlaması ile Orta Dünya'da **Tek Yüzük**'ün uyanışı aynı ana denk gelir. İki evreni ayıran Zamansız Boşluk / Hiçlik perdesi yırtılır; Runeterra'nın büyük bölgeleri ile Orta Dünya'nın kıtaları aynı parçalanmış harita üzerinde komşu hâle gelir.

---

## 2. Evrenlerin ve Güçlerin Çarpışması

```mermaid
flowchart LR
    subgraph LOTR["Orta Dünya"]
        G["Gondor & Minas Tirith"]
        I["Ayrıkvadi & Lothlórien"]
        S["Isengard (Saruman)"]
        M["Mordor (Sauron & Nazgûl)"]
        E["Erebor & Moria"]
    end

    subgraph LOL["Runeterra"]
        D["Demacia (Petrisit)"]
        IO["Ionia (Ruhlar Diyarı)"]
        N["Noxus & Piltover/Zaun"]
        SI["Gölge Adalar & Mordekaiser"]
        F["Freljord (Ornn & Gerçek Buz)"]
    end

    G <-->|"Kırılgan İttifak<br/>(Petrisit vs. Gandalf)"| D
    I <-->|"Ruh & Doğa Uyumu"| IO
    S <-->|"Savaş Endüstrisi & Entrika"| N
    M <-->|"Karanlık Lordlar Savaşı"| SI
    E <-->|"Demircilik & Derinlik Tehdidi"| F
```

### Tematik Eşleşmeler
- **Gandalf × Ryze (İki Yorgun Gezgin):** İkisi de kontrolsüz gücün dünyaları nasıl yaktığını bilen kadim koruyuculardır. Ryze, Tek Yüzük'ü ilk gördüğünde onun **bilinç kazanmış bir Dünya Rünü** gibi davrandığını fark eder.
- **Gondor × Demacia:** Demacia'nın büyü emen **petrisit** taşları, Angmar'ın Cadı Kralı'nın ve Nazgûl'un büyüsüne karşı Minas Tirith'in en büyük savunmasına dönüşür. Ancak Demacia'nın büyü düşmanlığı, **Gandalf** ve Elflerle ciddi bir güven krizi yaratır.
- **Ayrıkvadi & Lothlórien × Ionia:** Toprağın ruhuyla uyumlu iki kadim kültür (Elrond, Galadriel, Legolas ↔ Shen, Karma, Irelia, Yasuo). İkisi de aynı anda sanayileşmiş ve yayılmacı imparatorlukların hedefindedir.
- **Isengard × Noxus & Zaun:** Saruman'ın "metal ve çark zihni", **Swain**'in acımasız stratejisi ve **Zaun/Piltover**'ın Kimyatek/Hextech teknolojisiyle buluştuğunda ortaya korkunç bir savaş makinesi çıkar. Fakat Swain'in iblisi Raum, Saruman'ın palantír'deki zayıflığını en başından görür.
- **Mordor × Gölge Adalar & Mordekaiser:** Sauron asla güç paylaşmaz; **Mordekaiser** de öyle. Barad-dûr'un ateşten orduları ile Ölümsüz Hisar'ın demir hayaletleri (ve Viego'nun Kara Sis'i) arasında karanlık bir iç savaş patlak verir.
- **Erebor & Moria × Freljord:** Cüce demirci **Gimli**'nin, ocağın yarı-tanrısı **Ornn** ile karşılaşması; Moria'nın derinliklerindeki **Balrog**'un uyanışının, Lissandra'nın **Gerçek Buz** altında tuttuğu Gözcüler'i çatlatması.

---

## 3. Hikâye Taslakları

### Taslak 1: *Petrisit ve Beyaz Ağaç* (Epik Savaş & Politik Gerilim)
- **Odak:** Demacia (Garen, Lux, Jarvan IV) + Gondor (Aragorn, Faramir, Gandalf)
- **Kurgu:** Pelennor Ovası'nda Nazgûl gökyüzünü kararttığında, ovanın batısındaki sisin içinden bembeyaz zırhlı bir süvari birliği — Demacia Öncüleri — çıkar. Petrisit kalkanları Nazgûl çığlığını sönümler ve kuşatmayı kırar. Ancak zaferin hemen ertesi sabahı, Demacia Sihir Avcıları Minas Tirith'te **Gandalf'ı** tutuklamaya kalkar. Aragorn, şehri kurtaran bu yeni müttefikle en sadık rehberi arasında kalırken, Lux gizlice Gandalf'tan büyünün yalnızca yıkım olmadığını öğrenir.

### Taslak 2: *Çarklar ve Kuzgunlar* (Karanlık Entrika & Savaş)
- **Odak:** Swain & Darius (Noxus) + Saruman (Isengard) + Viktor/Singed (Zaun)
- **Kurgu:** Orthanc Kulesi'nde tarihin en tehlikeli masası kurulur: Saruman, Uruk-hai ordusunu Zaun'un Kimyatek zırhları ve Noxus'un savaş disipliniyle birleştirmek ister. Karşılığında Swain'e Orta Dünya'nın kalbine giden gizli geçitleri verecektir. Fakat Swain, Saruman'ın aslında Mordor'a boyun eğdiğini çoktan çözmüştür; amacı Isengard'ı güçlendirmek değil, Sauron'un dikkatini oraya çekip **Mordekaiser**'in karanlık cephesini arkadan vurmaktır.

### Taslak 3: *Ocağın Yükünü Taşıyanlar* (Ana Macera / Yolculuk)
- **Odak:** Ryze, Gandalf, Yasuo, Legolas, Gimli ve Yüzük Taşıyıcısı
- **Kurgu:** İki evrenin çarpışmasıyla Hüküm Dağı'nın ateşi tek başına yeterli olmaktan çıkar — çünkü Yüzük, kırılan bir Dünya Rünü'nün enerjisini emip daha da güçlenmiştir. Onu eritebilecek tek yer, Freljord'un volkanik kalbindeki **Ornn'un Ocağı**'dır. Birbirine taban tabana zıt bir ekip (onurunu arayan sürgün **Yasuo**, kibirli ama keskin **Legolas**, inatçı **Gimli**, sırtında rün parşömeni taşıyan **Ryze** ve yüzüğün ağırlığı altındaki taşıyıcı) hem Nazgûl'dan hem de yüzüğün peşindeki **Hiçlik** yaratıklarından kaçarak kuzeye yürür.

---

## 4. Kısa Açılış Sahnesi Denemesi: *İki Gezgin*

Yağmur, Osgiliath'ın yıkık köprü taşlarında kül kokulu bir çamura dönüyordu.

Gandalf asasını kırık bir korkuluğa dayayıp doğudaki kızıl bulutlara baktı. Gökyüzünde olması gerekenden farklı bir şey vardı; Mordor'un dumanı değildi bu. Bulutların arasında mor, keskin ve soğuk bir çatlak nabız gibi atıyordu.

"Bunun senin Karanlık Lord'unun işi olmadığını biliyorsun, değil mi?"

Ses, yıkık kemerin gölgesinden geldi. Gri sakallı, sırtında neredeyse kendi boyu kadar kalın ve zincirlerle mühürlenmiş bir parşömen taşıyan mavi tenli bir adam yağmurun içine çıktı. Gözlerinde yorgunluktan çok, yüzyıllardır aynı hatayı izlemiş birinin öfkesi vardı.

Gandalf başını yavaşça çevirdi. Şapkasının kenarından damlayan sular sakalından süzüldü. "Senin gibi biri Orta Dünya'da yürümedi," dedi alçak bir sesle. "Ne Elf'sin, ne Cüce, ne de İstari. Yine de sırtındaki o yük... bana çok tanıdık bir ağırlık gibi geliyor."

Ryze bir adım yaklaştı. Parmaklarının ucunda soluk mavi kıvılcımlar dolaşıp söndü. "Benim adım Ryze. Geldiğim yerde buna *Dünya Rünü* deriz. Sizin burada *Yüzük* dediğiniz o küçük altın parçasının yankısını üç diyar öteden hissettim."

Gandalf'ın asasının ucundaki ışık hafifçe titredi. "O hâlde ne kadar vaktimiz kaldığını biliyorsun."

Ryze doğudaki mor çatlağa, sonra da uzaktan yükselen demir boru seslerine baktı. "Sadece senin Karanlık Lord'un değil, ihtiyar," dedi dişlerini sıkarak. "Benim dünyamın ölüleri de uyanıyor. Ve ikisi aynı tahta sığmaz."
