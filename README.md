# 🏨 **ATMACA Team | BIL545 – İleri Veri Madenciliği Projesi**

# Otel Rezervasyonlarında İptal Riski: Rezervasyon Anında Öngörülebilir mi?

> BIL545 · Veri Madenciliğinde İleri Konular · 2026–2027 Güz · Üsküdar Üniversitesi
> Bu dosya Atmaca grubunun GitHub deposunun ana sayfasıdır ve her proje tesliminde güncellenir.

## Grup

| Üye | Öğrenci no |
|---|---|
| Melike Duygu YILDIRIM | 264312005 |
| Vildan ÇAP | 264329001 |
| Melisa LOTFIAZAR | 264312902 |
| WAIL ABDULRAQEB MOHAMMED NOMAN | 264312901 |

- **Grup adı:** ATMACA Team
- **İletişim sorumlusu:** Melike Duygu YILDIRIM – melikedyg@gmail.com
- **Grup tipi:** 4 kişi (+ Ek paket 1)

## Soru

Bir otel rezervasyonunun iptal edilip edilmeyeceği (iptal veya No-Show), rezervasyonun oluşturulduğu anda bilinen bilgilerle öngörülebilir mi? Bu soru, otelin fazla rezervasyon (overbooking), oda planlaması ve gelir yönetimi kararlarına yarar.

**Proje 2'de:** Proje 1'de kurduğumuz iptal modeli hangi rezervasyon kümelerinde, hangi olağandışı kayıtlarda ve hangi alt gruplarda zayıflıyor?

## Veri

| | |
|---|---|
| **Veri kümesi** | Hotel Booking Demand (Antonio, de Almeida ve Nunes, 2019) |
| **Kaynak** | Makale: https://doi.org/10.1016/j.dib.2018.11.126 · Kullandığımız birleşik dosya (H1 + H2, TidyTuesday kopyası): https://raw.githubusercontent.com/rfordatascience/tidytuesday/main/data/2020/2020-02-11/hotels.csv |
| **Lisans** | CC BY 4.0 |
| **Boyut** | 119.390 satır × 32 sütun (Resort Hotel 40.060, City Hotel 79.330; varış tarihi 1 Temmuz 2015 – 31 Ağustos 2017) |
| **Hedef değişken** | `is_canceled` (1 = iptal edildi veya No-Show, 0 = gerçekleşti); iptal oranı %37,04 |

**Verinin indirilmesi:** Veri bu depoda yoktur. Defter, veriyi yukarıdaki TidyTuesday adresinden `pd.read_csv(url)` ile her çalıştırmada kendisi indirir; ayrıca bir yükleme adımı gerekmez. Colab'ın internet erişimi olmalıdır.

## Depo yapısı

```
├── README.md
├── proje1/
│   └── BIL545_Proje1_Atmaca.ipynb
└── proje2/
    ├── BIL545_Proje2_Atmaca.ipynb
    └── proje2_gunluk.txt
```

Proje 1 defterinin ürettiği dosyalar (`HotelBooking_Weka.arff`, `bolum3_islemler.arff`, `bolum3_weka_apriori.txt`, `proje2_aktarim/`) defter çalıştırılınca yeniden oluşur. Veri içerdikleri için ARFF dosyaları ve `proje2_aktarim/p1_temiz_veri.csv` depoya konmamıştır.

## Çalıştırma

**Proje 1**

1. Defteri Colab'da açın: [Proje 1 Colab bağlantısı](https://colab.research.google.com/drive/1ZVkeHuCLl64__dy1KCLCgdyWX2nR1y4_#scrollTo=870bd5c7383c)
2. Veri ilk hücrelerde internetten otomatik indirilir; ek bir adım gerekmez.
3. **Çalışma Zamanı → Tümünü çalıştır.** Kütüphane sürümleri defterin ilk hücresinde yazdırılır; `mlxtend` 0.25.0 sürümüyle kurulur. Tüm defterin çalışması standart Colab makinesinde yaklaşık 1 saat 31 dk 43 sn. sürer (en uzun adım 2.1'deki model karşılaştırması).
4. 1.7 ve 3.4'teki ARFF dosyaları Colab'dan indirilir ve Weka 3.8 Explorer'da açılır; 3.4'te Weka Apriori ayrıca komut satırından da çalıştırılır.

**Proje 1 sunum videosu:** https://drive.google.com/file/d/1o716nHL3CTPog851tNR7boMembVdiM2v/view?usp=drive_link

**Proje 2**

1. Defteri Colab'da açın: [Proje 2 Colab bağlantısı](https://colab.research.google.com/drive/1yipVrtDrvt3IIPXG9SDK0x9Ik6AfFPjo)
2. Veri aynı adresten otomatik indirilir. **Çalışma Zamanı → Tümünü çalıştır.** Depodaki günlüğe göre bütün defter yaklaşık 1 saat 40 dk sürdü (en uzun adım, yaklaşık 24 dakika ile budama eğrisi ve alfa seçimi); süre makineye göre değişir.
3. Her uzun adımın saati, süresi ve sonucu hem ekrana hem `proje2_gunluk.txt` dosyasına yazılır. Depodaki dosya bu çalıştırmanın günlüğüdür.

**Proje 2 sunum videosu:** https://drive.google.com/file/d/1AJKGYGSrITrx7zguniRsUkL5p0Fi4XWg/view?usp=sharing

## Sonuç özeti

Sonuçlar ortalama ± standart sapma olarak verilmiştir; ana ölçüt iptal sınıfının F1 değeridir. Proje 1'de katmanlı 5 kat × 5 tekrar çapraz doğrulama (25 bölme) kullandık. Proje 2'de ana düzen gruplu 5 kat × 5 tekrardır; ek deneyler ilk 10 bölmede yapıldı.

### Proje 1 (vize)
- **Baseline:** Hep "iptal değil" diyen Dummy: F1 0,0000 ± 0,0000 (doğruluk 0,6296 ± 0,0000); hep "iptal" diyen Dummy: F1 0,5406 ± 0,0000. İlk model (lojistik regresyon): F1 0,6275 ± 0,0046.
- **En iyi model:** Rastgele orman (100 ağaç, `min_samples_leaf=2`, nadir One-Hot ön işleme, tek `Pipeline`): F1 0,7166 ± 0,0043, ROC-AUC 0,8890 ± 0,0020. k-NN'den farkı McNemar (p ≈ 1,6·10⁻³⁵) ve 5×2 ÇD t-testinde (p ≈ 3,7·10⁻⁵) anlamlı çıktı.
- **Sızıntı deneyi:** Doğru kurulum (ön işleme ve öznitelik seçimi `Pipeline` içinde) F1 0,4676 ± 0,0056; yanlış kurulum (bütün veride) F1 0,4664 ± 0,0053. Bu veride fark küçük çıktı, ama yanlış kurulumdaki skor test bilgisi içerdiği için geçerli kabul edilmedi.
- **Önemli bulgular:**
  - Satırların %26,80'i (31.994) başka bir satırın birebir kopyası. Kopyalar çıkarılınca rastgele ormanın F1'i 0,7163 ± 0,0055'ten 0,4571 ± 0,0036'ya, ROC-AUC'si 0,8893 ± 0,0015'ten 0,7939 ± 0,0010'a düşüyor; bu yüzden raporlanan skorları yeni rezervasyonlar için iyimser bir üst sınır olarak görüyoruz.
  - `reservation_status` ve `reservation_status_date` kesin sızıntı olduğu için, `booking_changes`, `assigned_room_type` ve `days_in_waiting_list` ise rezervasyondan sonra oluştuğu için modele alınmadı. Rezervasyon anında bilinip bilinmediği şüpheli `deposit_type` ve `country` eklenince F1 0,7769 ± 0,0050'ye çıkıyor; tahmin anını korumak için bu sütunları kullanmadık.
  - Birliktelik analizinde (Seçenek B) sonucu iptal olan 121 kural bulundu; Weka Apriori aynı eşiklerde aynı 121 kuralı aynı sayımlarla verdi. Veri küpünde City Hotel'in yüksek iptal oranının büyük kısmı acente (TA/TO) kanalından geliyor; yıl × kanal alt gruplarının 9'undan 2'sinde otel farkının yönü tersine dönüyor.

### Proje 2 (final)
- **Proje 1'den düzeltilenler:**
  - 18 girdisi aynı olan kayıtlar eğitim ve teste dağılmıyor (`GroupKFold`): F1 0,7166 ± 0,0043'ten 0,6485 ± 0,0192'ye, ROC-AUC 0,8890 ± 0,0020'den 0,8478 ± 0,0090'a indi.
  - Kopyasız verideki düşüş yalnız kopyalara bağlanmadı; iptal oranı da %37,04'ten %27,49'a iniyor.
  - Acente kodu boş TA/TO kayıtları "eksik" sayılınca sonuç değişmedi (fark −0,0006 ± 0,0031).
  - Budama eğrisi her ayar için ortalama ± std ile yeniden çizildi; alfa test katına bakmadan seçilince ağaç çok küçüldü, ama F1 belirgin artmadı (fark 0,0055 ± 0,0135).
  - Hangi sütunun ne zaman bilindiği tabloyla yazıldı; girdi listesi değişmedi.
- **Bölüm bulguları:**
  - **Kümeleme:** Seçtiğimiz beş sütunda en kararlı bölme k = 4 (ARI 0,977 ± 0,044; 5 farklı örneklemin 5'inde önde). Ama siluet düşük (0,287 ± 0,002) ve DBSCAN bu kümeleri bulmuyor; bunlar ayrı müşteri tipleri değil, okunur dört dilim.
  - **Aykırı gözlem:** Isolation Forest ile LOF az uyuşuyor (Spearman 0,330 ± 0,003). En aykırı 20 kaydın 19'u bize gerçek göründü. En aykırı %1'i silmek (F1 farkı −0,0023 ± 0,0038) ya da kayıtları işaretlemek (−0,0062 ± 0,0051) modeli iyileştirmedi.
  - **Alt grup:** 0,5 eşiğiyle model doğrudan kanalda iptallerin yalnız %16,5 ± 4,2'sini, TA/TO'da %58,7 ± 2,2'sini yakalıyor; doğrudan kanalda F1 (0,276 ± 0,060) hep "iptal" diyen baseline'ın (0,297 ± 0,021) altında; Portekiz ile diğer ülkeler arasındaki fark iadesiz kayıtlar çıkarılınca tersine dönüyor.
  - **Ek paket 1:** Küme etiketi (F1 farkı 0,0000 ± 0,0072), merkezlere uzaklık (−0,0143 ± 0,0052) ve kümeye ayrı model (+0,0003 ± 0,0051) F1'i belirgin artırmadı. Son dakika kümesinde model (F1 0,265 ± 0,093), hep "iptal" diyen baseline ile (0,260 ± 0,024) neredeyse aynı.
- **Tez yönü:** Kaçan iptal yanlış alarmdan 5 kat pahalı sayılırsa, maliyete göre seçilen eşik (0,17) kayıt başına maliyeti 0,882 ± 0,030'dan 0,474 ± 0,016'ya indiriyor. Model aynı, yalnız eşik değişiyor.
- **Sınırlılıklar:**
  - Veri iki Portekiz oteli ve 2015–2017 dönemi; zamana göre bölme yapılmadı.
  - Kopyaların grup rezervasyonu mu kayıt tekrarı mı olduğu, ülke bilgisinin de iptal edilen kayıtlarda doğru olup olmadığı bilinmiyor.
  - Bulgular birlikte değişimdir, neden göstermez; maliyet oranları varsayımdır.

## Katkı beyanı

### Proje 1

| Üye | Çalıştığı alt başlıklar | Yaptığı işler | Sunumda anlattığı alt başlık |
|---|---|---|---|
| **Melike Duygu YILDIRIM** | 1.1, 1.2, 1.3 | Veri künyesini hazırlama ve kaynak makaleyle karşılaştırma (kayıt sayıları, tarih aralığı, hedefin No-Show'u da kapsaması); keşifsel analiz kodu ve öznitelik künye tablosu (tip, ölçek, eksik oranı, farklı değer, sıfır oranı); yinelenen satırların ve olağan dışı değerlerin tespiti; tahmin anının belirlenmesi ve sızıntı riski olan sütunların sınıflandırılması; ham dosyadaki eksik kodlarının sayılması, eksiklik deseni grafikleri, MCAR/MAR/MNAR değerlendirmesi ve add_indicator deneyi; bu bölümlerin yorumları | 1.1, 1.2, 1.3 |
| **Vildan ÇAP** | 1.4, 1.5, 1.6, 1.7 | `agent` için dört kodlama yönteminin (standart One-Hot, nadir One-Hot, kat dışı hedef kodlama, bilerek yanlış hedef kodlama) aynı 25 bölmede karşılaştırılması; sızıntı deneyinin doğru (Pipeline içinde) ve yanlış (bütün veride) kurulumları ve hata çubuklu grafik; Dummy baseline'lar ve lojistik regresyonla ilk model, kopya satır kontrolü; Weka için ARFF dosyasının hazırlanması, Weka'da ZeroR ve J48'in 10 kat ÇD ile çalıştırılması ve Python'daki karar ağacıyla karşılaştırılması; bu bölümlerin yorumları | 1.4, 1.5, 1.6, 1.7 |
| **Melisa LOTFIAZAR** | 2.1, 2.2, 2.3, 2.4, 2.5 | Beş modelin (baseline, karar ağacı, k-NN, rastgele orman, gradyan artırma) aynı 25 bölmede karşılaştırılması, ortalama ± std tablosu ve kutu grafikleri, ölçüt seçiminin gerekçesi; kopya satır ve şüpheli sütun ek kontrolleri; karar ağacının `export_text` ile yorumu; `GridSearchCV.best_score_` ile iç içe ÇD karşılaştırması; McNemar ve 5×2 ÇD t-testi; seçim kuralının yazılması, seçilen modelin ve Proje 2 dosyalarının (`p1_hat.joblib`, `p1_protokol.json`) hazırlanması; bu bölümlerin yorumları | 2.1, 2.2, 2.3, 2.4, 2.5 |
| **WAIL ABDULRAQEB MOHAMMED NOMAN** | 3.1, 3.2, 3.3, 3.4, E1.1, E1.2, E1.3 | Veri küpünün kurulması (roll-up, drill-down) ve Simpson paradoksu kontrolü; B seçeneğinin gerekçesi, sayısal sütunların ayrıklaştırılması ve işlem tablosunun ARFF olarak kaydedilmesi; Apriori ile hedefe yönelik kuralların çıkarılması, güven/lift/Kulczynski karşılaştırması, nadir kategori analizi ve model önemiyle karşılaştırma; Weka Apriori ile kontrol; `ccp_alpha` budama eğrisi, rastgele ormanda doyum eğrisi (OOB ve test hatası), rastgele sütunla Gini ve permütasyon öneminin karşılaştırılması; bu bölümlerin yorumları | 3.1–3.4, E1.1–E1.3 |

**Not:** Tablodaki bölümler yalnızca iş bölümünü ve sunum paylaşımını gösteriyor; bütün bölümlerde dört üye de kod, analiz ve yorum aşamalarına katkıda bulundu. Katkılarımız GitHub commit geçmişimizle tutarlıdır.

### Proje 2

| Üye | Çalıştığı alt başlıklar ve işler | Sunumda anlattığı alt başlık |
|---|---|---|
| **Melike Duygu YILDIRIM** | **Bölüm 2 · Aykırı gözlem**<br>**2.1** Isolation Forest ve LOF ile aykırılık sıralaması; iki sıralamanın uyumu; z-skoru ve IQR ile karşılaştırma<br>**2.2** Sıra ortalamasına göre en aykırı 20 kaydın tek tek incelenmesi; her biri için veri hatası mı, gerçek mi kararı<br>**2.3** Aykırı kayıtları silmenin (ilk 20, %1, %5) ve işaretlemenin Proje 1 modeline etkisi; 5×2 testi<br>**Ortak bölüm · Tez yönü** Kaçan iptal ve yanlış alarmın maliyetine göre eşik; araştırma sorusu, gerekçe, gerekenler ve riskler | 2.1–2.3, tez yönü |
| **Vildan ÇAP** | **Ortak bölüm · Proje 1 düzeltmeleri** Benzer kayıtlar için gruplu doğrulama; rastgele, gruplu ve kopyasız düzenlerin karşılaştırılması; boş acente kodunun iki kodlaması; budama eğrisi ve eğitim katı içinde alfa seçimi; hangi sütunun ne zaman bilindiği<br>**Ek paket 1 · Kümeler ve sınıflandırma**<br>**E1.1** Proje 1 modelinin hatasının kümelere göre incelenmesi<br>**E1.2** Küme etiketinin ve merkezlere uzaklığın girdi olarak eklenmesi; F1'e katkısı ve 5×2 testi<br>**E1.3** Kümelere göre ayrı modeller ile tek modelin karşılaştırılması | Giriş, düzeltmeler, E1.1–E1.3 |
| **Melisa LOTFIAZAR** | **Bölüm 1 · Kümeleme**<br>**1.1** Hopkins istatistiği, rastgele ve karıştırılmış veriyle karşılaştırma; ölçeklemenin kümelere etkisi<br>**1.2** Kararlılık, dirsek ve siluet ile k seçimi; seçimin sütunlara, kopyalara ve örnekleme duyarlılığı<br>**1.3** k-ortalamalar, hiyerarşik kümeleme ve DBSCAN karşılaştırması<br>**1.4** Ölçeklenmemiş değerlerle küme profilleri; "bu kümeler gerçek mi?" sorusunun karıştırılmış veriyle sınanması | 1.1–1.4 |
| **WAIL ABDULRAQEB MOHAMMED NOMAN** | **Bölüm 3 · Alt grup analizi ve adillik**<br>**3.0** Mevsim, otel, kanal ve bölge alt gruplarının tanımlanması; kayıt sayıları ve iptal oranları<br>**3.1** Alt gruplarda hata oranları; hep "iptal" diyen baseline ile karşılaştırma; üç adillik ölçütü<br>**3.2** Farkların nedenleri (temsil, ölçüm, iadesiz kayıtlar, vekil hedef); TPR'yi ve FPR'yi eşitleyen bölge eşikleri<br>**Ortak bölüm · Model kartı ve sonuç** Model kartı, güvenilen ve az güvenilen sonuçlar, sınırlılıklar | 3.0–3.2, model kartı, sonuç |

## Yapay zekâ beyanı

**Proje 1:** Projede ChatGPT (OpenAI) ve Claude (Anthropic) kullanıldı: kod taslaklarını hazırlamak ve düzenlemek, defteri hatalara karşı gözden geçirmek, yöntemleri yönergeyle karşılaştırmak, açıklamaları daha anlaşılır yazmak ve sunuma hazırlanmak için. Yöntem kararları (tahmin anı, sızıntı riskli sütunlar, ölçüt, model seçim kuralı) grubumuza aittir; defter tarafımızdan çalıştırıldı ve Weka sonuçları tarafımızdan üretildi.

**Proje 2:** Proje 2'nin hazırlanmasında Claude (Anthropic) ve ChatGPT (OpenAI) araçlarından destek aldık. Proje 1 geri bildirimlerine yönelik düzeltmelerde, Bölüm 1'de (Kümeleme), Bölüm 2'de (Aykırı Gözlem), Bölüm 3'te (Alt Grup Analizi ve Adillik), Ek Paket 1'de (Kümeler ve Sınıflandırma) ve verilen tez yönünün geliştirilmesinde bu araçlardan yararlandık. Kodun yazılması, yöntem ve parametre seçeneklerinin değerlendirilmesi, yorumların, README'nin, sunumun ve konuşma notlarının ilk taslaklarının hazırlanması ve son kontroller bu araçların desteğiyle yapıldı.

Yöntem önerilerini, kodları ve deneysel sonuçları grup olarak değerlendirdik. Sonuçları defter çıktılarıyla karşılaştırarak kontrol ettik ve nihai yorumlarımızı oluşturduk.

## Kaynaklar

- Antonio, N., de Almeida, A. ve Nunes, L. (2017). *Predicting hotel booking cancellations to decrease uncertainty and increase revenue*. Tourism & Management Studies, 13(2), 25–39. https://doi.org/10.18089/tms.2017.13203
- Antonio, N., de Almeida, A. ve Nunes, L. (2019). *Hotel booking demand datasets*. Data in Brief, 22, 41–49. https://doi.org/10.1016/j.dib.2018.11.126
- Ben-Hur, A., Elisseeff, A. ve Guyon, I. (2002). *A stability based method for discovering structure in clustered data*. Pacific Symposium on Biocomputing, 7, 6–17.
- Breunig, M. M., Kriegel, H.-P., Ng, R. T. ve Sander, J. (2000). *LOF: Identifying density-based local outliers*. ACM SIGMOD, 93–104.
- Dietterich, T. G. (1998). *Approximate statistical tests for comparing supervised classification learning algorithms*. Neural Computation, 10(7), 1895–1923. https://doi.org/10.1162/089976698300017197
- Elkan, C. (2001). *The foundations of cost-sensitive learning*. IJCAI, 973–978.
- Frank, E., Hall, M. A. ve Witten, I. H. (2016). *The WEKA Workbench*. Online Appendix for "Data Mining: Practical Machine Learning Tools and Techniques" (4. baskı). Morgan Kaufmann.
- Han, J., Kamber, M. ve Pei, J. (2012). *Data Mining: Concepts and Techniques* (3. baskı). Morgan Kaufmann.
- Kaufman, S., Rosset, S., Perlich, C. ve Stitelman, O. (2012). *Leakage in data mining: Formulation, detection, and avoidance*. ACM Transactions on Knowledge Discovery from Data, 6(4), Makale 15. https://doi.org/10.1145/2382577.2382579
- Liu, F. T., Ting, K. M. ve Zhou, Z.-H. (2008). *Isolation forest*. IEEE ICDM, 413–422. https://doi.org/10.1109/ICDM.2008.17
- Mehrabi, N., Morstatter, F., Saxena, N., Lerman, K. ve Galstyan, A. (2021). *A survey on bias and fairness in machine learning*. ACM Computing Surveys, 54(6), Makale 115, 1–35. https://doi.org/10.1145/3457607
- Pedregosa, F. vd. (2011). *Scikit-learn: Machine learning in Python*. Journal of Machine Learning Research, 12, 2825–2830.
- Raschka, S. (2018). *MLxtend: Providing machine learning and data science utilities and extensions to Python's scientific computing stack*. Journal of Open Source Software, 3(24), 638. https://doi.org/10.21105/joss.00638
- TidyTuesday (2020-02-11). *Hotels* veri dosyası (Antonio vd. verisinin H1 + H2 birleşik kopyası). https://github.com/rfordatascience/tidytuesday/tree/main/data/2020/2020-02-11
- Wu, T., Chen, Y. ve Han, J. (2010). *Re-examination of interestingness measures in pattern mining: A unified framework*. Data Mining and Knowledge Discovery, 21, 371–397. https://doi.org/10.1007/s10618-009-0161-2
