![Shakespeare Ozanın Mirası Banner](assets/shakespeare_banner.png)

# ozanin-mirasi: Kapsamlı Shakespeare Araştırma, Analiz ve Dijital Beşeri Bilimler Arşivi


> *"Bütün dünya bir sahnedir... Ve bütün erkekler ve kadınlar sadece birer oyuncu; / Girerler ve çıkarlar. / Ve bir insan kendi zamanında birçok rol oynar."* 
> — **Size Nasıl Geliyorsa, Perde II, Sahne VII**

---

## 📜 Proje Manifestosu (Project Manifesto)

**ozanin-mirasi**, insan doğasının en karanlık dehlizlerinden en yüce erdemlerine kadar uzanan bir yelpazeyi kelimelerle sabitleyen William Shakespeare’in (1564–1616) mirasını dijital çağa taşımayı amaçlayan geniş kapsamlı bir açık kaynak araştırma projesidir. 

Bu repo, Shakespeare'i yalnızca 16. yüzyıl Londra'sına sıkışmış bir tiyatro adamı olarak değil; modern psikolojinin, siyaset biliminin, dilbilimin ve varoluşçu felsefenin kurucu mimarlarından biri olarak ele alır. Projenin temel gayesi, metinlerin alt metinlerini, Erken Modern Dönem İngilizcesinin (Early Modern English) semantik yapısını ve oyunların sahne arkasındaki sosyo-politik dinamikleri disiplinlerarası bir süzgeçten geçirerek yapılandırmaktır.

> *"Bizler rüyaların yapıldığı maddeden yapılmışız ve küçücük hayatımız bir uykuyla çevrelenmiştir."*
> — **Fırtına, Perde IV, Sahne I**

---

## 🗂️ Repo Mimarisi (Repository Architecture)

Araştırmaların akademik bir ciddiyetle ve sistematik olarak yürütülebilmesi için depo şu klasör yapısı üzerine inşa edilmiştir:

```text
ozanin-mirasi/
├── 01_Biyografi_ve_Tarihsel_Baglam/   # Stratford-upon-Avon, Elizabeth ve Jacobean Çağı, veba salgınları
├── 02_Tragedyalar_Derin_Analiz/       # Hamlet, Macbeth, Lear, Othello (Psikanalitik ve Varoluşçu Okumalar)
├── 03_Komediler_ve_Romanslar/         # Bir Yaz Gecesi Rüyası, Fırtına (Mitolojik ve Pastoral Yapı)
├── 04_Tarih_Oyunlari_ve_Politika/     # Richard III, Henry V (Machiavellian Güç ve Tudor Propagandası)
├── 05_Soneler_ve_Poetika/             # 154 Sonenin Yapısal Çözümlemesi, Vezin (Iambic Pentameter) Notları
├── 06_Yazarlik_Tartismalari/          # Baconian, Marlovian ve Oxfordian Teorileri; Akademik Reddiyeler
├── 07_Dilbilim_ve_Semantik/           # Ozanın kazandırdığı +1700 kelime, neolojizmler ve retorik figürler
└── 08_Metin_Madenciligi_ve_Data/       # Kelime frekansları, karakter etkileşim ağları ve Python analizleri

```

---

## 🖥️ İnteraktif Arşiv ve Analiz Paneli (Interactive Dashboard)

Proje verilerini, stilometri grafiklerini ve dilbilim analizlerini görselleştiren modern, tarayıcı üzerinden doğrudan çalıştırılabilen **[index.html](index.html)** paneli eklenmiştir. Panel şu özellikleri barındırır:

1. **📚 Kütüphane Arşivi:** Depodaki 8 ana araştırma klasörüne ve içindeki `.md` raporlarına doğrudan tarayıcı üzerinden hızlı erişim.
2. **📊 Metin Analitiği:** Dokuz büyük oyundaki toplam/benzersiz kelime sayısını, duygu skorlarını (sentiment), konuşma dominansını ve Love, Blood, Sleep gibi tematik kavram yoğunluklarını gösteren etkileşimli **Chart.js** grafikleri.
3. **✍️ Sone ve Vezin Laboratuvarı:** Ozanın ünlü sonelerini (Sone 18, 73, 116, 130) okuma ve her bir dizenin **İambik Pentameter** veznini (vurgulu/vurgusuz heceler) etkileşimli olarak test etme arayüzü.
4. **🎭 Retorik & Bilgi Yarışması:** Shakespeare'in en sık kullandığı 8 klasik retorik figürünün (Chiasmus, Hendiadys, Malapropism vb.) tanımları ve replikler üzerinden bunları tahmin etmenizi sağlayan bir mini quiz oyunu.
5. **💬 Hakaret & Dil Paneli:** Modern İngilizceyi Elizabeth dönemi İngilizcesine çeviren küçük bir çevirmen ile tarihi hakaret ve övgüleri rastgele üreten bir jeneratör.

> **Nasıl Çalıştırılır?** Proje ana dizinindeki [index.html](file:///g:/Di%C4%9Fer%20bilgisayarlar/Diz%C3%BCst%C3%BC%20Bilgisayar%C4%B1m/github%20repolar%C4%B1m/Shakespeare-ozanin-mirasi/index.html) dosyasını herhangi bir modern tarayıcıda çift tıklayarak doğrudan açıp etkileşime başlayabilirsiniz. Hiçbir harici kütüphane kurulumu gerektirmez.

---

## 🧠 Tematik Omurga ve Felsefi Dayanaklar

Proje kapsamındaki araştırmalar, Shakespeare külliyatını boydan boya kat eden şu dört temel eksen etrafında şekillenmektedir:

### 1. Kader, Özgür İrade ve Trajik Kusur (*Hamartia*)

Shakespeare kahramanları, tanrıların piyonları değildir; kendi trajedilerini kendi içsel kusurları ve seçimleriyle inşa ederler.

> *"Kusur, sevgili Brutus, yıldızlarımızda değil, / Bizim kendimizde, ast konumunda olmamızda."*
> — **Julius Caesar, Perde I, Sahne II**

### 2. İktidarın Anatomisi ve Machiavellian Makyavelizm

*Richard III* ve *Macbeth*, taht uğruna meşruiyeti, ahlakı ve vicdanı hiçe sayan tiranların yükseliş ve çöküş anatomisidir. Güç, insanı doğasından koparan bir yabancılaşma aracı olarak incelenir.

> *"Kanla gelen, ancak kanla korunabilir."*
> — **Kral John, Perde III, Sahne IV**

### 3. Deliliğin ve Gerçekliğin Sınırları

Hamlet'in "stratejik deli taklidi" ile Lear'ın tahtını kaybettikten sonra fırtınanın ortasında yaşadığı "gerçek delilik" arasındaki çizgi, insanın varoluşsal krizini simgeler.

> *"Bu bir delilik olsa da içinde bir yöntem var."*
> — **Hamlet, Perde II, Sahne II**

### 4. Zaman, Ölümlülük ve Sanatın Ölümsüzlüğü

Özellikle sonelerde zaman, her şeyi yok eden amansız bir canavar olarak tasvir edilirken, bu yıkıma karşı koyabilen tek gücün "şiir ve yazı" olduğu vurgulanır.

> *"Zalim zaman, kör et aslanın pençelerini... / Ama en büyük suçunu işleme sakın: / Benim aşkımın solmasın o güzel yüzü çizgilerinle. / (...) Ne kadar hoyrat olursan ol zaman, / Benim şiirimde yaşayacak aşkım, taptaze her an."*
> — **Sone 19**

---

## 🖋️ Köşe Taşı Alıntılar ve Metin Okumaları

### İnsanın Evrendeki Konumu Üzerine

> *"Ne muazzam bir eserdir insan! / Ne kadar asil bir akıl! / Ne kadar sonsuz yetenekler! / Biçim ve harekette ne kadar anlamlı ve takdire şayan! / Eylemde tıpkı bir melek! / Kavrayışta tıpkı bir tanrı! / Dünyanın güzelliği, canlıların şah eseri! / Ama benim için, nedir bu tozların özü?"*
> — **Hamlet, Perde II, Sahne II**

### Hiçlik ve Yaşamın Anlamsızlığı Üzerine

> *"Sön, sön kısa mum! / Hayat denilen şey, yürüyen bir gölgedir sadece; / Sahneye çıkıp saati gelince çırpınan, kasılan, / Sonra da bir daha adı duyulmayan zavallı bir oyuncu. / Bir aptalın anlattığı bir masaldır hayat; / Şamata dolu, öfke dolu, ama hiçbir anlamı olmayan..."*
> — **Macbeth, Perde V, Sahne V**

### Cehalet ve Erdem Üzerine

> *"Aptal kendini bilge sanır, ama bilge adam kendinin aptal olduğunu bilir."*
> — **Size Nasıl Geliyorsa, Perde V, Sahne I**

### Aşk ve Sevginin Sınırları Üzerine

> *"Ama dur! Hangi ışık süzülüyor şu pencereden? / Orası doğu, Juliet de güneşi oranın! / Yüksel ey güzel güneş, öldür şu kıskanç ayı..."*
> — **Romeo ve Juliet, Perde II, Sahne II**

### Korku ve Cesaret Üzerine

> *"Korkaklar ecelleri gelmeden önce defalarca ölürler; / Cesurlar ise ölümü sadece bir kez tadarlar. / İnsanların kaçınılmaz olan ölümden korkmalarına / Şaşıyorum doğrusu, günü gelince gelecektir nasıl olsa."*
> — **Julius Caesar, Perde II, Sahne II**

### Adalet ve Merhametin Doğası Üzerine

> *"Merhametin doğasında zorlama yoktur; / Gökten süzülen tatlı bir yağmur gibi damlar yeryüzüne. / İki kat kutsaldır merhamet: / Hem vereni kutsar, hem de alanı..."*
> — **Venedik Taciri, Perde IV, Sahne I**

### Kader, Fırsatlar ve Zaman Üzerine

> *"İnsan işlerinde de bir gelgit vardır; / Sel vakti yakalandığında insanı servete götürür; / Kaçırılırsa eğer, hayat yolculuğunun tümü / Sığlıklara ve sefalete mahkûm olur."*
> — **Julius Caesar, Perde IV, Sahne III**

---

## 🛠️ Araştırma Metodolojisi ve Dijital Yaklaşımlar

`ozanin-mirasi` projesi, geleneksel edebi eleştiri yöntemlerini modern dijital araçlarla harmanlar:

1. **Birincil Kaynak Güvenilirliği:** Analizlerde 1623 tarihli *First Folio* (İlk Folyo) metinleri baz alınır, modern edisyonlarla (Arden, Oxford) karşılaştırmalı okumalar yapılır.
2. **Tarihselcilik (New Historicism):** Metinler yazıldıkları dönemin sansür mekanizmaları, dini dönüşümleri ve kraliçe/kral değişimleri göz önünde bulundurularak incelenir.
3. **Dijital Beşeri Bilimler (Digital Humanities):** Oyunlardaki diyalog örüntülerinden yola çıkarak karakter ağ analizi (Network Analysis) ve Python kütüphaneleri (NLTK, SpaCy) kullanılarak stilometri (tarz ölçümü) çalışmaları yürütülür.

> *"Kelimeler uçup gider, düşünceler kalır. / Düşüncesiz kelimeler asla cennete ulaşmaz."*
> — **Hamlet, Perde III, Sahne III**

---

## 🤝 Katkıda Bulunma Protokolü (Contributing)

Bu arşiv, kolektif bir zihnin ürünü olarak büyüyecektir. Katkıda bulunmak için şu adımları izleyebilirsiniz:

* **Analiz Ekleme:** Mevcut oyun incelemelerine katkı sunmak için `02_Tragedyalar_Derin_Analiz` veya ilgili dizine akademik formata uygun `.md` dosyaları ekleyin.
* **Kaynak Gösterme:** Yapılan her analizde birincil metne (Perde, Sahne, Satır numarası belirterek) ve yararlanılan akademik kaynaklara (MLA veya APA formatında) atıf yapılması zorunludur.
* **Build in Public:** Araştırma sürecinizi, bulgularınızı ve dijital analiz çıktılarınızı toplulukla paylaşarak tartışmaya açmaktan çekinmeyin.

---

*“Düşüncelerimiz bize aittir, ama sonuçları asla.”* — **Kral Lear**

```

```

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<h3>ozanin-mirasi: Kapsamlı Shakespeare Araştırma, Analiz ve Dijital Beşeri Bilimler Arşivi — SİSTEM TASARIMI</h3>

<p>
  <i>Disiplinler arası sistem düşüncesi ve ileri teknoloji odağında geliştirilen proje.</i>
</p>

<p>
  <a href="https://github.com/ARAT-DYNAMICS">
    <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING-0B1F3A?style=for-the-badge" alt="Arat Dynamics Engineering" />
  </a>
  <a href="https://github.com/bahattinyunus/Shakespeare-ozanin-mirasi#readme">
    <img src="https://img.shields.io/badge/PROJECT%20FOCUS-S%C4%B0STEM%20TASARIMI-C8102E?style=for-the-badge" alt="PROJECT FOCUS: SİSTEM TASARIMI" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/OPEN_SOURCE-ARAT_DYNAMICS-1E293B?style=for-the-badge" alt="Open source by Arat Dynamics" />
  </a>
</p>

<p>
  <strong>Building What Comes Next</strong><br/>
  <sub>Tasarım &amp; Mühendislik: <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> &nbsp;·&nbsp; <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a></sub>
</p>

<p>
  <sub><a href="https://github.com/bahattinyunus/Shakespeare-ozanin-mirasi#readme">↑ Başa Dön</a></sub>
</p>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
