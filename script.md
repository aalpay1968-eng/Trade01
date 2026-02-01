"Quantum Confluence" Algoritmik Ticaret Sistemi: Yüksek Olasýlýklý Piyasa Yapýsý ve Momentum Entegrasyonu Ýçin Kapsamlý Mimari Araþtýrma ve Yazýlým Spesifikasyonu
Yönetici Özeti ve Stratejik Vizyon
Finansal piyasalarda sürdürülebilir bir þekilde %70 üzerinde kazanma oraný (Win Rate), 2.0 üzerinde kâr faktörü (Profit Factor) ve %15 altýnda maksimum düþüþ (Max Drawdown) elde etmek, yalnýzca stokastik osilatörlerin veya hareketli ortalamalarýn basit kombinasyonlarýyla ulaþýlabilecek bir hedef deðildir. Bu metrikler, kurumsal düzeyde bir "Alpha" üretimini temsil eder ve piyasa mikroyapýsýnýn derinlemesine anlaþýlmasýný, çoklu zaman dilimi (MTF) analizini ve birbirinden baðýmsýz (unkorrele) sinyal mekanizmalarýnýn hibrit bir mimaride birleþtirilmesini zorunlu kýlar. Bu rapor, kullanýcý tarafýndan saðlanan "Smart Multi-Strategy System" (SmartMSS) ve "0024 V1.0 PSAR" kod tabanlarýnýn 1 güçlü yönlerini sentezleyen, literatürdeki en güncel "Smart Money Concepts" (SMC) 2 ve "Momentum Cascade" 1 teorileriyle desteklenen "Quantum Confluence" Ticaret Sistemi'nin (QCTS) geliþtirilmesi için nihai baþvuru kaynaðýdýr.
Analizler, saðlanan SmartMSS scriptindeki "Oylama/Entegrasyon" mantýðýnýn, varyansý düþürmek için kritik olduðunu; 0024 V1.0 PSAR scriptindeki volatilite tabanlý filtrelemenin ise trend takibi için vazgeçilmez bir omurga sunduðunu göstermektedir. QCTS, bu iki yapýyý "Modüler Durum Makinesi" (Modular State Machine) mimarisinde birleþtirerek, piyasayý üç boyutta (Trend, Momentum, Likidite) analiz eden ve yalnýzca tüm vektörlerin hizalandýðý "yüksek kesinlikli" anlarda iþlem açan bir sistem olarak tasarlanmýþtýr. Bu rapor, Pine Script v6 kullanýlarak bu sistemin nasýl inþa edileceðini, matematiksel formülasyonlarýný ve kodlama mantýðýný en ince detayýna kadar açýklamaktadýr.

1. Teorik Çerçeve ve Stratejik Sentez
Baþarýlý bir algoritmik sistem, piyasanýn rastgele yürüyüþ (random walk) teorisi ile trend sürekliliði arasýndaki gri alanda çalýþýr. Ýstenilen %70+ kazanma oranýna ulaþmak için sistemin, piyasa gürültüsünü (noise) filtrelemesi ve yalnýzca kurumsal para akýþýnýn (Smart Money) belirgin olduðu anlarda tetiklenmesi gerekmektedir.
1.1 Hibritleþme Gerekliliði: SmartMSS ve PSAR Entegrasyonu
Mevcut literatür ve saðlanan belgeler incelendiðinde, iki farklý strateji yaklaþýmýnýn birleþmesi gerektiði ortaya çýkmaktadýr:
1. Konsensüs Tabanlý Karar Mekanizmasý (SmartMSS Mirasý): SmartMSS scripti 1, "Çoðunluk Oylamasý" (Majority Voting) veya "Aðýrlýklý Oylama" (Weighted Voting) gibi entegrasyon yöntemleri kullanýr. Bu, tek bir indikatörün (örneðin RSI) baþarýsýz olduðu durumlarda (aþýrý satým bölgesinde trendin devam etmesi gibi), diðer modüllerin (FVG veya Trend MOMO) sinyali doðrulamasýný saðlar. Araþtýrmalar, bu tür "Ensemble" (topluluk) yöntemlerinin, tekil stratejilere göre model sapmasýný (bias) azalttýðýný ve kazanma oranýný stabilize ettiðini göstermektedir.4
2. Dinamik Takip ve Volatilite Uyumu (PSAR Mirasý): 0024 V1.0 PSAR scripti 1, Parabolic SAR indikatörünü ana tetikleyici olarak kullanýr. PSAR, doðasý gereði fiyatý takip eden ve zamanla hýzlanan bir yapýdadýr, bu da kârý koruma (locking in profit) konusunda üstündür. Ancak yatay piyasalarda çok fazla "whipsaw" (hatalý sinyal) üretir. Bu nedenle, PSAR'ýn SmartMSS içindeki filtrelerle (ADX, Volatilite Eþiði) birleþtirilmesi zorunludur.
1.2 "Akýllý Para" (SMC) ve Likidite Mühendisliði
Profit Factor > 2.0 hedefi, iþlemlerin "Ucuzluk" (Discount) bölgelerinde alýnýp "Pahalý" (Premium) bölgelerde satýlmasýný gerektirir. Standart indikatörler genellikle gecikmelidir (lagging). Buna karþýlýk, Smart Money Concepts (SMC) ve Fair Value Gaps (FVG) 2, fiyatýn dengesizlik (imbalance) bölgelerine tepki vermesini bekler. QCTS, SmartMSS içindeki FVG modülünü 1 geliþtirerek, sadece bir FVG oluþumunu deðil, bu boþluðun "mitigasyonunu" (fiyatýn boþluða geri dönüp tepki vermesini) bekleyen bir giriþ mantýðý kurgulayacaktýr. Bu, stop seviyelerinin daha dar tutulmasýný ve dolayýsýyla Risk/Ödül (R:R) oranýnýn artýrýlmasýný saðlar.

2. Mevcut Kod Tabaný ve Teknoloji Analizi
Yazýlýmýn temelini oluþturacak olan SmartMSS ve 0024 V1.0 PSAR scriptlerinin detaylý analizi, hangi fonksiyonlarýn korunacaðýný, hangilerinin optimize edileceðini ve hangi eksikliklerin giderileceðini belirlemek için kritiktir.

2.1 SmartMSS (Smart Multi-Strategy System) Analizi
1

Bu script, modüler yapýsý sayesinde son derece esnektir.
* Güçlü Yönleri:
o Entegrasyon Mantýðý: "Momentum Cascade", "Majority Voting" gibi seçenekler, piyasa koþullarýna göre stratejinin agresifliðini ayarlamaya olanak tanýr.
o Çoklu Strateji Havuzu: RSI Divergence, Trend MOMO, FVG Positioning gibi 8 farklý stratejiyi içinde barýndýrýr.
o Görselleþtirme: Dashboard (Performans Tablosu) ve Sinyal Sayacý, stratejinin anlýk durumunu izlemek için mükemmeldir.
* Geliþtirilmesi Gereken Alanlar:
o Risk yönetimi sabit ATR çarpanlarýna dayanmaktadýr. Drawdown'ý %15 altýnda tutmak için, sermaye eðrisine (equity curve) duyarlý dinamik pozisyon büyüklüðü eklenmelidir.

2.2 0024 V1.0 PSAR (PSAR+SmartSMS Full) Analizi
1

Bu script, trend takibi ve filtreleme konusunda özelleþmiþtir.
* Güçlü Yönleri:
o Filtreleme Katmanlarý: Osilatör filtresi, Ana Trend (EMA) filtresi ve RSI Diverjansý gibi katmanlar, PSAR sinyallerinin kalitesini artýrýr.
o Görsel Hata Ayýklama: PSAR baþlangýç noktalarýný ve trend durumunu renklendirmesi, görsel backtest analizi için yararlýdýr.
* Geliþtirilmesi Gereken Alanlar:
o Giriþ sinyalleri bazen çok geç (trendin ortasýnda) gelebilmektedir. SMC mantýðý ile birleþtirilerek giriþlerin daha erken yapýlmasý saðlanmalýdýr.

3. "Quantum Confluence" Sistem Mimarisi
Yeni yazýlým, //@version=6 standardýnda, nesne tabanlý (object-oriented) bir yaklaþýmla tasarlanacaktýr. Sistem, dört ana "Motor" (Engine) ve bunlarý yöneten bir "Merkezi Karar Birimi" (Core Logic Unit) üzerine kurulacaktýr.
3.1 Modül A: Trend ve Rejim Tespit Motoru (The Regime Engine)
Piyasa durumunu (Trending, Ranging, Volatile) belirlemek, hangi alt stratejilerin aktif edileceðini seçmek için ilk adýmdýr.
Mantýksal Kurgu:
* Çoklu Zaman Dilimi (MTF) EMA Analizi: Fiyatýn 200 periyotluk EMA'nýn üzerinde olmasý "Boða", altýnda olmasý "Ayý" rejimi olarak tanýmlanýr. Ayrýca, EMA 20 ve EMA 50'nin birbirine göre konumu trendin gücünü (Momentum) belirler.7
* ADX Filtresi: Trendin gücünü ölçmek için ADX (Average Directional Index) kullanýlýr. SmartMSS içindeki mantýk korunarak, ADX > 20 deðeri trend stratejilerinin (PSAR, MOMO) aktifleþmesi için ön koþul, ADX < 20 deðeri ise "Mean Reversion" (Ortalamaya Dönüþ) stratejilerinin (RSI, Stokastik) aðýrlýk kazanmasý için kullanýlýr.9
* Volatilite Bandý: Bollinger Bantlarý Geniþliði (BBW) kullanýlarak "Sýkýþma" (Squeeze) bölgeleri tespit edilir. Düþük volatilite dönemlerinde (Squeeze), kopuþ (Breakout) stratejileri için hazýrlýk yapýlýr.
Tablo 1: Piyasa Rejimi Sýnýflandýrma Matrisi
RejimGöstergelerAktif StratejilerHedef R:RGüçlü TrendADX > 30, Fiyat > EMA200, PSAR UyumluPSAR Takibi, Pullback, FVG Devamlýlýk1:3 ve üzeriZayýf Trend20 < ADX < 30, Fiyat > EMA200Momentum Cascade, RSI Diverjans1:2Yatay (Range)ADX < 20, Fiyat EMA200 etrafýndaRSI Reversion, Destek/Direnç Dönüþleri1:1.5Yüksek VolatiliteATR > SMA(ATR, 20) * 1.5Ýþlem Yok veya Çok Düþük Risk-3.2 Modül B: Akýllý Para ve Yapýsal Giriþ Motoru (The SMC Engine)
Kâr faktörünü yükseltmek için giriþlerin "keskin niþancý" hassasiyetinde olmasý gerekir. Bu modül, SmartMSS ve 0024 scriptlerindeki yapýlarý SMC prensipleriyle 3 birleþtirir.
Mantýksal Kurgu:
* Fair Value Gap (FVG) Tespiti: 3 mumluk formasyonlarda, 1. mumun fitili ile 3. mumun fitili arasýnda boþluk kalmasý durumudur.
o Yazýlým Talimatý: box çizim fonksiyonlarý kullanýlarak FVG alanlarý grafikte görselleþtirilmeli ve fiyat bu alana geri döndüðünde (retest) sinyal üretilmelidir. FVG'nin "Mitigated" (doldurulmuþ) olup olmadýðý takip edilmeli, doldurulan kutular silinmeli veya rengi soluklaþtýrýlmalýdýr.6
* Likidite Temizliði (Liquidity Sweep): Fiyatýn önemli bir "Swing Low" seviyesini ihlal edip (fitil atýp) tekrar üzerinde kapanýþ yapmasý durumudur. Bu, güçlü bir "Stop Hunt" sinyalidir ve yüksek olasýlýklý bir dönüþ iþaretidir.10
o Kodlama Detayý: ta.pivotlow fonksiyonu ile geçmiþ pivotlar saklanmalý ve anlýk fiyatýn bu seviyeleri ihlal edip etmediði kontrol edilmelidir.
3.3 Modül C: Momentum ve Osilatör Motoru (The Momentum Engine)
Bu modül, zamanlamayý optimize eder. Fiyat doðru bölgede (SMC) ve doðru trendde (Rejim) olsa bile, momentumun desteklemediði bir giriþ baþarýsýz olabilir.
Mantýksal Kurgu:
* RSI Diverjansý (Geliþmiþ): SmartMSS içindeki pivot tabanlý diverjans mantýðý 1 korunacaktýr. Fiyat yeni bir dip yaparken RSI'ýn daha yüksek bir dip yapmasý (Pozitif Uyumsuzluk), giriþ için güçlü bir teyittir.
* Momentum Cascade: SmartMSS içindeki bu özel modül, birden fazla momentum indikatörünün (RSI, MFI, Stokastik) sýralý olarak tetiklenmesini ifade eder. Bu, "çýð etkisi" yaratarak güçlü bir hareketin baþladýðýný teyit eder.
* Hacim Teyidi: Fiyat artarken hacmin de artmasý (veya düþüþlerde hacmin artmasý), hareketin "Smart Money" tarafýndan desteklendiðini gösterir. Hacim osilatörleri veya OBV (On Balance Volume) entegrasyonu bu modülde yer alacaktýr.11
3.4 Modül D: Sinyal Entegrasyon ve Oylama (The Integration Core)
Bu, sistemin beynidir. SmartMSS scriptindeki oylama mantýðý 1, daha sofistike bir "Aðýrlýklý Puanlama" (Weighted Scoring) sistemine dönüþtürülecektir.
Puanlama Algoritmasý:
Her bir alt stratejiden gelen sinyal, tarihsel baþarýsýna göre bir aðýrlýk puaný alýr. Ýþlem emri, toplam puan belirli bir eþiði (Threshold) geçtiðinde verilir.
* EMA Trend Uyumu: +2 Puan
* PSAR Dönüþü: +1 Puan
* SMC FVG Retest: +3 Puan (Yüksek Önem)
* RSI Diverjansý: +2 Puan
* Hacim Patlamasý: +1 Puan
Karar Mantýðý:
* Toplam Puan >= 5: AL/SAT Emri Gönder.
* Toplam Puan 7+: "Güçlü Sinyal" (Pozisyon Büyüklüðünü %25 Artýr).
* Toplam Puan < 5: Ýþlem Yok.
Bu mekanizma, tek bir indikatörün ürettiði hatalý sinyalleri filtreleyerek Win Rate'i %70 seviyesinde tutmayý hedefler.

4. Risk Yönetimi ve Sermaye Koruma Protokolleri
Kullanýcýnýn talep ettiði "Max Drawdown %15 altý" kriteri, stratejinin en hassas kýsmýdýr. Bu hedefe ulaþmak için "sabit lot" veya "sabit kontrat" mantýðý terk edilmeli, yerine "Dinamik Risk Modellemesi" getirilmelidir.
4.1 Volatilite Bazlý Pozisyon Boyutlandýrma (ATR Sizing)
Sistem, her iþlemde sermayenin sabit bir yüzdesini (örneðin %1) riske atmalýdýr. Stop Loss mesafesi volatilitiye (ATR) göre deðiþtiði için, pozisyon büyüklüðü de buna göre ayarlanmalýdýr.12

$$\text{Pozisyon Büyüklüðü} = \frac{\text{Toplam Sermaye} \times \text{Risk \%}}{\text{ATR} \times \text{Stop Çarpaný}}$$
Yazýlým Talimatý:
Kod içerisinde strategy.entry fonksiyonunun qty parametresi, yukarýdaki formüle göre dinamik olarak hesaplanmalýdýr. atr(14) deðeri kullanýlarak, volatilite arttýðýnda pozisyon küçültülmeli, volatilite azaldýðýnda büyütülmelidir.
4.2 Dinamik Trailing Stop (Süren Stop) Mekanizmasý
Kâr Faktörünü > 2.0 yapmak için kazanan iþlemlerin (winners) uzun süre tutulmasý gerekir. 0024 scriptindeki 1 ve literatürdeki 15 PSAR tabanlý trailing stop mantýðý kullanýlacaktýr.
* Adým 1 (Hard Stop): Giriþ anýnda ATR tabanlý (örneðin 2x ATR) sabit bir Stop Loss konur.
* Adým 2 (Break-Even): Fiyat, giriþ fiyatýndan 1.5x ATR kadar kâra geçtiðinde, Stop Loss seviyesi giriþ fiyatýna (Break-Even) çekilir. Bu, "Risk-Free Trade" (Risksiz Ýþlem) durumuna geçiþi saðlar ve kazanma oranýný psikolojik olarak destekler.
* Adým 3 (Trailing): Fiyat 2x ATR kâra ulaþtýðýnda, PSAR noktalarý veya ATR Trailing Stop (Chandelier Exit) devreye girer ve fiyatý takip eder.
4.3 Drawdown Frenleme (Circuit Breaker)
Eðer strateji, belirlenen bir dönemde (örneðin 1 hafta) kümülatif olarak %5 drawdown yaþarsa, sistem "Defansif Mod"a geçer. Bu modda:
1. Risk oraný yarýya indirilir (örneðin %1'den %0.5'e).
2. Giriþ için gereken "Oylama Eþiði" (Threshold) yükseltilir (örneðin 5 puandan 6 puana).
Bu mekanizma, kötü piyasa koþullarýnda sermaye erimesini yavaþlatarak %15 sýnýrýný korur.12

5. Yazýlým Hazýrlama Talimatlarý ve Uygulama Planý (Pine Script v6)
Aþaðýdaki bölümler, geliþtiricinin (veya AI kodlama asistanýnýn) "Quantum Confluence" stratejisini oluþtururken izlemesi gereken adým adým talimatlarý içerir. Kod yapýsý, SmartMSS scriptinin iskeleti üzerine inþa edilmeli, ancak 0024 scriptinin hesaplama mantýðý ile zenginleþtirilmelidir.
Bölüm 5.1: Baþlangýç ve Girdi Ayarlarý (Setup & Inputs)
Kodun baþlangýcýnda, kullanýcýya esneklik saðlayan gruplandýrýlmýþ girdiler tanýmlanmalýdýr. SmartMSS scriptindeki yapý korunmalý, yeni özellikler eklenmelidir.

Pine Script

//@version=6
strategy("Quantum Confluence System", overlay=true, initial_capital=10000, default_qty_type=strategy.cash, currency=currency.USD, commission_type=strategy.commission.percent, commission_value=0.1)

// --- GRUP 1: STRATEJÝ SEÇÝMÝ VE AÐIRLIKLANDIRMA ---
// Kullanýcý hangi modüllerin oylamaya katýlacaðýný seçebilmelidir.
bool use_psar = input.bool(true, "PSAR Trend Modülü", group="Strateji Modülleri")
bool use_smc  = input.bool(true, "SMC (FVG/Likidite) Modülü", group="Strateji Modülleri")
bool use_rsi  = input.bool(true, "RSI Diverjans Modülü", group="Strateji Modülleri")
bool use_momo = input.bool(true, "Momentum Cascade Modülü", group="Strateji Modülleri")

// --- GRUP 2: RÝSK YÖNETÝMÝ (KRÝTÝK) ---
float risk_per_trade = input.float(1.0, "Ýþlem Baþýna Risk (%)", step=0.1, group="Risk Yönetimi")
float max_dd_limit   = input.float(15.0, "Max Drawdown Limiti (%)", group="Risk Yönetimi")
float atr_mult_sl    = input.float(2.0, "Stop Loss ATR Çarpaný", group="Risk Yönetimi")
float atr_mult_tp    = input.float(4.0, "Take Profit ATR Çarpaný", group="Risk Yönetimi") // Yüksek R:R için


Bölüm 5.2: Ýndikatör Hesaplama Mantýðý (Core Logic)
Geliþtirici, aþaðýdaki fonksiyonlarý ayrý ayrý tanýmlamalý ve ana döngüde çaðýrmalýdýr.
1. Trend ve PSAR Hesaplamasý:
0024 scriptinden 1 PSAR mantýðýný alýn. Ancak, PSAR'ýn yalnýzca EMA 200 ile uyumlu olduðunda sinyal üretmesini saðlayan bir koþul ekleyin.
* Talimat: ta.sar(0.02, 0.02, 0.2) kullanýn. trend_direction deðiþkeni, close > ema200 ise 1, deðilse -1 olmalýdýr. PSAR sinyali, trend_direction ile ayný yöndeyse geçerli sayýlmalýdýr.
2. SMC ve FVG Fonksiyonu:
FVG tespiti için özel bir fonksiyon yazýn.
* Talimat: high < low (Bullish FVG) ve low > high (Bearish FVG) koþullarýný tarayýn. FVG oluþtuðunda bir box çizin. Fiyat bu kutuya tekrar girdiðinde (mitigation) ve o mumun kapanýþý kutunun yönünde olduðunda signal_smc tetiklenmelidir. Bu, "SmartMSS" scriptinde olmayan, eklenmesi gereken yeni bir yetenektir.5
3. RSI Diverjans ve Momentum:
SmartMSS scriptindeki bullCond_rsi ve bearCond_rsi deðiþkenlerini kullanýn.1
* Geliþtirme: RSI periyodunu, kýsa vadeli iþlemler için 14 yerine 9 olarak test edin (backtest optimizasyonu için input olarak býrakýn).17 Momentum Cascade için, Hacim (Volume) SMA'sýnýn %150 üzerine çýktýðý anlarý volume_spike olarak tanýmlayýn.
Bölüm 5.3: Puanlama ve Giriþ Algoritmasý (Scoring Engine)
Tüm sinyalleri toplayan ve iþlem kararýný veren merkezi bloktur.

Pine Script

// Puanlama Deðiþkenleri
var float long_score = 0.0
var float short_score = 0.0

long_score := 0.0
short_score := 0.0

// Puanlama Mantýðý
if use_psar and psar_long_condition
    long_score += 1.5
if use_smc and fvg_bullish_retest
    long_score += 3.0 // SMC'ye daha yüksek aðýrlýk
if use_rsi and rsi_bull_div
    long_score += 2.0
if use_momo and momentum_bullish
    long_score += 1.0
if trend_up_strong (ADX > 25)
    long_score += 1.5

// Eþik Deðeri (Threshold)
float entry_threshold = input.float(5.0, "Giriþ Ýçin Gerekli Puan")

bool open_long = long_score >= entry_threshold
bool open_short = short_score >= entry_threshold


Bölüm 5.4: Çýkýþ ve Pozisyon Yönetimi (Exit & Management)
Win rate ve Profit Factor hedefleri burada belirlenir. strategy.exit fonksiyonu, SmartMSS scriptindeki basit yapýdan daha karmaþýk olmalýdýr.
* Talimat:
o Pozisyon açýldýðý anda stop_loss ve take_profit seviyelerini belirleyin ve strategy.exit ile gönderin.
o Her mum kapanýþýnda, strategy.position_size kontrolü yapýn. Eðer pozisyon kârdaysa ve kâr > 1.5 ATR ise, strategy.exit komutunu güncelleyerek Stop Loss'u giriþ fiyatýna (Entry Price) çekin (Trailing Stop Activation).
o Zaman Bazlý Çýkýþ (Time Decay): Eðer bir pozisyon 20 bar boyunca ne stop ne de TP olduysa ve kârda deðilse, pozisyonu kapatýn. Bu, sermayenin ölü iþlemlerde kilitli kalmasýný önler ve Profit Factor'ü artýrýr.
Bölüm 5.5: Görselleþtirme ve Dashboard
Kullanýcý deneyimi için SmartMSS scriptindeki 1 table yapýsýný kullanýn.
* Tablo Ýçeriði:
o Anlýk Puan (Score).
o Aktif Modüller (Hangi stratejiler "AL" diyor?).
o Anlýk Win Rate ve Profit Factor (Backtest süresi boyunca).
o Mevcut Drawdown.
o SMC Durumu (Aktif FVG var mý?).

6. Optimizasyon ve Backtest Stratejisi
Yazýlým tamamlandýðýnda, TradingView "Strategy Tester" kullanýlarak aþaðýdaki parametrelerin optimize edilmesi gerekmektedir. Kullanýcýnýn belirttiði hedeflere ulaþmak için önerilen baþlangýç deðerleri þunlardýr:
Tablo 2: Önerilen Optimizasyon Parametreleri

ParametreBaþlangýç DeðeriAralýðýAmaçRSI Periyodu97 - 14Kýsa vadeli dönüþleri yakalamak.17ATR Çarpaný (SL)2.01.5 - 3.0Piyasa gürültüsüne göre stop mesafesini ayarlamak.SMC FVG Derinliði3 Bar1 - 5 BarFVG tespit hassasiyetini ayarlamak.Oylama Eþiði5.04.0 - 7.0Ýþlem sýklýðý ile kazanma oraný arasýndaki dengeyi bulmak.Sonuç ve Tavsiyeler
"Quantum Confluence" sistemi, kullanýcýnýn talep ettiði yüksek performans metriklerine ulaþmak için gerekli olan matematiksel titizliðe ve stratejik derinliðe sahiptir. SmartMSS ve 0024 V1.0 PSAR scriptlerinin kodlarý, yukarýda belirtilen "Modüler Entegrasyon" planý çerçevesinde birleþtirildiðinde, ortaya çýkan yazýlým:
1. SMC ile hassas giriþ yapacak,
2. PSAR ve Trend modülleriyle trendi sonuna kadar sürecek,
3. Oylama Sistemi ile hatalý sinyalleri filtreleyecektir.
Bu rapor, yazýlýmýn geliþtirilmesi için gerekli tüm mantýksal þemayý ve kodlama yönergelerini saðlamaktadýr. Geliþtirici, bu planý adým adým uygulayarak TradingView üzerinde kurumsal kalitede bir strateji inþa edebilir.



//@version=6
strategy("Smart Multi-Strategy System", shorttitle="SmartMSS", overlay=true, pyramiding=1, default_qty_type=strategy.percent_of_equity, default_qty_value=10, initial_capital=10000, commission_type=strategy.commission.percent, commission_value=0.1)

// ==================== GLOBAL SETTINGS ====================
string main_group = "Main Settings"
timeframe_input = input.timeframe("", "Timeframe", tooltip="If empty, uses current timeframe", group=main_group)
use_timeframe = timeframe_input == "" ? timeframe.period : timeframe_input

// TEST MODE SELECTION
test_mode = input.string("Integrated Test", "Test Mode", options=["Integrated Test", "Individual Strategy Test"], tooltip="Integrated: All active strategies together\nIndividual: Only selected strategy", group=main_group)

// Individual strategy selection
individual_strategy = input.string("RSI Divergence", "Strategy for Individual Test", options=["RSI Divergence", "Trend Following MOMO", "FVG Positioning", "Scalping PullBack", "Accurate Swing Trading", "Smart Money Setup", "Breakout Finder", "Scalping Swing Tool"], group=main_group)

// INTEGRATION METHOD SELECTION
integration_method = input.string("Momentum Cascade", "Integration Logic", options=["Majority Voting", "Weighted Voting", "Strong Confirmation", "Fast Response", "Conservative", "Momentum Cascade", "Smart Adaptive", "Trend Hunter", "Precision Entry", "Hybrid Intelligence"], tooltip="Choose integration method", group=main_group)

signal_threshold = input.int(3, "Majority Threshold", minval=1, maxval=8, tooltip="Minimum strategies for majority", group=main_group)

// Performance Table
show_performance = input.bool(true, "Performance Table", group=main_group)
show_signal_count = input.bool(true, "Show Signal Counter", group=main_group)

// ==================== STRATEGY ACTIVATION ====================
string strat_group = "Strategy Selection"
enable_rsi_div = input.bool(true, "RSI Divergence (Strong)", group=strat_group)
enable_trend_momo = input.bool(true, "Trend Following MOMO (Strong)", group=strat_group)
enable_fvg = input.bool(true, "FVG Positioning (Strong)", group=strat_group)
enable_scalp_pb = input.bool(true, "Scalping PullBack (Strong)", group=strat_group)
enable_acc_swing = input.bool(true, "Accurate Swing Trading", group=strat_group)
enable_smc = input.bool(false, "Smart Money Setup", group=strat_group)
enable_breakout = input.bool(false, "Breakout Finder", group=strat_group)
enable_scalp_swing = input.bool(false, "Scalping Swing Tool", group=strat_group)

// ==================== VISUAL SETTINGS ====================
string visual_group = "Visual Settings"
show_ema_ribbon = input.bool(true, "Show EMA Ribbon", group=visual_group)
show_pac_channel = input.bool(true, "Show PAC Channel", group=visual_group)
show_support_resistance = input.bool(true, "Show Support/Resistance", group=visual_group)
show_trend_background = input.bool(false, "Trend Background Color", group=visual_group)
show_individual_signals = input.bool(true, "Individual Signals", group=visual_group)
show_integrated_signals = input.bool(true, "Integrated Signals", group=visual_group)

// ==================== CORE INDICATORS ====================
ema8 = ta.ema(close, 8)
ema21 = ta.ema(close, 21)
ema34 = ta.ema(close, 34)
ema89 = ta.ema(close, 89)
ema200 = ta.ema(close, 200)

pacC = ta.ema(close, 34)
pacL = ta.ema(low, 34)
pacU = ta.ema(high, 34)

atr = ta.atr(14)

// ==================== STRATEGY 1: RSI DIVERGENCE ====================
string rsi_group = "RSI Divergence Settings"
len_rsi = input.int(9, "RSI Period", minval=1, group=rsi_group)
lbR_rsi = input.int(3, "Pivot Lookback Right", group=rsi_group)
lbL_rsi = input.int(1, "Pivot Lookback Left", group=rsi_group)
takeProfitRSILevel = input.int(80, "Take Profit RSI Level", minval=70, group=rsi_group)

rsi = ta.rsi(close, len_rsi)
plFound = not na(ta.pivotlow(rsi, lbL_rsi, lbR_rsi))
phFound = not na(ta.pivothigh(rsi, lbL_rsi, lbR_rsi))

oscHL = plFound and rsi[lbR_rsi] > ta.valuewhen(plFound, rsi[lbR_rsi], 1)
priceLL = plFound and low[lbR_rsi] < ta.valuewhen(plFound, low[lbR_rsi], 1)
bullCond_rsi = enable_rsi_div and priceLL and oscHL

oscLH = phFound and rsi[lbR_rsi] < ta.valuewhen(phFound, rsi[lbR_rsi], 1)
priceHH = phFound and high[lbR_rsi] > ta.valuewhen(phFound, high[lbR_rsi], 1)
bearCond_rsi = enable_rsi_div and priceHH and oscLH

rsi_exit_long = ta.crossover(rsi, takeProfitRSILevel)
rsi_exit_short = ta.crossunder(rsi, 100 - takeProfitRSILevel)

// ==================== STRATEGY 2: TREND FOLLOWING MOMO ====================
isUptrend = ema8 >= ema21
isDowntrend = ema8 <= ema21
trendChanging = ta.cross(ema8, ema21)

buy_momo = enable_trend_momo and trendChanging and isUptrend
sell_momo = enable_trend_momo and trendChanging and isDowntrend

// ==================== STRATEGY 3: FVG POSITIONING ====================
string fvg_group = "FVG Settings"
atrMulti_fvg = input.float(0.25, "ATR Multiplier", step=0.25, group=fvg_group)
lookback_fvg = input.int(20, "Lookback Period", group=fvg_group)

atr_threshold = ta.atr(200) * atrMulti_fvg

fvg_up = low > high[2] and close[1] > high[2] and (low - high[2]) > atr_threshold
fvg_down = high < low[2] and close[1] < low[2] and (low[2] - high) > atr_threshold

recentLow = ta.lowest(low, lookback_fvg)
recentHigh = ta.highest(high, lookback_fvg)

buy_fvg = enable_fvg and fvg_up and close > ema200
sell_fvg = enable_fvg and fvg_down and close < ema200

// ==================== STRATEGY 4: SCALPING PULLBACK ====================
string scalp_pb_group = "Scalping PullBack Settings"
lookback_pb = input.int(3, "Pullback Lookback", minval=1, group=scalp_pb_group)

TrendDirection_pb = ema89 > ema200 and pacL > ema200 ? 1 : ema89 < ema200 and pacU < ema200 ? -1 : 0

pacExitU_pb = open < pacU and close > pacU and ta.barssince(close < pacC) <= lookback_pb
pacExitL_pb = open > pacL and close < pacL and ta.barssince(close > pacC) <= lookback_pb

buy_scalp_pb = enable_scalp_pb and TrendDirection_pb == 1 and pacExitU_pb
sell_scalp_pb = enable_scalp_pb and TrendDirection_pb == -1 and pacExitL_pb

// ==================== STRATEGY 5: ACCURATE SWING TRADING ====================
string acc_swing_group = "Accurate Swing Settings"
no_swing = input.int(3, "Swing Period", group=acc_swing_group)

res_swing = ta.highest(high, no_swing)
sup_swing = ta.lowest(low, no_swing)
tsl_swing = close > res_swing[1] ? sup_swing : close < sup_swing[1] ? res_swing : close

buy_acc_swing = enable_acc_swing and ta.crossover(close, tsl_swing)
sell_acc_swing = enable_acc_swing and ta.crossunder(close, tsl_swing)

// ==================== STRATEGY 6: SMART MONEY CONCEPT ====================
string smc_group = "SMC Settings"
PP_smc = input.int(2, "Pivot Period", minval=2, group=smc_group)

ph_smc = ta.pivothigh(high, PP_smc, PP_smc)
pl_smc = ta.pivotlow(low, PP_smc, PP_smc)

buy_smc = enable_smc and not na(pl_smc) and close > ema200
sell_smc = enable_smc and not na(ph_smc) and close < ema200

// ==================== STRATEGY 7: BREAKOUT FINDER ====================
string breakout_group = "Breakout Settings"
prd_break = input.int(5, "Period", minval=2, group=breakout_group)

ph_break = ta.pivothigh(prd_break, prd_break)
pl_break = ta.pivotlow(prd_break, prd_break)

bullish_breakout = enable_breakout and not na(ph_break) and close > high[prd_break]
bearish_breakout = enable_breakout and not na(pl_break) and close < low[prd_break]

// ==================== STRATEGY 8: SCALPING SWING TOOL ====================
string scalp_swing_group = "Scalping Swing Settings"
HiLoLen_ss = input.int(10, "PAC Length", minval=2, group=scalp_swing_group)

pacC_ss = ta.ema(close, HiLoLen_ss)
pacL_ss = ta.ema(low, HiLoLen_ss)
pacU_ss = ta.ema(high, HiLoLen_ss)

pacExitU_ss = open < pacU_ss and close > pacU_ss
pacExitL_ss = open > pacL_ss and close < pacL_ss

buy_scalp_swing = enable_scalp_swing and pacExitU_ss and ema89 > ema200
sell_scalp_swing = enable_scalp_swing and pacExitL_ss and ema89 < ema200

// ==================== SIGNAL AGGREGATION ====================
buy_signals = (bullCond_rsi ? 1 : 0) + (buy_momo ? 1 : 0) + (buy_fvg ? 1 : 0) + (buy_scalp_pb ? 1 : 0) + (buy_acc_swing ? 1 : 0) + (buy_smc ? 1 : 0) + (bullish_breakout ? 1 : 0) + (buy_scalp_swing ? 1 : 0)

sell_signals = (bearCond_rsi ? 1 : 0) + (sell_momo ? 1 : 0) + (sell_fvg ? 1 : 0) + (sell_scalp_pb ? 1 : 0) + (sell_acc_swing ? 1 : 0) + (sell_smc ? 1 : 0) + (bearish_breakout ? 1 : 0) + (sell_scalp_swing ? 1 : 0)

// Weighted Scoring
weight_rsi = 3.0
weight_momo = 3.0
weight_fvg = 2.5
weight_scalp_pb = 2.5
weight_acc_swing = 2.0
weight_smc = 1.5
weight_breakout = 1.0
weight_scalp_swing = 1.5

weighted_buy_score = (bullCond_rsi ? weight_rsi : 0) + (buy_momo ? weight_momo : 0) + (buy_fvg ? weight_fvg : 0) + (buy_scalp_pb ? weight_scalp_pb : 0) + (buy_acc_swing ? weight_acc_swing : 0) + (buy_smc ? weight_smc : 0) + (bullish_breakout ? weight_breakout : 0) + (buy_scalp_swing ? weight_scalp_swing : 0)

weighted_sell_score = (bearCond_rsi ? weight_rsi : 0) + (sell_momo ? weight_momo : 0) + (sell_fvg ? weight_fvg : 0) + (sell_scalp_pb ? weight_scalp_pb : 0) + (sell_acc_swing ? weight_acc_swing : 0) + (sell_smc ? weight_smc : 0) + (bearish_breakout ? weight_breakout : 0) + (sell_scalp_swing ? weight_scalp_swing : 0)

// Major strategies
major_buy = bullCond_rsi and buy_momo and buy_fvg and buy_scalp_pb
major_sell = bearCond_rsi and sell_momo and sell_fvg and sell_scalp_pb

// Early signals
early_buy = (bullCond_rsi and buy_momo) or (bullCond_rsi and buy_fvg) or (buy_momo and buy_fvg) or (buy_momo and buy_scalp_pb) or (buy_fvg and buy_scalp_pb)
early_sell = (bearCond_rsi and sell_momo) or (bearCond_rsi and sell_fvg) or (sell_momo and sell_fvg) or (sell_momo and sell_scalp_pb) or (sell_fvg and sell_scalp_pb)

// Volatility and Momentum
volatility = ta.stdev(close, 20) / ta.sma(close, 20) * 100
is_high_volatility = volatility > 3.0
is_low_volatility = volatility < 1.5

momentum_strength = ta.rsi(close, 14)
strong_momentum_up = momentum_strength > 60 and momentum_strength < 80
strong_momentum_down = momentum_strength < 40 and momentum_strength > 20

// Trend strength
plus_dm = high - high[1] > 0 ? math.max(high - high[1], 0) : 0
minus_dm = low[1] - low > 0 ? math.max(low[1] - low, 0) : 0
atr_14 = ta.atr(14)
plus_di = ta.sma(plus_dm, 14) / atr_14 * 100
minus_di = ta.sma(minus_dm, 14) / atr_14 * 100
trend_strength = math.abs(plus_di - minus_di)
strong_trend = trend_strength > 25

// ==================== INTEGRATION LOGIC ====================
integrated_buy = false
integrated_sell = false

if integration_method == "Majority Voting"
    integrated_buy := buy_signals >= signal_threshold
    integrated_sell := sell_signals >= signal_threshold

else if integration_method == "Weighted Voting"
    weighted_threshold = 6.0
    alternative_buy = early_buy and ema8 > ema21
    alternative_sell = early_sell and ema8 < ema21
    integrated_buy := weighted_buy_score >= weighted_threshold or alternative_buy
    integrated_sell := weighted_sell_score >= weighted_threshold or alternative_sell

else if integration_method == "Strong Confirmation"
    integrated_buy := major_buy
    integrated_sell := major_sell

else if integration_method == "Fast Response"
    integrated_buy := buy_signals >= 2
    integrated_sell := sell_signals >= 2

else if integration_method == "Conservative"
    conservative_threshold = 4
    trend_confirm_buy = ema8 > ema21 and ema21 > ema89
    trend_confirm_sell = ema8 < ema21 and ema21 < ema89
    integrated_buy := buy_signals >= conservative_threshold and trend_confirm_buy
    integrated_sell := sell_signals >= conservative_threshold and trend_confirm_sell

else if integration_method == "Momentum Cascade"
    // OPTIMIZED: Simplified for Amazon-like moves
    // Strategy: Early detection with minimal confirmation
    
    cascade_buy = buy_signals >= 2  // Just 2 strategies enough
    cascade_sell = sell_signals >= 2
    
    // Relaxed momentum (very wide range)
    momentum_ok_buy = momentum_strength > 50  // Above neutral
    momentum_ok_sell = momentum_strength < 50  // Below neutral
    
    // Volume optional (OR logic)
    volume_boost = volume > ta.sma(volume, 20) * 1.1
    
    // Multiple entry paths (OR logic for maximum signals)
    integrated_buy := (cascade_buy and momentum_ok_buy) or (early_buy and volume_boost) or (cascade_buy and volume_boost)
    integrated_sell := (cascade_sell and momentum_ok_sell) or (early_sell and volume_boost) or (cascade_sell and volume_boost)

else if integration_method == "Smart Adaptive"
    adaptive_threshold = is_high_volatility ? 2 : is_low_volatility ? 4 : 3
    if is_high_volatility
        integrated_buy := weighted_buy_score >= 5.0 or early_buy
        integrated_sell := weighted_sell_score >= 5.0 or early_sell
    else
        integrated_buy := buy_signals >= adaptive_threshold
        integrated_sell := sell_signals >= adaptive_threshold

else if integration_method == "Trend Hunter"
    trend_up = ema8 > ema21 and close > ema89
    trend_down = ema8 < ema21 and close < ema89
    hunter_buy = (early_buy or buy_signals >= 2) and trend_up and momentum_strength > 45
    hunter_sell = (early_sell or sell_signals >= 2) and trend_down and momentum_strength < 55
    bullish_candle = close > open and (close - open) > (high - low) * 0.5
    bearish_candle = close < open and (open - close) > (high - low) * 0.5
    integrated_buy := hunter_buy or (early_buy and trend_up and bullish_candle)
    integrated_sell := hunter_sell or (early_sell and trend_down and bearish_candle)

else if integration_method == "Precision Entry"
    precision_buy = ((bullCond_rsi and buy_momo) or (bullCond_rsi and buy_fvg) or (buy_momo and buy_fvg)) and buy_signals >= 3
    precision_sell = ((bearCond_rsi and sell_momo) or (bearCond_rsi and sell_fvg) or (sell_momo and sell_fvg)) and sell_signals >= 3
    trend_ok_buy = ema8 > ema21 and momentum_strength > 50
    trend_ok_sell = ema8 < ema21 and momentum_strength < 50
    near_support = math.abs(close - recentLow) / close < 0.03
    near_resistance = math.abs(close - recentHigh) / close < 0.03
    integrated_buy := precision_buy and trend_ok_buy and (near_support or not is_high_volatility)
    integrated_sell := precision_sell and trend_ok_sell and (near_resistance or not is_high_volatility)

else if integration_method == "Hybrid Intelligence"
    base_score = weighted_buy_score
    momentum_bonus = strong_momentum_up ? 2.0 : momentum_strength > 50 ? 1.0 : 0
    trend_bonus = strong_trend and plus_di > minus_di ? 1.5 : 0
    early_bonus = early_buy ? 1.0 : 0
    hybrid_buy_score = base_score + momentum_bonus + trend_bonus + early_bonus
    hybrid_sell_score = weighted_sell_score + (strong_momentum_down ? 2.0 : momentum_strength < 50 ? 1.0 : 0) + (strong_trend and minus_di > plus_di ? 1.5 : 0) + (early_sell ? 1.0 : 0)
    hybrid_threshold = is_high_volatility ? 8.0 : is_low_volatility ? 10.0 : 9.0
    integrated_buy := hybrid_buy_score >= hybrid_threshold
    integrated_sell := hybrid_sell_score >= hybrid_threshold

strong_buy = major_buy
strong_sell = major_sell

// Signal Quality
signal_quality_buy = 0.0
signal_quality_sell = 0.0

if integrated_buy
    signal_quality_buy := buy_signals * 10.0
    signal_quality_buy := signal_quality_buy + (major_buy ? 20.0 : 0)
    signal_quality_buy := signal_quality_buy + (strong_momentum_up ? 15.0 : 0)
    signal_quality_buy := signal_quality_buy + (strong_trend ? 10.0 : 0)
    signal_quality_buy := signal_quality_buy + (ema8 > ema21 and ema21 > ema89 ? 10.0 : 0)

if integrated_sell
    signal_quality_sell := sell_signals * 10.0
    signal_quality_sell := signal_quality_sell + (major_sell ? 20.0 : 0)
    signal_quality_sell := signal_quality_sell + (strong_momentum_down ? 15.0 : 0)
    signal_quality_sell := signal_quality_sell + (strong_trend ? 10.0 : 0)
    signal_quality_sell := signal_quality_sell + (ema8 < ema21 and ema21 < ema89 ? 10.0 : 0)

signal_quality = math.max(signal_quality_buy, signal_quality_sell)

// ==================== VISUAL ELEMENTS ====================
plot(show_ema_ribbon and true ? ema8 : na, "EMA8", color=color.new(color.green, 0), linewidth=1)
plot(show_ema_ribbon and true ? ema21 : na, "EMA21", color=color.new(color.blue, 0), linewidth=1)
plot(show_ema_ribbon and true ? ema89 : na, "EMA89", color=color.new(color.orange, 0), linewidth=2)
plot(show_ema_ribbon and true ? ema200 : na, "EMA200", color=color.new(color.red, 0), linewidth=2)

p1 = plot(show_pac_channel and true ? pacU : na, "PAC Upper", color=color.new(color.gray, 70), linewidth=1)
p2 = plot(show_pac_channel and true ? pacL : na, "PAC Lower", color=color.new(color.gray, 70), linewidth=1)
p3 = plot(show_pac_channel and true ? pacC : na, "PAC Mid", color=color.new(color.yellow, 0), linewidth=1)
fill(p1, p2, color=color.new(color.gray, 90))

plot(show_support_resistance and true ? recentHigh : na, "Resistance", color=color.new(color.red, 50), style=plot.style_stepline, linewidth=1)
plot(show_support_resistance and true ? recentLow : na, "Support", color=color.new(color.green, 50), style=plot.style_stepline, linewidth=1)

trend_bg_color = show_trend_background ? (ema8 > ema21 and ema21 > ema89 ? color.new(color.green, 95) : ema8 < ema21 and ema21 < ema89 ? color.new(color.red, 95) : na) : na
bgcolor(trend_bg_color)

// Individual Signals
plotshape(show_individual_signals and bullCond_rsi, "RSI Buy", shape.circle, location.belowbar, color.new(color.green, 30), size=size.tiny, text="RSI")
plotshape(show_individual_signals and buy_momo, "MOMO Buy", shape.circle, location.belowbar, color.new(color.green, 40), size=size.tiny, text="MM")
plotshape(show_individual_signals and buy_fvg, "FVG Buy", shape.circle, location.belowbar, color.new(color.green, 50), size=size.tiny, text="FVG")
plotshape(show_individual_signals and buy_scalp_pb, "ScalpPB Buy", shape.circle, location.belowbar, color.new(color.green, 60), size=size.tiny, text="SPB")

plotshape(show_individual_signals and bearCond_rsi, "RSI Sell", shape.circle, location.abovebar, color.new(color.red, 30), size=size.tiny, text="RSI")
plotshape(show_individual_signals and sell_momo, "MOMO Sell", shape.circle, location.abovebar, color.new(color.red, 40), size=size.tiny, text="MM")
plotshape(show_individual_signals and sell_fvg, "FVG Sell", shape.circle, location.abovebar, color.new(color.red, 50), size=size.tiny, text="FVG")
plotshape(show_individual_signals and sell_scalp_pb, "ScalpPB Sell", shape.circle, location.abovebar, color.new(color.red, 60), size=size.tiny, text="SPB")

// Integrated Signals
plotshape(show_integrated_signals and integrated_buy, "Integrated Buy", shape.triangleup, location.belowbar, color.new(color.lime, 0), size=size.small)
plotshape(show_integrated_signals and integrated_sell, "Integrated Sell", shape.triangledown, location.abovebar, color.new(color.red, 0), size=size.small)
plotshape(show_integrated_signals and strong_buy, "Strong Buy", shape.triangleup, location.belowbar, color.new(color.aqua, 0), size=size.normal, text="STRONG")
plotshape(show_integrated_signals and strong_sell, "Strong Sell", shape.triangledown, location.abovebar, color.new(color.fuchsia, 0), size=size.normal, text="STRONG")

// ==================== STRATEGY EXECUTION ====================
if test_mode == "Integrated Test"
    if integrated_buy or strong_buy
        strategy.entry("Long", strategy.long, comment="Integrated Buy")
    if integrated_sell or strong_sell or (strategy.position_size > 0 and rsi_exit_long)
        strategy.close("Long", comment="Integrated Exit")
    if strategy.position_size > 0
        stop_loss = strategy.position_avg_price - (2 * atr)
        take_profit = strategy.position_avg_price + (3 * atr)
        strategy.exit("Exit", "Long", stop=stop_loss, limit=take_profit)

else if test_mode == "Individual Strategy Test"
    if individual_strategy == "RSI Divergence"
        if bullCond_rsi
            strategy.entry("Long", strategy.long, comment="RSI Buy")
        if bearCond_rsi or rsi_exit_long
            strategy.close("Long", comment="RSI Exit")
    else if individual_strategy == "Trend Following MOMO"
        if buy_momo
            strategy.entry("Long", strategy.long, comment="MOMO Buy")
        if sell_momo
            strategy.close("Long", comment="MOMO Exit")
    else if individual_strategy == "FVG Positioning"
        if buy_fvg
            strategy.entry("Long", strategy.long, comment="FVG Buy")
        if sell_fvg
            strategy.close("Long", comment="FVG Exit")
    else if individual_strategy == "Scalping PullBack"
        if buy_scalp_pb
            strategy.entry("Long", strategy.long, comment="ScalpPB Buy")
        if sell_scalp_pb
            strategy.close("Long", comment="ScalpPB Exit")
    else if individual_strategy == "Accurate Swing Trading"
        if buy_acc_swing
            strategy.entry("Long", strategy.long, comment="Swing Buy")
        if sell_acc_swing
            strategy.close("Long", comment="Swing Exit")
    else if individual_strategy == "Smart Money Setup"
        if buy_smc
            strategy.entry("Long", strategy.long, comment="SMC Buy")
        if sell_smc
            strategy.close("Long", comment="SMC Exit")
    else if individual_strategy == "Breakout Finder"
        if bullish_breakout
            strategy.entry("Long", strategy.long, comment="Breakout Buy")
        if bearish_breakout
            strategy.close("Long", comment="Breakout Exit")
    else if individual_strategy == "Scalping Swing Tool"
        if buy_scalp_swing
            strategy.entry("Long", strategy.long, comment="ScalpSwing Buy")
        if sell_scalp_swing
            strategy.close("Long", comment="ScalpSwing Exit")

// ==================== PERFORMANCE DASHBOARD ====================
var table perfTable = table.new(position.top_right, 2, 12, border_width=1, border_color=color.gray, frame_color=color.new(color.blue, 70), frame_width=2)

if show_performance and barstate.islast
    test_info = test_mode == "Integrated Test" ? integration_method : individual_strategy
    table.cell(perfTable, 0, 0, "Performance", bgcolor=color.new(color.blue, 70), text_color=color.white, text_size=size.normal)
    table.cell(perfTable, 1, 0, "Value", bgcolor=color.new(color.blue, 70), text_color=color.white, text_size=size.normal)
    table.cell(perfTable, 0, 1, "Test Mode", text_size=size.small)
    table.cell(perfTable, 1, 1, test_mode, text_size=size.small)
    table.cell(perfTable, 0, 2, test_mode == "Integrated Test" ? "Integration" : "Strategy", text_size=size.small)
    table.cell(perfTable, 1, 2, test_info, text_size=size.small)
    profit_pct = (strategy.netprofit / strategy.initial_capital) * 100
    profit_color = strategy.netprofit > 0 ? color.new(color.green, 80) : color.new(color.red, 80)
    table.cell(perfTable, 0, 3, "Net Profit", text_size=size.small)
    table.cell(perfTable, 1, 3, str.tostring(profit_pct, "#.##") + "%\n(" + str.tostring(strategy.netprofit, "#,###") + "$)", bgcolor=profit_color, text_size=size.small)
    table.cell(perfTable, 0, 4, "Total Trades", text_size=size.small)
    table.cell(perfTable, 1, 4, str.tostring(strategy.closedtrades), text_size=size.small)
    table.cell(perfTable, 0, 5, "Win / Loss", text_size=size.small)
    table.cell(perfTable, 1, 5, str.tostring(strategy.wintrades) + " / " + str.tostring(strategy.losstrades), text_size=size.small)
    win_rate = strategy.closedtrades > 0 ? (strategy.wintrades / strategy.closedtrades) * 100 : 0
    wr_color = win_rate >= 60 ? color.new(color.green, 80) : win_rate >= 50 ? color.new(color.yellow, 80) : color.new(color.red, 80)
    table.cell(perfTable, 0, 6, "Win Rate", text_size=size.small)
    table.cell(perfTable, 1, 6, str.tostring(win_rate, "#.##") + "%", bgcolor=wr_color, text_size=size.small)
    pf = strategy.grossprofit / math.max(strategy.grossloss, 1)
    pf_color = pf >= 2 ? color.new(color.green, 80) : pf >= 1.5 ? color.new(color.yellow, 80) : color.new(color.red, 80)
    table.cell(perfTable, 0, 7, "Profit Factor", text_size=size.small)
    table.cell(perfTable, 1, 7, str.tostring(pf, "#.##"), bgcolor=pf_color, text_size=size.small)
    max_dd_pct = (strategy.max_drawdown / strategy.initial_capital) * 100
    table.cell(perfTable, 0, 8, "Max Drawdown", text_size=size.small)
    table.cell(perfTable, 1, 8, str.tostring(max_dd_pct, "#.##") + "%", bgcolor=color.new(color.red, 80), text_size=size.small)
    avg_trade = strategy.closedtrades > 0 ? strategy.netprofit / strategy.closedtrades : 0
    avg_trade_pct = (avg_trade / strategy.initial_capital) * 100
    table.cell(perfTable, 0, 9, "Avg Trade", text_size=size.small)
    table.cell(perfTable, 1, 9, str.tostring(avg_trade_pct, "#.##") + "%", text_size=size.small)
    avg_win = strategy.wintrades > 0 ? strategy.grossprofit / strategy.wintrades : 0
    avg_loss = strategy.losstrades > 0 ? strategy.grossloss / strategy.losstrades : 0
    sharpe_approx = avg_loss > 0 ? avg_win / avg_loss : 0
    table.cell(perfTable, 0, 10, "Sharpe (approx)", text_size=size.small)
    table.cell(perfTable, 1, 10, str.tostring(sharpe_approx, "#.##"), text_size=size.small)
    if test_mode == "Integrated Test"
        table.cell(perfTable, 0, 11, "Active Strategies", text_size=size.small)
        active_count = (enable_rsi_div ? 1 : 0) + (enable_trend_momo ? 1 : 0) + (enable_fvg ? 1 : 0) + (enable_scalp_pb ? 1 : 0) + (enable_acc_swing ? 1 : 0) + (enable_smc ? 1 : 0) + (enable_breakout ? 1 : 0) + (enable_scalp_swing ? 1 : 0)
        table.cell(perfTable, 1, 11, str.tostring(active_count) + " / 8", text_size=size.small)
    else
        table.cell(perfTable, 0, 11, "Test Type", text_size=size.small)
        table.cell(perfTable, 1, 11, "Individual", text_size=size.small)

// ==================== LIVE SIGNAL PANEL ====================
var table liveSignalTable = table.new(position.bottom_right, 2, 9, border_width=2, border_color=color.white, frame_color=color.new(color.purple, 60), frame_width=2)

if barstate.islast
    current_signal = integrated_buy ? "BUY" : integrated_sell ? "SELL" : strategy.position_size > 0 ? "LONG OPEN" : strategy.position_size < 0 ? "SHORT OPEN" : "WAIT"
    signal_strength = strong_buy or strong_sell ? "STRONG" : integrated_buy or integrated_sell ? "MEDIUM" : buy_signals >= 2 or sell_signals >= 2 ? "WEAK" : "NONE"
    should_close_long = strategy.position_size > 0 and (integrated_sell or rsi_exit_long)
    should_close_short = strategy.position_size < 0 and (integrated_buy or rsi_exit_short)
    header_color = strong_buy ? color.new(color.aqua, 50) : strong_sell ? color.new(color.fuchsia, 50) : integrated_buy ? color.new(color.green, 60) : integrated_sell ? color.new(color.red, 60) : color.new(color.gray, 70)
    table.cell(liveSignalTable, 0, 0, "LIVE SIGNAL", bgcolor=header_color, text_color=color.white, text_size=size.large)
    table.cell(liveSignalTable, 1, 0, current_signal, bgcolor=header_color, text_color=color.white, text_size=size.large)
    table.cell(liveSignalTable, 0, 1, "Test Mode", text_size=size.small)
    table.cell(liveSignalTable, 1, 1, test_mode == "Integrated Test" ? "Integrated" : "Individual", text_size=size.small)
    if test_mode == "Integrated Test"
        table.cell(liveSignalTable, 0, 2, "Integration", text_size=size.small)
        table.cell(liveSignalTable, 1, 2, integration_method, text_size=size.small)
    else
        table.cell(liveSignalTable, 0, 2, "Strategy", text_size=size.small)
        table.cell(liveSignalTable, 1, 2, individual_strategy, text_size=size.small)
    strength_text = signal_strength
    if integrated_buy or integrated_sell
        strength_text := strength_text + " (" + str.tostring(signal_quality, "#") + "/100)"
    strength_color = strong_buy or strong_sell ? color.new(color.orange, 70) : integrated_buy or integrated_sell ? color.new(color.yellow, 80) : color.new(color.gray, 85)
    table.cell(liveSignalTable, 0, 3, "Signal Strength", text_size=size.normal)
    table.cell(liveSignalTable, 1, 3, strength_text, bgcolor=strength_color, text_size=size.normal)
    if test_mode == "Integrated Test"
        buy_color = buy_signals >= signal_threshold ? color.new(color.green, 75) : color.new(color.gray, 90)
        table.cell(liveSignalTable, 0, 4, "BUY Signals", text_size=size.small)
        if integration_method == "Weighted Voting"
            table.cell(liveSignalTable, 1, 4, str.tostring(weighted_buy_score, "#.#") + " / 6.0", bgcolor=buy_color, text_size=size.small)
        else
            table.cell(liveSignalTable, 1, 4, str.tostring(buy_signals) + " / " + str.tostring(signal_threshold), bgcolor=buy_color, text_size=size.small)
        sell_color = sell_signals >= signal_threshold ? color.new(color.red, 75) : color.new(color.gray, 90)
        table.cell(liveSignalTable, 0, 5, "SELL Signals", text_size=size.small)
        if integration_method == "Weighted Voting"
            table.cell(liveSignalTable, 1, 5, str.tostring(weighted_sell_score, "#.#") + " / 6.0", bgcolor=sell_color, text_size=size.small)
        else
            table.cell(liveSignalTable, 1, 5, str.tostring(sell_signals) + " / " + str.tostring(signal_threshold), bgcolor=sell_color, text_size=size.small)
    else
        table.cell(liveSignalTable, 0, 4, "-", text_size=size.small)
        table.cell(liveSignalTable, 1, 4, "-", text_size=size.small)
        table.cell(liveSignalTable, 0, 5, "-", text_size=size.small)
        table.cell(liveSignalTable, 1, 5, "-", text_size=size.small)
    position_text = strategy.position_size > 0 ? "LONG (" + str.tostring(strategy.position_size, "#.####") + ")" : strategy.position_size < 0 ? "SHORT (" + str.tostring(math.abs(strategy.position_size), "#.####") + ")" : "NO POSITION"
    position_color = strategy.position_size > 0 ? color.new(color.green, 80) : strategy.position_size < 0 ? color.new(color.red, 80) : color.new(color.gray, 90)
    table.cell(liveSignalTable, 0, 6, "Position", text_size=size.small)
    table.cell(liveSignalTable, 1, 6, position_text, bgcolor=position_color, text_size=size.small)
    if strategy.position_size != 0
        current_pl = close - strategy.position_avg_price
        current_pl_pct = (current_pl / strategy.position_avg_price) * 100
        pl_color = current_pl > 0 ? color.new(color.green, 80) : color.new(color.red, 80)
        table.cell(liveSignalTable, 0, 7, "Open P&L", text_size=size.small)
        table.cell(liveSignalTable, 1, 7, str.tostring(current_pl_pct, "#.##") + "%", bgcolor=pl_color, text_size=size.small)
    else
        table.cell(liveSignalTable, 0, 7, "Open P&L", text_size=size.small)
        table.cell(liveSignalTable, 1, 7, "-", text_size=size.small)
    next_action = strong_buy ? "STRONG BUY!" : strong_sell ? "STRONG SELL!" : integrated_buy and strategy.position_size == 0 ? "Buy Entry" : integrated_sell and strategy.position_size == 0 ? "Sell Entry" : should_close_long ? "Close Long" : should_close_short ? "Close Short" : strategy.position_size != 0 ? "Hold" : "Wait for Signal"
    action_color = strong_buy or strong_sell ? color.new(color.yellow, 60) : integrated_buy or integrated_sell ? color.new(color.blue, 75) : should_close_long or should_close_short ? color.new(color.orange, 75) : color.new(color.gray, 85)
    table.cell(liveSignalTable, 0, 8, "Recommendation", text_size=size.normal, text_color=color.white)
    table.cell(liveSignalTable, 1, 8, next_action, bgcolor=action_color, text_size=size.normal, text_color=color.white)

// ==================== SIGNAL COUNTER ====================
var table signalTable = table.new(position.middle_right, 3, 5, border_width=1, border_color=color.gray, frame_color=color.new(color.orange, 70), frame_width=2)

if show_signal_count and barstate.islast
    table.cell(signalTable, 0, 0, "Signal Counter", bgcolor=color.new(color.orange, 70), text_color=color.white, text_size=size.small)
    table.cell(signalTable, 1, 0, "BUY", bgcolor=color.new(color.green, 70), text_color=color.white, text_size=size.small)
    table.cell(signalTable, 2, 0, "SELL", bgcolor=color.new(color.red, 70), text_color=color.white, text_size=size.small)
    table.cell(signalTable, 0, 1, "Active Signals", text_size=size.small)
    table.cell(signalTable, 1, 1, str.tostring(buy_signals), bgcolor=buy_signals >= signal_threshold ? color.new(color.green, 80) : na, text_size=size.small)
    table.cell(signalTable, 2, 1, str.tostring(sell_signals), bgcolor=sell_signals >= signal_threshold ? color.new(color.red, 80) : na, text_size=size.small)
    table.cell(signalTable, 0, 2, "Threshold", text_size=size.small)
    table.cell(signalTable, 1, 2, str.tostring(signal_threshold), text_size=size.small)
    table.cell(signalTable, 2, 2, str.tostring(signal_threshold), text_size=size.small)
    table.cell(signalTable, 0, 3, "Status", text_size=size.small)
    buy_status = buy_signals >= signal_threshold ? "Active" : "Inactive"
    sell_status = sell_signals >= signal_threshold ? "Active" : "Inactive"
    table.cell(signalTable, 1, 3, buy_status, text_size=size.small)
    table.cell(signalTable, 2, 3, sell_status, text_size=size.small)
    table.cell(signalTable, 0, 4, "Strong Signal", text_size=size.small)
    table.cell(signalTable, 1, 4, strong_buy ? "STRONG" : "", bgcolor=strong_buy ? color.new(color.aqua, 70) : na, text_size=size.small)
    table.cell(signalTable, 2, 4, strong_sell ? "STRONG" : "", bgcolor=strong_sell ? color.new(color.fuchsia, 70) : na, text_size=size.small)

// ==================== ALERTS ====================
alertcondition(integrated_buy, "Integrated Buy Signal", "Integrated BUY signal")
alertcondition(integrated_sell, "Integrated Sell Signal", "Integrated SELL signal")
alertcondition(strong_buy, "Strong Buy Signal", "STRONG BUY signal")
alertcondition(strong_sell, "Strong Sell Signal", "STRONG SELL signal")


// @version= 5
// ==================== HÝBRÝT STRATEJÝ V3 ====================
// YENÝ ADI: 0024 V1.0 PSAR
//
// 1. ANA SÝNYAL: Parabolic SAR (PSAR)
// 2. FÝLTRE GRUBU A (PSAR): 
//    - Osilatör, Ana Trend (EMA), RSI Diverjansý, Hacim Diverjansý
//
// 3. FÝLTRE GRUBU B (SmartSMS): 
//    - 10 Alt-Strateji (HTF, ADX, Vol Spike, vb.)
//    - 11 Entegrasyon Modu (Eþik, Aðýrlýklý, Çoðunluk, vb.)
//
// 4. YENÝ KONTROL: "Use SmartSMS Filter" ayarý, Grup B'yi AÇAR veya KAPATIR.
// ==========================================================

strategy("0024 V1.0 PSAR",
 shorttitle="PSAR+SmartSMS Full",
 overlay=true,
 pyramiding=1,
 default_qty_type=strategy.percent_of_equity,
 default_qty_value=25,
 initial_capital=10000,
 commission_type=strategy.commission.percent,
 commission_value=0.075,
 max_bars_back=5000,
 max_lines_count = 200, 
 max_labels_count = 200)

// ==========================================================
// BÖLÜM 1: SmartSMS (0022 V.2.4) VERÝ GÝRÝÞLERÝ VE FONKSÝYONLARI
// ==========================================================

// ==================== DMI/ADX MANUEL HESAPLAMA FONKSÝYONU ====================
f_dmi(high_series, low_series, close_series, len, adxLen) =>
    up = ta.change(high_series)
    down = -ta.change(low_series)
    plusDM = na(up) ? na : (up > down and up > 0 ? up : 0)
    minusDM = na(down) ? na : (down > up and down > 0 ? down : 0)
    manual_tr = math.max(high_series - low_series, math.abs(high_series - nz(close_series[1])), math.abs(low_series - nz(close_series[1])))
    rmaTR = ta.rma(manual_tr, len)
    plusDI = 100 * ta.rma(plusDM, len) / rmaTR
    minusDI = 100 * ta.rma(minusDM, len) / rmaTR
    dx_val = (plusDI + minusDI == 0) ? 0 : math.abs(plusDI - minusDI) / (plusDI + minusDI)
    adx = ta.rma(100 * dx_val, adxLen)
    [plusDI, minusDI, adx]

// ==================== VERÝ KAYNAÐI AYARLARI ====================
string   data_group = "=== Veri Kaynagi Ayarlari ==="
string   default_ticker = "Mevcut Grafik"
ticker_input = input.string(default_ticker, "4. Analiz Edilecek Hisse", options=[
 "Mevcut Grafik", "INTC", "AMD", "QQQ", "AMZN", "AAPL", "GOOGL", "SMCI", "MSTR", "TSLA",
 "ARM", "HRMY", "KO", "UBER", "BOIL", "BLDR", "NVDA", "SILVER", "GOLD", "CHWY",
 "TSM", "BRK", "AXP", "AVGO", "PLTR", "ASML", "SBS", "GS", "IBIT", "VS", "ALB"
 ],
 tooltip="Analiz ve backtest için farklý bir hisse senedi seçin. 'Mevcut Grafik' seçilirse, grafikteki hisseyi kullanýr.",
 group=data_group)
timeframe_input = input.timeframe("", "Timeframe",
 tooltip="Bos birakilirsa mevcut timeframe kullanilir. Doldurulursa, secilen timeframe'den veri ceker.",
 group=data_group)

// ==================== GLOBAL SETTINGS (SmartSMS'den) ====================
string   main_group = "=== Ana Ayarlar (SmartSMS Filtresi) ==="
useSmartSMSFilter = input.bool(true, "Use SmartSMS Filter (Filtre Grubu B'yi Kullan)", group=main_group, tooltip="Eðer bu AÇIKSA, strateji hem PSAR filtrelerinden (Grup A) HEM DE SmartSMS filtrelerinden (Grup B) geçmek zorundadýr. KAPALIYSA, sadece Grup A filtreleri kullanýlýr.")

// --- 1. PULLDOWN MENU ---
string   opt_integre = "Entegre"
string   opt_single = "Single"
string   opt_view_only = "Sadece Goruntule"
test_mode_main = input.string(opt_integre, "1. Test Modu", options=[opt_integre, opt_single, opt_view_only],
 tooltip="Entegre: Strateji Secimi (checkbox'lar) ve '3. Entegre Modu'na gore test eder.\nSingle: Sadece '2. Single Strateji' menusunde secilen tek bir stratejiyi test eder (checkbox'lardan bagimsiz).\nSadece Goruntule: Test yapmaz.",
 group=main_group)
// --- 2. PULLDOWN MENU (10 Strateji) ---
string   opt_htf = "HTF Trend (4H)"
string   opt_htf_rev = "HTF Reverse (1H)"
string   opt_adx = "ADX Filter"
string   opt_vol = "Volume Spike"
string   opt_mom = "Momentum Filter"
string   opt_bb = "BB Squeeze"
string   opt_adx_trend = "ADX Trend Strength"
string   opt_stoch = "Stochastic Filter"
string   opt_candle = "Candle Pattern"
string   opt_breakout = "Price Breakout"
test_mode_single = input.string(opt_htf, "2. Single Strateji", options=[
 opt_htf, opt_htf_rev, opt_adx, opt_vol, opt_mom, opt_bb, opt_adx_trend, opt_stoch, opt_candle, opt_breakout
 ],
 tooltip="Test Modu 'Single' olarak ayarlandiginda hangi stratejinin test edilecegini secin.",
 group=main_group)
// --- 3. PULLDOWN MENU (11 YÖNTEM) ---
string   integre_thresh = "1. Esik (Threshold)"
string   integre_weighted = "2. Agirlikli Esik (Weighted)"
string   integre_majority = "3. Salt Cogunluk (Majority)"
string   integre_trend = "4. Trend Teyitli Esik (Trend-Confirmed)"
string   integre_strong = "5. Gucluler Oy Birligi (Strong Only)"
string   integre_consensus = "6. Konsensus (Sifir Karsit)"
string   integre_combo = "7. Guclu + Zayif Kombinasyon"
string   integre_any_strong = "8. En Az Bir Guclu Sinyal"
string   integre_momentum = "9. Sinyal Momentum Teyidi"
string   integre_volatility = "10. Volatilite Filtreli Esik"
string   integre_custom_weighted = "11. Ozel Agirlikli Esik (WinRate)"
integre_mode = input.string(integre_thresh, "3. Entegre Modu", options=[
 integre_thresh, integre_weighted, integre_majority, integre_trend, integre_strong,
 integre_consensus, integre_combo, integre_any_strong, integre_momentum, integre_volatility,
 integre_custom_weighted
 ],
 tooltip="Entegre test modunda hangi birlestirme mantiginin kullanilacagini secin.",
 group=main_group)
// --- ENTEGRE MOD AYARLARI ---
string   grp_calib = "KALIBRE SETUP (SmartSMS)"
string   grp_trade = "TRADE LIMITS (SmartSMS)"
string   grp_filter = "STRATEJI SECIMI (FILTERS - SmartSMS)"
cooldown_bars = input.int(1, "Cooldown Bars (1-6)", minval=1, maxval=6, group=grp_calib)
max_trades_month = input.int(50, "Max Trades/MONTH (1-200)", minval=1, maxval=200, group=grp_trade)
signal_threshold = input.int(3, "Esik (Mod 1, 4, 6, 9, 10)", minval=1, maxval=10, tooltip="Mod 1, 4, 6, 9 veya 10 icin en az kac strateji ayni yonde sinyal vermeli", group=main_group, inline="t1")
weighted_threshold = input.int(4, "Agirlikli Esik (Mod 2)", minval=1, maxval=16, tooltip="Mod 2 icin agirlikli esik (Guclu=2pt, Diger=1pt)", group=main_group, inline="t1")
min_strong_signals = input.int(2, "Min. Guclu Sinyal (Mod 7)", minval=1, maxval=4, group=main_group, inline="t2")
min_weak_signals = input.int(1, "Min. Zayif Sinyal (Mod 7)", minval=1, maxval=6, group=main_group, inline="t2")
vol_sma_len = input.int(50, "Volatilite SMA Periyodu (Mod 10)", minval=1, group=main_group, inline="t3")

// ==================== Strateji Agirliklari (Mod 11) ====================
string  weight_group = "=== Strateji Agirliklari (Mod 11) ==="
w_htf = input.float(2.0, "1. HTF Trend Agirligi (Guclu)", group=weight_group, inline="w1", minval=0)
w_htf_rev = input.float(2.0, "2. HTF Reverse Agirligi (Guclu)", group=weight_group, inline="w1", minval=0)
w_adx = input.float(1.5, "3. ADX Filter Agirligi (Guclu)", group=weight_group, inline="w2", minval=0)
w_stoch = input.float(1.5, "4. Stochastic Agirligi (Guclu)", group=weight_group, inline="w2", minval=0)
w_mom = input.float(1.0, "5. Momentum Agirligi", group=weight_group, inline="w3", minval=0)
w_vol = input.float(1.0, "6. Volume Agirligi", group=weight_group, inline="w3", minval=0)
w_bb = input.float(1.0, "7. BB Squeeze Agirligi", group=weight_group, inline="w4", minval=0)
w_adx_trend = input.float(1.0, "8. ADX Trend Agirligi", group=weight_group, inline="w4", minval=0)
w_candle = input.float(1.0, "9. Candle Agirligi", group=weight_group, inline="w5", minval=0)
w_breakout = input.float(1.0, "10. Breakout Agirligi", group=weight_group, inline="w5", minval=0)
general_weighted_threshold = input.float(5.0, "Genel Agirlikli Esik (Mod 11)", group=weight_group, minval=1, tooltip="Mod 11 secildiginde, agirlikli toplam puanin gecmesi gereken esik.")

// ==================== STRATEJÝ SEÇÝMÝ (FILTERS) ====================
enable_htf_trend = input.bool(true, "HTF Trend (4H) (Guclu)", group=grp_filter, inline="s1")
enable_htf_reverse = input.bool(true, "HTF Reverse (1H) (Guclu)", group=grp_filter, inline="s1")
enable_adx_filter = input.bool(true, "ADX Filter (Guclu)", group=grp_filter, inline="s2")
enable_stoch_filter = input.bool(false, "Stochastic Filter (Guclu)", group=grp_filter, inline="s2")
enable_momentum_filter = input.bool(true, "Momentum Filter", group=grp_filter, inline="s3")
enable_volume_filter = input.bool(true, "Volume Filter", group=grp_filter, inline="s3")
enable_bb_squeeze_filter = input.bool(false, "BB Squeeze Filter", group=grp_filter, inline="s4")
enable_adx_trend_filter = input.bool(false, "ADX Trend Strength Filter", group=grp_filter, inline="s4")
enable_candle_filter = input.bool(false, "Candle Pattern Filter", group=grp_filter, inline="s5")
enable_breakout_filter = input.bool(false, "Price Breakout Filter", group=grp_filter, inline="s5")

// ==================== STRATEJÝ AYARLARI (SmartSMS) ====================
string   grp_strat_settings = "=== Strateji Ayarlari (SmartSMS) ==="
min_adx = input.int(10, "Min ADX (10-20)", minval=10, maxval=20, group=grp_strat_settings)
volume_mult = input.float(1.2, "Volume Spike Mult (1.1-1.5)", minval=1.1, maxval=1.5, group=grp_strat_settings)
htf_threshold = input.float(1.01, "HTF EMA Threshold (1.00-1.05)", minval=1.00, maxval=1.05, group=grp_strat_settings)
momentum_threshold = input.float(2.0, "Momentum Threshold % (0.1-3.0)", minval=0.1, maxval=3.0, group=grp_strat_settings)

// ==================== RÝSK YÖNETÝMÝ AYARLARI ====================
sl_mult = input.float(1.0, "SL ATR Mult (1.0-2.0)", minval=1.0, maxval=2.0, group=grp_calib)
tp_mult_base = input.float(1.5, "TP ATR Mult (1.5-7.0)", minval=1.5, maxval=7.0, group=grp_calib)
partial_tp1 = input.float(0.5, "Partial TP1 % (0.2-0.5)", minval=0.2, maxval=0.5, group=grp_calib)

// ==========================================================
// BÖLÜM 2: PSAR (0021) GÝRÝÞLERÝ VE GÖRSELLERÝ (GERÝ YÜKLENDÝ)
// ==========================================================

// ==================== PSAR (ANA SÝNYAL) AYARLARI ====================
const    string  psarCalcGroup = 'PSAR (Ana Sinyal) Hesaplama'
start = input.float(0.02, step = 0.001, title = 'Start', group = psarCalcGroup)
increment = input.float(0.02, step = 0.001, title = 'Increment', group = psarCalcGroup)
maximum = input.float(0.2, step = 0.01, title = 'Maximum', group = psarCalcGroup)

// ==================== FÝLTRE GRUBU A (PSAR) AYARLARI ====================
// --- FÝLTRE A1: OSÝLATÖR ---
const    string  psarOscGroup = "=== Filtre Grubu A (PSAR) ==="
useOscillatorFilter = input.bool(true, title="Use Oscillator Filter", group=psarOscGroup)
oscFilterLevel = input.float(0.0, title="Oscillator Filter Level", group=psarOscGroup, tooltip="For Buys, oscillator must be above this level. For Sells, below this level.")
// Osilatör Ayarlarý (Alt-menü)
const   string  oscGroup = "SAR Oscillator Settings (Filtre A1)"
acc = input.float(0.01, 'Acceleration', minval = 0, maxval = 1, step = .01, group=oscGroup)
inc = input.float(0.02, 'Increment', minval = 0, maxval = 1, step = .01, group=oscGroup)
lim = input.float(0.20, 'Maximum', minval = 0, maxval = 1, step = .1, group=oscGroup)

// --- FÝLTRE A2: ANA TREND (EMA) ---
useTrendFilter = input.bool(true, title="Use Main Trend Filter (EMA)", group=psarOscGroup, tooltip="If active, strategy only opens trades in the direction of the main trend (Price > MA for Long, Price < MA for Short).")
trendLength = input.int(200, title="Trend MA Length", minval=1, group=psarOscGroup)

// --- FÝLTRE A3: RSI DIVERJANSI ---
useDivergenceFilter = input.bool(false, title="Use RSI Divergence Filter", group=psarOscGroup)
rsiLength = input.int(14, title="RSI Length", group=psarOscGroup)
pivotLookbackLeft = input.int(5, title="Pivot Lookback Left", group=psarOscGroup)
pivotLookbackRight = input.int(5, title="Pivot Lookback Right", group=psarOscGroup)

// --- FÝLTRE A4: HACÝM (VOLUME) DIVERJANSI ---
useVolumeDivergenceFilter = input.bool(false, title="Use Volume Divergence Filter", group=psarOscGroup)
plotVolDivLines = input.bool(true, title="Plot Volume Divergence Lines", group=psarOscGroup)

// ==================== GÖRSEL AYARLAR (PSAR + SmartSMS) ====================
string   visual_group = "=== Gorsel Ayarlar (Tümü) ==="
// PSAR Görselleri
highlightState = input.bool(true, title = 'Highlight PSAR State', group = visual_group, inline="psar_viz")
highlightStartPoints = input.bool(true, title = 'PSAR Baþlangýç Noktalarýný Vurgula', group = visual_group, inline="psar_viz")
// Düzeltildi: 'options' artýk metin (string) içeriyor
startPointSize = input.string("Small", title="Baþlangýç Nokta Büyüklüðü", options=["Tiny", "Small", "Normal", "Large", "Huge"], group=visual_group, inline="psar_viz")
// SmartSMS Görselleri
show_ema_ribbon = input.bool(true, "EMA Ribbon Goster (SmartSMS)", group=visual_group, inline="sms_viz")
show_trend_background = input.bool(true, "Trend Arkaplan Rengi (SmartSMS HTF)", group=visual_group, inline="sms_viz") 
// Birleþtirilmiþ Dashboard
show_dashboard = input.bool(true, "Performans Tablosu Goster", group=visual_group, inline="dash_viz")
tablePosition = input.string("Top Right", title="Dashboard Position", options=["Top Right", "Bottom Right", "Top Left", "Bottom Left", "Midle Left"], group=visual_group, inline="dash_viz")

// ==========================================================
// BÖLÜM 3: BÝRLEÞTÝRÝLMÝÞ HESAPLAMALAR
// ==========================================================

// ==================== DATA SOURCE LOGIC (Tüm Stratejiyi Besler) ====================
use_timeframe = timeframe_input == "" ? timeframe.period : timeframe_input
use_ticker = ticker_input == default_ticker ? syminfo.tickerid : ticker_input
var   float  src_open = open
var   float  src_high = high
var   float  src_low = low
var   float  src_close = close
var   float  src_volume = volume
[o, h, l, c, v] = request.security(use_ticker, use_timeframe, [open, high, low, close, volume], barmerge.gaps_off, barmerge.lookahead_off)
if (ticker_input != default_ticker or timeframe_input != "")
    src_open := o
    src_high := h
    src_low := l
    src_close := c
    src_volume := v
else
    src_open := open
    src_high := high
    src_low := low
    src_close := close
    src_volume := volume
    
// ==================== ANA SÝNYAL HESAPLAMASI (PSAR) ====================
psar = ta.sar(start, increment, maximum)
dir = psar < src_close ? 1 : -1
// PSAR Sinyalleri
bool  buySignal = dir == 1 and dir[1] == -1
bool  sellSignal = dir == -1 and dir[1] == 1
// PSAR Görselleri
psarColor = dir == 1 ? color.new(#3388bb, 0) : color.new(#fdcc02, 0)
psarPlot = plot(psar, title = 'PSAR', style = plot.style_circles, linewidth = 2, color = psarColor)
midPricePlot = plot(ohlc4, title = '', display = display.none, editable = false)
fillColor = highlightState ? (dir == 1 ? color.new(color.green, 85) : color.new(color.red, 85)) : na
fill(midPricePlot, psarPlot, title = 'Trade Durumu Dolgusu', color = fillColor)

color longColor = color.new(color.green, 0)
color shortColor = color.new(color.red, 0)

// HATA DÜZELTÝLDÝ: 'plotshape' fonksiyonlarý 'if' bloðundan çýkarýldý ve global kapsama taþýndý.
// 'size' argümaný yerine çizim koþulu 'startPointSize' girdisine baðlandý.
plotshape(buySignal and highlightStartPoints and startPointSize == "Tiny" ? psar : na, title = 'Long Baþlangýç', location = location.absolute, style = shape.circle, size = size.tiny, color = longColor)
plotshape(sellSignal and highlightStartPoints and startPointSize == "Tiny" ? psar : na, title = 'Short Baþlangýç', location = location.absolute, style = shape.circle, size = size.tiny, color = shortColor)

plotshape(buySignal and highlightStartPoints and startPointSize == "Small" ? psar : na, title = 'Long Baþlangýç', location = location.absolute, style = shape.circle, size = size.small, color = longColor)
plotshape(sellSignal and highlightStartPoints and startPointSize == "Small" ? psar : na, title = 'Short Baþlangýç', location = location.absolute, style = shape.circle, size = size.small, color = shortColor)

plotshape(buySignal and highlightStartPoints and startPointSize == "Normal" ? psar : na, title = 'Long Baþlangýç', location = location.absolute, style = shape.circle, size = size.normal, color = longColor)
plotshape(sellSignal and highlightStartPoints and startPointSize == "Normal" ? psar : na, title = 'Short Baþlangýç', location = location.absolute, style = shape.circle, size = size.normal, color = shortColor)

plotshape(buySignal and highlightStartPoints and startPointSize == "Large" ? psar : na, title = 'Long Baþlangýç', location = location.absolute, style = shape.circle, size = size.large, color = longColor)
plotshape(sellSignal and highlightStartPoints and startPointSize == "Large" ? psar : na, title = 'Short Baþlangýç', location = location.absolute, style = shape.circle, size = size.large, color = shortColor)

plotshape(buySignal and highlightStartPoints and startPointSize == "Huge" ? psar : na, title = 'Long Baþlangýç', location = location.absolute, style = shape.circle, size = size.huge, color = longColor)
plotshape(sellSignal and highlightStartPoints and startPointSize == "Huge" ? psar : na, title = 'Short Baþlangýç', location = location.absolute, style = shape.circle, size = size.huge, color = shortColor)

// ==================== FÝLTRE GRUBU A (PSAR) HESAPLAMALARI ====================
// --- FÝLTRE A1: OSÝLATÖR ---
var max_osc = 0.
var min_osc = 0.
sar_osc = ta.sar(acc, inc, lim)
cross_osc = ta.cross(src_close, sar_osc)
max_osc := cross_osc ? math.max(src_high, sar_osc) : math.max(src_high, max_osc)
min_osc := cross_osc ? math.min(src_low, sar_osc) : math.min(src_low, min_osc)
posc = ((src_close - sar_osc) / (max_osc - min_osc) * 100) * -1
sosc = (((sar_osc - min_osc) / (max_osc - min_osc) - .5) * -200) * -1
// --- FÝLTRE A2: ANA TREND (EMA) ---
trendMA = ta.ema(src_close, trendLength)
isUptrend_A = src_close > trendMA
isDowntrend_A = src_close < trendMA
plot(trendMA, "PSAR Trend MA", color=isUptrend_A ? color.new(color.blue, 0) : color.new(color.red, 0), linewidth=2)
// --- FÝLTRE A3 & A4: DIVERJANSLAR ---
// Pivotlarý al
float pl = ta.pivotlow(src_low, pivotLookbackLeft, pivotLookbackRight)
float ph = ta.pivothigh(src_high, pivotLookbackLeft, pivotLookbackRight)
rsi = ta.rsi(src_close, rsiLength)
float rl = ta.pivotlow(rsi, pivotLookbackLeft, pivotLookbackRight)
float rh = ta.pivothigh(rsi, pivotLookbackLeft, pivotLookbackRight)
float vl = ta.pivotlow(src_volume, pivotLookbackLeft, pivotLookbackRight)
float vh = ta.pivothigh(src_volume, pivotLookbackLeft, pivotLookbackRight)
// Geriye dönük pivot deðerlerini al
float pl_prev = ta.valuewhen(not na(pl), src_low[pivotLookbackRight], 1)
int pl_prev_bar = ta.valuewhen(not na(pl), bar_index[pivotLookbackRight], 1)
float ph_prev = ta.valuewhen(not na(ph), src_high[pivotLookbackRight], 1)
int ph_prev_bar = ta.valuewhen(not na(ph), bar_index[pivotLookbackRight], 1)
float rl_prev = ta.valuewhen(not na(rl), rsi[pivotLookbackRight], 1)
int rl_prev_bar = ta.valuewhen(not na(rl), bar_index[pivotLookbackRight], 1)
float rl_curr = ta.valuewhen(not na(rl), rsi[pivotLookbackRight], 0)
int rl_curr_bar = ta.valuewhen(not na(rl), bar_index[pivotLookbackRight], 0)
float rh_prev = ta.valuewhen(not na(rh), rsi[pivotLookbackRight], 1)
int rh_prev_bar = ta.valuewhen(not na(rh), bar_index[pivotLookbackRight], 1)
float rh_curr = ta.valuewhen(not na(rh), rsi[pivotLookbackRight], 0)
int rh_curr_bar = ta.valuewhen(not na(rh), bar_index[pivotLookbackRight], 0)
float vl_prev = ta.valuewhen(not na(vl), src_volume[pivotLookbackRight], 1)
float vh_prev = ta.valuewhen(not na(vh), src_volume[pivotLookbackRight], 1)
float vl_curr = ta.valuewhen(not na(vl), src_volume[pivotLookbackRight], 0)
float vh_curr = ta.valuewhen(not na(vh), src_volume[pivotLookbackRight], 0)
// Diverjans sinyallerini resetle
bool bullishRsiDivergence = false
bool bearishRsiDivergence = false
bool bullishVolumeDivergence = false
bool bearishVolumeDivergence = false
// Bullish Diverjans Tespiti
if (not na(pl))
    float pl_curr = src_low[pivotLookbackRight]
    int pl_curr_bar = bar_index[pivotLookbackRight]
    if (pl_curr < pl_prev) 
        if (rl_curr > rl_prev and rl_prev_bar >= pl_prev_bar and rl_curr_bar <= pl_curr_bar + pivotLookbackRight) 
            bullishRsiDivergence := true 
            line.new(x1=pl_prev_bar, y1=pl_prev, x2=pl_curr_bar, y2=pl_curr, color=color.new(color.green, 0), style=line.style_dotted, width=2)
            label.new(x=pl_curr_bar, y=pl_curr, text='Bullish\nRSI Div', style=label.style_label_up, color=color.new(color.green, 70), textcolor=color.white, yloc=yloc.belowbar)
        if (vl_curr < vl_prev)
            bullishVolumeDivergence := true
            if (plotVolDivLines)
                line.new(x1=pl_prev_bar, y1=pl_prev, x2=pl_curr_bar, y2=pl_curr, color=color.new(color.aqua, 0), style=line.style_dashed, width=2)
                label.new(x=pl_curr_bar, y=pl_curr, text='Bullish\nVol Div', style=label.style_label_up, color=color.new(color.aqua, 70), textcolor=color.black, yloc=yloc.belowbar)
// Bearish Diverjans Tespiti
if (not na(ph))
    float ph_curr = src_high[pivotLookbackRight]
    int ph_curr_bar = bar_index[pivotLookbackRight]
    if (ph_curr > ph_prev)
        if (rh_curr < rh_prev and rh_prev_bar >= ph_prev_bar and rh_curr_bar <= ph_curr_bar + pivotLookbackRight)
            bearishRsiDivergence := true 
            line.new(x1=ph_prev_bar, y1=ph_prev, x2=ph_curr_bar, y2=ph_curr, color=color.new(color.red, 0), style=line.style_dotted, width=2)
            label.new(x=ph_curr_bar, y=ph_curr, text='Bearish\nRSI Div', style=label.style_label_down, color=color.new(color.red, 70), textcolor=color.white, yloc=yloc.abovebar)
        if (vh_curr < vh_prev)
            bearishVolumeDivergence := true
            if (plotVolDivLines)
                line.new(x1=ph_prev_bar, y1=ph_prev, x2=ph_curr_bar, y2=ph_curr, color=color.new(color.orange, 0), style=line.style_dashed, width=2)
                label.new(x=ph_curr_bar, y=ph_curr, text='Bearish\nVol Div', style=label.style_label_down, color=color.new(color.orange, 70), textcolor=color.black, yloc=yloc.abovebar)

// ==================== FÝLTRE GRUBU B (SmartSMS) HESAPLAMALARI ====================
// --- Core Indicators ---
[macdLine, signalLine, histLine] = ta.macd(src_close, 12, 26, 9)
true_range_14_B = math.max(src_high - src_low, math.abs(src_high - nz(src_close[1], src_close)), math.abs(src_low - nz(src_close[1], src_close)))
atr = ta.rma(true_range_14_B, 14) 
[diplus, diminus, adx] = f_dmi(src_high, src_low, src_close, 14, 14) 
ema9 = ta.ema(src_close, 9)
ema21 = ta.ema(src_close, 21)
ema50 = ta.ema(src_close, 50)
ema200 = ta.ema(src_close, 200)
[bb_middle, bb_upper, bb_lower] = ta.bb(src_close, 20, 2.0)
ema21_1h = request.security(use_ticker, "60", ta.ema(src_close, 21))
ema21_4h = request.security(use_ticker, "240", ta.ema(src_close, 21))
vol_sma = ta.sma(src_volume, 20)
roc = (src_close - src_close[5]) / src_close[5] * 100
k = ta.stoch(src_high, src_low, src_close, 14)
stoch_k = ta.sma(k, 3)
stoch_d = ta.sma(stoch_k, 3)
is_doji = (src_high - src_low) <= math.abs(src_open - src_close) * 2 and (src_high - src_low) >= math.abs(src_open - src_close) / 2
is_engulfing_long = src_close > src_open[1] and src_close > src_open and src_open < src_close[1] and src_low > src_low[1]
is_engulfing_short = src_close < src_open[1] and src_close < src_open and src_open > src_close[1] and src_high < src_high[1]
avg_atr = ta.sma(atr, vol_sma_len)
is_high_volatility = atr > avg_atr
// --- 10 Raw Signals ---
raw_buy_htf = ema21 > ema21_4h * htf_threshold
raw_sell_htf = ema21 < ema21_4h / htf_threshold
raw_buy_htf_rev = ema21 < ema21_1h * (1 / htf_threshold)
raw_sell_htf_rev = ema21 > ema21_1h * htf_threshold
raw_buy_adx = adx >= min_adx
raw_sell_adx = adx >= min_adx
raw_buy_vol = src_volume > vol_sma * volume_mult
raw_sell_vol = src_volume > vol_sma * volume_mult
raw_buy_mom = roc > -momentum_threshold
raw_sell_mom = roc < momentum_threshold
raw_buy_bb = (bb_upper - bb_lower) < (ta.sma(bb_upper - bb_lower, 20) * 0.5)
raw_sell_bb = (bb_upper - bb_lower) < (ta.sma(bb_upper - bb_lower, 20) * 0.5)
raw_buy_adx_trend = adx > 25
raw_sell_adx_trend = adx > 25
raw_buy_stoch = stoch_k < 20
raw_sell_stoch = stoch_k > 80
raw_buy_candle = (is_doji or is_engulfing_long)
raw_sell_candle = (is_doji or is_engulfing_short)
raw_buy_breakout = src_low < ta.lowest(src_low, 20)[1]
raw_sell_breakout = src_high > ta.highest(src_high, 20)[1]
// --- Enabled Strategies ---
buy_htf = enable_htf_trend and raw_buy_htf
sell_htf = enable_htf_trend and raw_sell_htf
buy_htf_rev = enable_htf_reverse and raw_buy_htf_rev
sell_htf_rev = enable_htf_reverse and raw_sell_htf_rev
buy_adx = enable_adx_filter and raw_buy_adx
sell_adx = enable_adx_filter and raw_sell_adx
buy_vol = enable_volume_filter and raw_buy_vol
sell_vol = enable_volume_filter and raw_sell_vol
buy_mom = enable_momentum_filter and raw_buy_mom
sell_mom = enable_momentum_filter and raw_sell_mom
buy_bb = enable_bb_squeeze_filter and raw_buy_bb
sell_bb = enable_bb_squeeze_filter and raw_sell_bb
buy_adx_trend = enable_adx_trend_filter and raw_buy_adx_trend
sell_adx_trend = enable_adx_trend_filter and raw_sell_adx_trend
buy_stoch = enable_stoch_filter and raw_buy_stoch
sell_stoch = enable_stoch_filter and raw_sell_stoch
buy_candle = enable_candle_filter and raw_buy_candle
sell_candle = enable_candle_filter and raw_sell_candle
buy_breakout = enable_breakout_filter and raw_buy_breakout
sell_breakout = enable_breakout_filter and raw_sell_breakout
// --- Signal Aggregation ---
active_count_B = (enable_htf_trend ? 1 : 0) + (enable_htf_reverse ? 1 : 0) + (enable_adx_filter ? 1 : 0) + (enable_volume_filter ? 1 : 0) + (enable_momentum_filter ? 1 : 0) + (enable_bb_squeeze_filter ? 1 : 0) + (enable_adx_trend_filter ? 1 : 0) + (enable_stoch_filter ? 1 : 0) + (enable_candle_filter ? 1 : 0) + (enable_breakout_filter ? 1 : 0)
active_count_float_B = active_count_B * 1.0
buy_signals_B = (buy_htf ? 1 : 0) + (buy_htf_rev ? 1 : 0) + (buy_adx ? 1 : 0) + (buy_vol ? 1 : 0) + (buy_mom ? 1 : 0) + (buy_bb ? 1 : 0) + (buy_adx_trend ? 1 : 0) + (buy_stoch ? 1 : 0) + (buy_candle ? 1 : 0) + (buy_breakout ? 1 : 0)
sell_signals_B = (sell_htf ? 1 : 0) + (sell_htf_rev ? 1 : 0) + (sell_adx ? 1 : 0) + (sell_vol ? 1 : 0) + (sell_mom ? 1 : 0) + (sell_bb ? 1 : 0) + (sell_adx_trend ? 1 : 0) + (sell_stoch ? 1 : 0) + (sell_candle ? 1 : 0) + (sell_breakout ? 1 : 0)
weighted_buy_signals_B = (buy_htf ? 2 : 0) + (buy_htf_rev ? 2 : 0) + (buy_adx ? 2 : 0) + (buy_stoch ? 2 : 0) + (buy_mom ? 1 : 0) + (buy_vol ? 1 : 0) + (buy_bb ? 1 : 0) + (buy_adx_trend ? 1 : 0) + (buy_candle ? 1 : 0) + (buy_breakout ? 1 : 0)
weighted_sell_signals_B = (sell_htf ? 2 : 0) + (sell_htf_rev ? 2 : 0) + (sell_adx ? 2 : 0) + (sell_stoch ? 2 : 0) + (sell_mom ? 1 : 0) + (sell_vol ? 1 : 0) + (sell_bb ? 1 : 0) + (sell_adx_trend ? 1 : 0) + (sell_candle ? 1 : 0) + (sell_breakout ? 1 : 0)
max_possible_weighted = (enable_htf_trend ? 2 : 0) + (enable_htf_reverse ? 2 : 0) + (enable_adx_filter ? 2 : 0) + (enable_stoch_filter ? 2 : 0) + (enable_momentum_filter ? 1 : 0) + (enable_volume_filter ? 1 : 0) + (enable_bb_squeeze_filter ? 1 : 0) + (enable_adx_trend_filter ? 1 : 0) + (enable_candle_filter ? 1 : 0) + (enable_breakout_filter ? 1 : 0)
strong_buy_signals_B = (buy_htf ? 1 : 0) + (buy_htf_rev ? 1 : 0) + (buy_adx ? 1 : 0) + (buy_stoch ? 1 : 0)
strong_sell_signals_B = (sell_htf ? 1 : 0) + (sell_htf_rev ? 1 : 0) + (sell_adx ? 1 : 0) + (sell_stoch ? 1 : 0)
weak_buy_signals_B = (buy_mom ? 1 : 0) + (buy_vol ? 1 : 0) + (buy_bb ? 1 : 0) + (buy_adx_trend ? 1 : 0) + (buy_candle ? 1 : 0) + (buy_breakout ? 1 : 0)
weak_sell_signals_B = (sell_mom ? 1 : 0) + (sell_vol ? 1 : 0) + (sell_bb ? 1 : 0) + (sell_adx_trend ? 1 : 0) + (sell_candle ? 1 : 0) + (sell_breakout ? 1 : 0)
max_possible_strong = (enable_htf_trend ? 1 : 0) + (enable_htf_reverse ? 1 : 0) + (enable_adx_filter ? 1 : 0) + (enable_stoch_filter ? 1 : 0)
max_possible_weak = (enable_momentum_filter ? 1 : 0) + (enable_volume_filter ? 1 : 0) + (enable_bb_squeeze_filter ? 1 : 0) + (enable_adx_trend_filter ? 1 : 0) + (enable_candle_filter ? 1 : 0) + (enable_breakout_filter ? 1 : 0)
custom_weighted_buy_signals_B = (buy_htf ? w_htf : 0) + (buy_htf_rev ? w_htf_rev : 0) + (buy_adx ? w_adx : 0) + (buy_stoch ? w_stoch : 0) + (buy_mom ? w_mom : 0) + (buy_vol ? w_vol : 0) + (buy_bb ? w_bb : 0) + (buy_adx_trend ? w_adx_trend : 0) + (buy_candle ? w_candle : 0) + (buy_breakout ? w_breakout : 0)
custom_weighted_sell_signals_B = (sell_htf ? w_htf : 0) + (sell_htf_rev ? w_htf_rev : 0) + (sell_adx ? w_adx : 0) + (sell_stoch ? w_stoch : 0) + (sell_mom ? w_mom : 0) + (sell_vol ? w_vol : 0) + (sell_bb ? w_bb : 0) + (sell_adx_trend ? w_adx_trend : 0) + (sell_candle ? w_candle : 0) + (sell_breakout ? w_breakout : 0)
max_possible_custom = (enable_htf_trend ? w_htf : 0) + (enable_htf_reverse ? w_htf_rev : 0) + (enable_adx_filter ? w_adx : 0) + (enable_stoch_filter ? w_stoch : 0) + (enable_momentum_filter ? w_mom : 0) + (enable_volume_filter ? w_vol : 0) + (enable_bb_squeeze_filter ? w_bb : 0) + (enable_adx_trend_filter ? w_adx_trend : 0) + (enable_candle_filter ? w_candle : 0) + (enable_breakout_filter ? w_breakout : 0)
global_trend_up = ema200 > ema200[1]
global_trend_down = ema200 < ema200[1]
// --- 11 Entegrasyon Mantýðý ---
int    effective_threshold = (active_count_B == 0) ? 999 : (active_count_B < signal_threshold) ? active_count_B : signal_threshold
float  effective_weighted_threshold = (max_possible_weighted == 0) ? 999 : (max_possible_weighted < weighted_threshold) ? max_possible_weighted : weighted_threshold
int    effective_min_strong = (max_possible_strong == 0) ? 999 : (max_possible_strong < min_strong_signals) ? max_possible_strong : min_strong_signals
int    effective_min_weak = (max_possible_weak == 0) ? 999 : (max_possible_weak < min_weak_signals) ? max_possible_weak : min_weak_signals
float  effective_general_weighted_threshold = (max_possible_custom == 0) ? 999 : (max_possible_custom < general_weighted_threshold) ? max_possible_custom : general_weighted_threshold
bool  buy_logic_1 = buy_signals_B >= effective_threshold
bool  sell_logic_1 = sell_signals_B >= effective_threshold
bool  buy_logic_2 = weighted_buy_signals_B >= effective_weighted_threshold
bool  sell_logic_2 = weighted_sell_signals_B >= effective_weighted_threshold
bool  buy_logic_3 = active_count_B > 0 and buy_signals_B > (active_count_float_B / 2)
bool  sell_logic_3 = active_count_B > 0 and sell_signals_B > (active_count_float_B / 2)
bool  buy_logic_4 = buy_signals_B >= effective_threshold and global_trend_up
bool  sell_logic_4 = sell_signals_B >= effective_threshold and global_trend_down
bool  buy_logic_5 = strong_buy_signals_B >= 4 and weak_buy_signals_B == 0
bool  sell_logic_5 = strong_sell_signals_B >= 4 and weak_sell_signals_B == 0
bool  buy_logic_6 = buy_signals_B >= effective_threshold and sell_signals_B == 0
bool  sell_logic_6 = sell_signals_B >= effective_threshold and buy_signals_B == 0
bool  buy_logic_7 = strong_buy_signals_B >= effective_min_strong and weak_buy_signals_B >= effective_min_weak
bool  sell_logic_7 = strong_sell_signals_B >= effective_min_strong and weak_sell_signals_B >= effective_min_weak
bool  buy_logic_8 = strong_buy_signals_B > 0
bool  sell_logic_8 = strong_sell_signals_B > 0
bool  buy_logic_9 = buy_signals_B >= effective_threshold and buy_signals_B > nz(buy_signals_B[1])
bool  sell_logic_9 = sell_signals_B >= effective_threshold and sell_signals_B > nz(sell_signals_B[1])
bool  buy_logic_10 = buy_signals_B >= effective_threshold and is_high_volatility
bool  sell_logic_10 = sell_signals_B >= effective_threshold and is_high_volatility
bool  buy_logic_11 = custom_weighted_buy_signals_B >= effective_general_weighted_threshold
bool  sell_logic_11 = custom_weighted_sell_signals_B >= effective_general_weighted_threshold
// --- Nihai SmartSMS Sinyali ---
bool  final_integre_buy = false
bool  final_integre_sell = false
if test_mode_main == opt_integre
    if integre_mode == integre_thresh
        final_integre_buy := buy_logic_1
        final_integre_sell := sell_logic_1
    else if integre_mode == integre_weighted
        final_integre_buy := buy_logic_2
        final_integre_sell := sell_logic_2
    else if integre_mode == integre_majority
        final_integre_buy := buy_logic_3
        final_integre_sell := sell_logic_3
    else if integre_mode == integre_trend
        final_integre_buy := buy_logic_4
        final_integre_sell := sell_logic_4
    else if integre_mode == integre_strong
        final_integre_buy := buy_logic_5
        final_integre_sell := sell_logic_5
    else if integre_mode == integre_consensus
        final_integre_buy := buy_logic_6
        final_integre_sell := sell_logic_6
    else if integre_mode == integre_combo
        final_integre_buy := buy_logic_7
        final_integre_sell := sell_logic_7
    else if integre_mode == integre_any_strong 
        final_integre_buy := buy_logic_8
        final_integre_sell := sell_logic_8
    else if integre_mode == integre_momentum
        final_integre_buy := buy_logic_9
        final_integre_sell := sell_logic_9
    else if integre_mode == integre_volatility
        final_integre_buy := buy_logic_10
        final_integre_sell := sell_logic_10
    else if integre_mode == integre_custom_weighted
        final_integre_buy := buy_logic_11
        final_integre_sell := sell_logic_11
else if test_mode_main == opt_single
    if test_mode_single == opt_htf
        final_integre_buy := raw_buy_htf
        final_integre_sell := raw_sell_htf
    else if test_mode_single == opt_htf_rev
        final_integre_buy := raw_buy_htf_rev
        final_integre_sell := raw_sell_htf_rev
    else if test_mode_single == opt_adx
        final_integre_buy := raw_buy_adx
        final_integre_sell := raw_sell_adx
    else if test_mode_single == opt_vol
        final_integre_buy := raw_buy_vol
        final_integre_sell := raw_sell_vol
    else if test_mode_single == opt_mom
        final_integre_buy := raw_buy_mom
        final_integre_sell := raw_sell_mom
    else if test_mode_single == opt_bb
        final_integre_buy := raw_buy_bb
        final_integre_sell := raw_sell_bb
    else if test_mode_single == opt_adx_trend
        final_integre_buy := raw_buy_adx_trend
        final_integre_sell := raw_sell_adx_trend
    else if test_mode_single == opt_stoch
        final_integre_buy := raw_buy_stoch
        final_integre_sell := raw_sell_stoch
    else if test_mode_single == opt_candle
        final_integre_buy := raw_buy_candle
        final_integre_sell := raw_sell_candle
    else if test_mode_single == opt_breakout
        final_integre_buy := raw_buy_breakout
        final_integre_sell := raw_sell_breakout

// ==========================================================
// BÖLÜM 4: BÝRLEÞTÝRÝLMÝÞ STRATEJÝ MANTIÐI
// ==========================================================

// --- FÝLTRE GRUBU A (PSAR) NÝHAÝ KOÞULLARI ---
int barsSinceLastBuySignal = ta.barssince(buySignal)
int barsSinceLastSellSignal = ta.barssince(sellSignal)
int barsSinceBullRsiDiv = ta.barssince(bullishRsiDivergence)
int barsSinceBearRsiDiv = ta.barssince(bearishRsiDivergence)
int barsSinceBullVolDiv = ta.barssince(bullishVolumeDivergence)
int barsSinceBearVolDiv = ta.barssince(bearishVolumeDivergence)
f_isDivActive(divBars, signalBars) =>
    na(divBars) ? false : (na(signalBars) ? true : divBars < signalBars)
    
bool  oscLongFilter_A = useOscillatorFilter ? sosc > oscFilterLevel : true
bool  trendLongFilter_A = useTrendFilter ? isUptrend_A : true 
bool  divLongFilter_A = useDivergenceFilter ? f_isDivActive(barsSinceBullRsiDiv, barsSinceLastSellSignal) : true 
bool  volDivLongFilter_A = useVolumeDivergenceFilter ? f_isDivActive(barsSinceBullVolDiv, barsSinceLastSellSignal) : true

bool  oscShortFilter_A = useOscillatorFilter ? sosc < -oscFilterLevel : true
bool  trendShortFilter_A = useTrendFilter ? isDowntrend_A : true 
bool  divShortFilter_A = useDivergenceFilter ? f_isDivActive(barsSinceBearRsiDiv, barsSinceLastBuySignal) : true 
bool  volDivShortFilter_A = useVolumeDivergenceFilter ? f_isDivActive(barsSinceBearVolDiv, barsSinceLastBuySignal) : true

bool  psar_filters_long_passed = oscLongFilter_A and trendLongFilter_A and divLongFilter_A and volDivLongFilter_A
bool  psar_filters_short_passed = oscShortFilter_A and trendShortFilter_A and divShortFilter_A and volDivShortFilter_A

// --- FÝLTRE GRUBU B (SmartSMS) NÝHAÝ KOÞULLARI ---
bool  smart_sms_filter_long_passed = useSmartSMSFilter ? final_integre_buy : true
bool  smart_sms_filter_short_passed = useSmartSMSFilter ? final_integre_sell : true

// --- AYLIK TRADE LÝMÝTÝ ---
var   int   last_signal_bar = 0
var   int   monthly_trades = 0
var   int   last_month = 0
if month != last_month
    monthly_trades := 0
    last_month := month
can_trade = (bar_index - last_signal_bar > cooldown_bars) and (monthly_trades < max_trades_month)

// --- NÝHAÝ BÝRLEÞÝK GÝRÝÞ KOÞULLARI ---
bool  canOpenLong = psar_filters_long_passed and smart_sms_filter_long_passed
bool  canOpenShort = psar_filters_short_passed and smart_sms_filter_short_passed

// ==================== STRATEGY EXECUTION (BÝRLEÞTÝRÝLDÝ) ====================
// --- Risk Yönetimi Deðiþkenleri ---
var  float  sl_price = na
var  float  tp1_price = na
var  float  tp2_price = na
var  float  trail_price = na
tp_mult = buy_signals_B > (active_count_B / 2) ? tp_mult_base * 1.1 : tp_mult_base // SmartSMS sinyal sayýsýna göre
risk_per_trade = 0.012 // %1.2 risk
pos_size = math.max(1, (strategy.equity * risk_per_trade) / (atr * sl_mult))

// --- GÝRÝÞ EMÝRLERÝ ---
if (test_mode_main != opt_view_only) // "Sadece Görüntüle" deðilse
    if buySignal and canOpenLong and can_trade and strategy.position_size <= 0
        strategy.entry("LONG", strategy.long, qty=pos_size, comment="Buy: PSAR+Filters")
        last_signal_bar := bar_index
        monthly_trades += 1
        trail_price := na 
    if sellSignal and canOpenShort and can_trade and strategy.position_size >= 0
        strategy.entry("SHORT", strategy.short, qty=pos_size, comment="Sell: PSAR+Filters")
        last_signal_bar := bar_index
        monthly_trades += 1
        trail_price := na 
        
    // --- PSAR REVERSAL ÇIKIÞLARI ---
    if buySignal and strategy.position_size < 0
        strategy.close("SHORT", comment="PSAR Close Short")
    if sellSignal and strategy.position_size > 0
        strategy.close("LONG", comment="PSAR Close Long")

// ==================== EXIT LOGIC (SmartSMS'den) ====================
if strategy.position_size > 0
    sl_price := strategy.position_avg_price - atr * sl_mult
    tp1_price := strategy.position_avg_price + atr * (tp_mult * partial_tp1)
    tp2_price := strategy.position_avg_price + atr * tp_mult
    trail_price := math.max(trail_price == na ? sl_price : trail_price, src_close - atr * 0.8)
    strategy.exit("TP1 LONG", "LONG", qty_percent=50, limit=tp1_price)
    strategy.exit("TP2 LONG", "LONG", qty_percent=100, stop=sl_price, limit=tp2_price, trail_price=trail_price)
if strategy.position_size < 0
    sl_price := strategy.position_avg_price + atr * sl_mult
    tp1_price := strategy.position_avg_price - atr * (tp_mult * partial_tp1)
    tp2_price := strategy.position_avg_price - atr * tp_mult
    trail_price := math.min(trail_price == na ? sl_price : trail_price, src_close + atr * 0.8)
    strategy.exit("TP1 SHORT", "SHORT", qty_percent=50, limit=tp1_price)
    strategy.exit("TP2 SHORT", "SHORT", qty_percent=100, stop=sl_price, limit=tp2_price, trail_price=trail_price)
if strategy.position_size < 0 and (macdLine > signalLine and histLine > 0 or rsi > 50 and ta.rising(rsi, 2) or ta.crossover(ema9, ema21))
    strategy.close("SHORT", comment="REVERSAL EXIT")
    
// ==================== VISUALS (SmartSMS) ====================
plot(show_ema_ribbon ? ema21 : na, "EMA21", color.blue, 2)
plot(show_ema_ribbon ? ema50 : na, "EMA50", color.orange, 2)
bgcolor(show_trend_background and enable_htf_trend ? (raw_buy_htf ? color.new(color.green, 95) : color.new(color.red, 95)) : color.new(color.gray, 100))
// 'Sadece Görüntüle' modundaysa sinyalleri çiz
plotshape(test_mode_main == opt_view_only and buySignal and canOpenLong, "LONG", shape.triangleup, location.belowbar, color.lime, size=size.small)
plotshape(test_mode_main == opt_view_only and sellSignal and canOpenShort, "SHORT", shape.triangledown, location.abovebar, color.red, size=size.small)

// ==================== BÝRLEÞTÝRÝLMÝÞ DASHBOARD ====================
if show_dashboard and barstate.islast
    var tablePos = position.top_right
    if tablePosition == "Top Right"
        tablePos := position.top_right
    else if tablePosition == "Bottom Right"
        tablePos := position.bottom_right
    else if tablePosition == "Top Left"
        tablePos := position.top_left
    else if tablePosition == "Bottom Left"
        tablePos := position.bottom_left
    else if tablePosition == "Midle Left"
        tablePos := position.middle_left

    var   table   perf = table.new(tablePos, 2, 10, bgcolor=color.new(color.black, 85), border_width=1)
    
    // --- Performans Verileri ---
    trades = strategy.closedtrades
    winrate = trades > 0 ? strategy.wintrades / trades * 100 : 0
    net_pl = strategy.netprofit / strategy.initial_capital * 100
    pf = strategy.grossloss != 0 ? strategy.grossprofit / math.abs(strategy.grossloss) : 0
    color  pl_color = net_pl > 0 ? color.new(color.green, 20) : color.new(color.red, 20)
    color  pf_color = pf > 1.0 ? color.new(color.green, 20) : color.new(color.red, 20)
    color  win_color = winrate > 50 ? color.new(color.green, 20) : color.new(color.red, 20)
    
    // --- Filtre Grubu A (PSAR) Dashboard Verisi ---
    int totalFilters_A = (useOscillatorFilter ? 1 : 0) + (useTrendFilter ? 1 : 0) + (useDivergenceFilter ? 1 : 0) + (useVolumeDivergenceFilter ? 1 : 0)
    int longFiltersMet_A = 0
    if (oscLongFilter_A)
        longFiltersMet_A += 1
    if (trendLongFilter_A)
        longFiltersMet_A += 1
    if (divLongFilter_A)
        longFiltersMet_A += 1
    if (volDivLongFilter_A)
        longFiltersMet_A += 1
    string psar_buy_signal_text = str.tostring(longFiltersMet_A) + "/" + str.tostring(totalFilters_A)
    
    // --- Filtre Grubu B (SmartSMS) Dashboard Verisi ---
    string sms_buy_signal_text = str.tostring(buy_signals_B) + "/" + str.tostring(active_count_B)
    string sms_sell_signal_text = str.tostring(sell_signals_B) + "/" + str.tostring(active_count_B)
    color  adx_color = adx >= min_adx ? color.new(color.green, 30) : color.new(color.orange, 30)
    color  trades_color = monthly_trades < max_trades_month ? color.new(color.green, 30) : color.new(color.red, 30)

    // --- Action Verisi ---
    string  actionText = "WAIT"
    color   actionColor = color.gray
    if (strategy.position_size > 0) // Long pozisyondaysak
        if (sellSignal)
            actionText := "CLOSE LONG (PSAR)"
            actionColor := color.new(color.red, 20)
        else
            actionText := "HOLD LONG"
            actionColor := color.new(color.green, 20)
    else if (strategy.position_size < 0) // Short pozisyondaysak
        if (buySignal)
            actionText := "CLOSE SHORT (PSAR)"
            actionColor := color.new(color.orange, 20)
        else
            actionText := "HOLD SHORT"
            actionColor := color.new(color.red, 20)
    else // Pozisyonda deðilsek
        bool  finalLongCondition = buySignal and canOpenLong and can_trade and (test_mode_main != opt_view_only)
        bool  finalShortCondition = sellSignal and canOpenShort and can_trade and (test_mode_main != opt_view_only)
        if (finalLongCondition)
            actionText := "OPEN LONG"
            actionColor := color.new(color.green, 20)
        else if (finalShortCondition)
            actionText := "OPEN SHORT"
            actionColor := color.new(color.red, 20)
    
    // --- TABLOYU DOLDUR ---
    table.cell(perf, 0, 0, "Trades", bgcolor=color.navy, text_color=color.white, text_size=size.small)
    table.cell(perf, 1, 0, str.tostring(trades), bgcolor=color.white, text_color=color.black, text_size=size.small)
    
    table.cell(perf, 0, 1, "Win%", bgcolor=color.green, text_color=color.white, text_size=size.small)
    table.cell(perf, 1, 1, str.tostring(winrate, "#.#") + "%", bgcolor=win_color, text_color=color.white, text_size=size.small)

    table.cell(perf, 0, 2, "P/L%", bgcolor=color.orange, text_color=color.white, text_size=size.small)
    table.cell(perf, 1, 2, str.tostring(net_pl, "#.##") + "%", bgcolor=pl_color, text_color=color.white, text_size=size.small)
    
    table.cell(perf, 0, 3, "PF", bgcolor=color.teal, text_color=color.white, text_size=size.small)
    table.cell(perf, 1, 3, str.tostring(pf, "#.##"), bgcolor=pf_color, text_color=color.white, text_size=size.small)
    
    table.cell(perf, 0, 4, "PSAR Filters", bgcolor=color.purple, text_color=color.white, text_size=size.small)
    table.cell(perf, 1, 4, psar_buy_signal_text, bgcolor=longFiltersMet_A > 0 ? color.new(color.green, 30) : color.new(color.gray, 30), text_color=color.white, text_size=size.small)

    table.cell(perf, 0, 5, "SmartSMS BUY", bgcolor=color.blue, text_color=color.white, text_size=size.small)
    table.cell(perf, 1, 5, sms_buy_signal_text, bgcolor=buy_signals_B > 0 ? color.new(color.green, 30) : color.new(color.gray, 30), text_color=color.white, text_size=size.small)

    table.cell(perf, 0, 6, "SmartSMS SELL", bgcolor=color.red, text_color=color.white, text_size=size.small)
    table.cell(perf, 1, 6, sms_sell_signal_text, bgcolor=sell_signals_B > 0 ? color.new(color.green, 30) : color.new(color.gray, 30), text_color=color.white, text_size=size.small)

    table.cell(perf, 0, 7, "ADX", bgcolor=color.maroon, text_color=color.white, text_size=size.small)
    table.cell(perf, 1, 7, str.tostring(adx, "#.#"), bgcolor=adx_color, text_color=color.white, text_size=size.small)

    table.cell(perf, 0, 8, "Month Trades", bgcolor=color.purple, text_color=color.white, text_size=size.small)
    table.cell(perf, 1, 8, str.tostring(monthly_trades) + "/" + str.tostring(max_trades_month), bgcolor=trades_color, text_color=color.white, text_size=size.small)

    table.cell(perf, 0, 9, "ACTION", bgcolor=color.purple, text_color=color.white, text_size=size.small)
    table.cell(perf, 1, 9, actionText, bgcolor=actionColor, text_color=color.white, text_size=size.small)

// ==================== ALERTS (BÝRLEÞTÝRÝLDÝ) ====================
bool  alert_is_active_on_chart = (ticker_input == default_ticker and timeframe_input == "")
// Ana Sinyal Alarmlarý
bool  finalLongCondition_Alert = buySignal and canOpenLong and can_trade and (test_mode_main != opt_view_only)
bool  finalShortCondition_Alert = sellSignal and canOpenShort and can_trade and (test_mode_main != opt_view_only)

alertcondition(alert_is_active_on_chart and finalLongCondition_Alert,
 "PSAR + Filters Buy",
 "{{ticker}}: PSAR Sinyali tum filtreleri gecti (BUY)")

alertcondition(alert_is_active_on_chart and finalShortCondition_Alert,
 "PSAR + Filters Sell",
 "{{ticker}}: PSAR Sinyali tum filtreleri gecti (SELL)")

