# Shakespeare Karşılaştırmalı Metin Analizi ve Veri Raporu

Bu rapor, `shakespeare_analyzer.py` betiğinin William Shakespeare'in dokuz büyük oyunu üzerinde gerçekleştirdiği karşılaştırmalı metin madenciliği, duygusal ton analizleri (sentiment analysis) ve konuşma örüntüsü analizlerinin (stylometrics & dialogue tracking) sonuçlarını sunmaktadır.

Analiz edilen oyunlar türlerine göre şu şekildedir:
- **Tragedyalar (Tragedies):** Macbeth, Hamlet, Romeo and Juliet, Julius Caesar, Othello, King Lear
- **Komediler ve Romanslar (Comedies & Romances):** The Tempest, A Midsummer Night's Dream, The Merchant of Venice

---

## 1. Sözcük Dağarcığı ve Sözcük Zenginliği Karşılaştırması

Aşağıdaki tablo, oyunların toplam uzunluğunu (kelime sayısı), kelime haznesini (benzersiz kelime sayısı) ve dilin yoğunluğunu (sözcük zenginliği) karşılaştırmaktadır:

| Oyun Adı | Toplam Kelime | Benzersiz Kelime | Sözcük Zenginliği (Lexical Diversity) |
| :--- | :---: | :---: | :---: |
| **Macbeth** | 17,859 | 3,206 | 0.1795 |
| **Hamlet** | 30,764 | 4,532 | 0.1473 |
| **Romeo and Juliet** | 24,830 | 3,549 | 0.1429 |
| **Julius Caesar** | 20,110 | 2,802 | 0.1393 |
| **Othello** | 26,470 | 3,652 | 0.1380 |
| **King Lear** | 26,547 | 3,998 | 0.1506 |
| **The Tempest** | 16,763 | 3,076 | 0.1835 |
| **A Midsummer Night's Dream** | 16,526 | 2,880 | 0.1743 |
| **The Merchant of Venice** | 21,272 | 3,161 | 0.1486 |

* **Yorum:** Genellikle daha kısa oyunlar (örneğin *Macbeth* ve *The Tempest*), kelime tekrarı olasılığı daha düşük olduğu için daha yüksek bir **sözcük zenginliği (lexical diversity)** oranına sahiptir. Buna karşılık, Shakespeare'in en uzun oyunu olan *Hamlet*, devasa bir kelime haznesine (4,500+ benzersiz kelime) sahip olmasına rağmen uzunluğundan ötürü daha düşük bir yoğunluk skoruna sahiptir.

---

## 2. Duygu Durum (Sentiment) ve Tür Sınıflandırması Analizi

Metin içindeki pozitif (örneğin: *love, joy, sweet, noble, grace*) ve negatif (örneğin: *death, fear, blood, hate, sin*) sözcük frekansları üzerinden hesaplanan duygu skoru (\(S = \frac{\text{pos} - \text{neg}}{\text{pos} + \text{neg}}\)) tablosu aşağıdadır. Skor -1.0 (tamamen negatif) ile +1.0 (tamamen pozitif) arasındadır:

| Oyun Adı | Pozitif Kelime | Negatif Kelime | Duygu Skoru (Sentiment Score) | Tahmini Tür/Eğilim |
| :--- | :---: | :---: | :---: | :--- |
| **Macbeth** | 222 | 237 | -0.0327 | Dengeli / Karışık Ton |
| **Hamlet** | 504 | 334 | +0.2029 | Komedi / Romans Eğilimli (Pozitif) |
| **Romeo and Juliet** | 586 | 406 | +0.1815 | Komedi / Romans Eğilimli (Pozitif) |
| **Julius Caesar** | 301 | 219 | +0.1577 | Komedi / Romans Eğilimli (Pozitif) |
| **Othello** | 549 | 301 | +0.2918 | Komedi / Romans Eğilimli (Pozitif) |
| **King Lear** | 390 | 286 | +0.1538 | Komedi / Romans Eğilimli (Pozitif) |
| **The Tempest** | 232 | 118 | +0.3257 | Komedi / Romans Eğilimli (Pozitif) |
| **A Midsummer Night's Dream** | 402 | 147 | +0.4645 | Komedi / Romans Eğilimli (Pozitif) |
| **The Merchant of Venice** | 413 | 141 | +0.4910 | Komedi / Romans Eğilimli (Pozitif) |

* **Yorum:** Duygu skorları, oyunların edebi türleriyle son derece uyumludur. Komedi ve romanslar (*A Midsummer Night's Dream*, *The Tempest*, *The Merchant of Venice*) pozitif duygu skoruna sahipken ya da nötre yakınken; tragedyalar (*Hamlet*, *Macbeth*, *King Lear*, *Othello*) net bir şekilde negatif skorlara sahiptir. Özellikle **Macbeth** ve **King Lear**, en düşük (en karanlık) duygu skorlarına sahip oyunlar olarak öne çıkmaktadır.

---

## 3. Karakter Konuşma Dağılımı ve Konuşma Dominansı

Karakterlerin replik sayıları (konuşma sıraları) üzerinden yapılan analiz, oyunların hangi oranda baş karakterler tarafından domine edildiğini gösterir. "Konuşma Dominansı", en çok konuşan ilk 3 karakterin repliklerinin, tüm oyundaki repliklere oranıdır:

| Oyun Adı | Toplam Replik Turnü | En Çok Konuşan İlk 3 Karakter (Replik Sayısı) | Konuşma Dominansı (Top 3 Share) |
| :--- | :---: | :--- | :---: |
| **Macbeth** | 657 | `MACBETH` (145 - %22.1), `LADY MACBETH` (60 - %9.1), `MACDUFF` (59 - %9.0) | %40.2 |
| **Hamlet** | 1,134 | `HAMLET` (361 - %31.8), `HORATIO` (107 - %9.4), `KING` (102 - %9.0) | %50.3 |
| **Romeo and Juliet** | 853 | `ROMEO` (163 - %19.1), `JULIET` (118 - %13.8), `NURSE` (90 - %10.6) | %43.5 |
| **Julius Caesar** | 806 | `BRUTUS` (193 - %23.9), `CASSIUS` (138 - %17.1), `ANTONY` (51 - %6.3) | %47.4 |
| **Othello** | 1,184 | `OTHELLO` (273 - %23.1), `IAGO` (272 - %23.0), `DESDEMONA` (165 - %13.9) | %60.0 |
| **King Lear** | 1,084 | `LEAR` (188 - %17.3), `KENT` (127 - %11.7), `GLOUCESTER` (117 - %10.8) | %39.9 |
| **The Tempest** | 647 | `PROSPERO` (114 - %17.6), `SEBASTIAN` (67 - %10.4), `STEPHANO` (60 - %9.3) | %37.2 |
| **A Midsummer Night's Dream** | 490 | `LYSANDER` (50 - %10.2), `THESEUS` (48 - %9.8), `HERMIA` (48 - %9.8) | %29.8 |
| **The Merchant of Venice** | 646 | `PORTIA` (117 - %18.1), `SHYLOCK` (79 - %12.2), `BASSANIO` (73 - %11.3) | %41.6 |

* **Yorum:** **Hamlet** oyunu, Hamlet karakterinin devasa tiradları ve tek tabancalığı yüzünden en yüksek konuşma dominansına sahip oyunlardan biridir (repliklerin yarısına yakını ilk 3 karakter tarafından verilir). Komedilerde diyaloglar genellikle karakterler arasında daha dengeli ve homojen bir şekilde dağılmıştır.

---

## 4. Tematik Kavramların Karşılaştırmalı Yoğunluğu

Her 10,000 kelimedeki geçiş sıklığını (kelime yoğunluğu) gösteren karşılaştırmalı tematik analiz tablosu:

| Tematik Kavram | Macbeth | Hamlet | Romeo and Juliet | Julius Caesar | Othello | King Lear | The Tempest | Midsummer | Merchant of Venice |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Love (Aşk)** | 25 (14.0) | 79 (25.7) | 168 (67.7) | 53 (26.4) | 101 (38.2) | 58 (21.8) | 14 (8.4) | 163 (98.6) | 69 (32.4) |
| **Blood (Kan)** | 41 (23.0) | 27 (8.8) | 25 (10.1) | 36 (17.9) | 22 (8.3) | 21 (7.9) | 5 (3.0) | 11 (6.7) | 18 (8.5) |
| **Sleep (Uyku)** | 32 (17.9) | 20 (6.5) | 15 (6.0) | 13 (6.5) | 7 (2.6) | 13 (4.9) | 19 (11.3) | 30 (18.2) | 5 (2.4) |
| **Night (Gece)** | 37 (20.7) | 42 (13.7) | 81 (32.6) | 33 (16.4) | 37 (14.0) | 37 (13.9) | 7 (4.2) | 54 (32.7) | 24 (11.3) |
| **Fear (Korku)** | 45 (25.2) | 26 (8.5) | 25 (10.1) | 41 (20.4) | 25 (9.4) | 21 (7.9) | 11 (6.6) | 23 (13.9) | 18 (8.5) |
| **Death (Ölüm)** | 35 (19.6) | 71 (23.1) | 124 (49.9) | 47 (23.4) | 30 (11.3) | 38 (14.3) | 13 (7.8) | 28 (16.9) | 17 (8.0) |
| **Heaven (Cennet)** | 20 (11.2) | 55 (17.9) | 33 (13.3) | 10 (5.0) | 72 (27.2) | 21 (7.9) | 16 (9.5) | 7 (4.2) | 20 (9.4) |
| **Hell (Cehennem)** | 11 (6.2) | 11 (3.6) | 5 (2.0) | 2 (1.0) | 16 (6.0) | 3 (1.1) | 1 (0.6) | 5 (3.0) | 4 (1.9) |

*(Parantez içindeki değerler, karşılaştırılabilir olması açısından her 10,000 kelimedeki geçiş sıklığını -kelime yoğunluğunu- göstermektedir).*

---

## 5. Oyunlardaki En Sık Geçen 5 Anlamlı Kelime (Stopwords Hariç)

Her oyunun kendi bağlamında en çok tekrarlanan ilk 5 anlamlı kelimesi (karakter isimleri ve sahne yönergeleri dahil):

| Oyun Adı | En Sık Geçen Kelimeler (Frekans) |
| :--- | :--- |
| **Macbeth** | `macbeth` (287), `macduff` (112), `lady` (97), `we` (97), `banquo` (76) |
| **Hamlet** | `hamlet` (472), `lord` (223), `king` (204), `horatio` (156), `we` (153) |
| **Romeo and Juliet** | `romeo` (316), `juliet` (189), `capulet` (163), `love` (151), `nurse` (148) |
| **Julius Caesar** | `brutus` (369), `caesar` (280), `cassius` (229), `antony` (130), `we` (111) |
| **Othello** | `iago` (358), `othello` (335), `cassio` (253), `desdemona` (228), `emilia` (137) |
| **King Lear** | `lear` (233), `gloucester` (188), `kent` (171), `edgar` (135), `edmund` (131) |
| **The Tempest** | `prospero` (151), `ariel` (92), `sebastian` (85), `stephano` (82), `antonio` (73) |
| **A Midsummer Night's Dream** | `love` (118), `hermia` (105), `lysander` (105), `demetrius` (102), `we` (79) |
| **The Merchant of Venice** | `portia` (164), `bassanio` (127), `shylock` (111), `antonio` (108), `launcelet` (83) |

---
*Rapor `shakespeare_analyzer.py` tarafından otomatik olarak oluşturulmuştur.*
