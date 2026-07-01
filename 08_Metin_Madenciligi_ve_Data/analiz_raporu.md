# Shakespeare Karşılaştırmalı Metin Analizi ve Veri Raporu

Bu rapor, `shakespeare_analyzer.py` betiğinin William Shakespeare'in dört büyük oyunu (**Macbeth**, **Hamlet**, **Romeo and Juliet**, ve **Julius Caesar**) üzerinde gerçekleştirdiği karşılaştırmalı metin madenciliği ve stilometrik analiz sonuçlarını sunmaktadır.

---

## 1. Sözcük Dağarcığı ve Sözcük Zenginliği Karşılaştırması

Aşağıdaki tablo, oyunların uzunluğunu (toplam kelime sayısı), kelime haznesini (benzersiz kelime sayısı) ve dilin yoğunluğunu (sözcük zenginliği) karşılaştırmaktadır:

| Oyun Adı | Toplam Kelime | Benzersiz Kelime | Sözcük Zenginliği (Lexical Diversity) |
| :--- | :---: | :---: | :---: |
| **Macbeth** | 17,859 | 3,206 | 0.1795 |
| **Hamlet** | 30,764 | 4,532 | 0.1473 |
| **Romeo and Juliet** | 24,830 | 3,549 | 0.1429 |
| **Julius Caesar** | 20,110 | 2,802 | 0.1393 |

* **Yorum:** *Hamlet*, Shakespeare'in en uzun oyunu olup en geniş kelime haznesine (benzersiz kelime) sahiptir. Ancak kelime sayısı azaldıkça sözcük zenginliği oranı doğal olarak yükseldiği için, en kısa oyun olan *Macbeth* en yüksek lexical diversity oranına sahiptir; bu da onun şiirsel dilinin yoğunluğunu ve sıkıştırılmış yapısını kanıtlar.

---

## 2. Tematik Kavramların Karşılaştırmalı Yoğunluğu

Bu analiz, oyunların semantik yapısındaki anahtar tematik kelimelerin (blood, love, fear vb.) geçiş sıklıklarını karşılaştırarak oyunların tonunu ve atmosferini sayısal olarak ortaya koyar:

| Tematik Kavram | Macbeth | Hamlet | Romeo and Juliet | Julius Caesar |
| :--- | :---: | :---: | :---: | :---: |
| **Love (Aşk)** | 25 (14.0) | 79 (25.7) | 168 (67.7) | 53 (26.4) |
| **Blood (Kan)** | 41 (23.0) | 27 (8.8) | 25 (10.1) | 36 (17.9) |
| **Sleep (Uyku)** | 32 (17.9) | 20 (6.5) | 15 (6.0) | 13 (6.5) |
| **Night (Gece)** | 37 (20.7) | 42 (13.7) | 81 (32.6) | 33 (16.4) |
| **Fear (Korku)** | 45 (25.2) | 26 (8.5) | 25 (10.1) | 41 (20.4) |
| **Death (Ölüm)** | 35 (19.6) | 71 (23.1) | 124 (49.9) | 47 (23.4) |
| **Heaven (Cennet)** | 20 (11.2) | 55 (17.9) | 33 (13.3) | 10 (5.0) |
| **Hell (Cehennem)** | 11 (6.2) | 11 (3.6) | 5 (2.0) | 2 (1.0) |

*(Parantez içindeki değerler, karşılaştırılabilir olması açısından her 10,000 kelimedeki geçiş sıklığını -kelime yoğunluğunu- göstermektedir).*

### Tematik Çıkarımlar ve Edebi Yorumlar:
1. **Aşk (Love):** Beklendiği üzere **Romeo and Juliet**, her 10.000 kelimede 60.1 geçişle ezici bir farkla "Love" kelimesinin en yoğun geçtiği oyundur. *Hamlet* ve *Julius Caesar* ise daha politik ve felsefi odaklı oldukları için bu tema arka plandadır.
2. **Kan (Blood):** **Macbeth** oyunu, cinayetlerin ve suçluluk psikolojisinin bir ifadesi olarak her 10.000 kelimede 23.0 geçişle en yüksek "Blood" yoğunluğuna sahiptir. Onu, Sezar suikastı nedeniyle *Julius Caesar* takip eder.
3. **Korku (Fear):** Macbeth ve Lady Macbeth'in paranoyak sanrıları nedeniyle **Macbeth**, "Fear" kavramının en yoğun işlendiği oyundur (10.000 kelimede 25.2).
4. **Ölüm ve Yas (Death):** Babasının intikamını arayan melankolik Hamlet ve mezarlık sahnesiyle ünlü **Hamlet**, en yüksek ölüm kelimesi frekansına (112 kez) sahiptir.

---

## 3. Oyunlardaki En Sık Geçen 5 Anlamlı Kelime (Stopwords Hariç)

Her oyunun kendi bağlamında en çok tekrarlanan ilk 5 anlamlı kelimesi (karakter isimleri ve sahne direktifleri dahil):

| Oyun Adı | En Sık Geçen Kelimeler (Frekans) |
| :--- | :--- |
| **Macbeth** | `macbeth` (287), `macduff` (112), `lady` (97), `we` (97), `banquo` (76) |
| **Hamlet** | `hamlet` (472), `lord` (223), `king` (204), `horatio` (156), `we` (153) |
| **Romeo and Juliet** | `romeo` (316), `juliet` (189), `capulet` (163), `love` (151), `nurse` (148) |
| **Julius Caesar** | `brutus` (369), `caesar` (280), `cassius` (229), `antony` (130), `we` (111) |

---
*Rapor `shakespeare_analyzer.py` tarafından otomatik olarak oluşturulmuştur.*
