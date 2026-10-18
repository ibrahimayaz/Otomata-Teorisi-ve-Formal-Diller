# Hafta 4: Sonlu Otomata

## 1. Giriş

Hafta 3'te bir dilin kelimelerini **düzenli ifadelerle** tarif ettik; örneğin `a*b`. Bu hafta aynı dillere diğer yönden bakacağız: Verilen bir kelimenin dile ait olup olmadığına **karar veren** bir hesaplama modeli tanımlayacağız.

**Sonlu otomat (finite automaton)**, girdi olarak bir kelime alan, bu kelimeyi soldan sağa sembol sembol okuyan ve kelime bittiğinde iki cevaptan birini veren soyut bir makinedir: **kabul** veya **ret**. Makinenin kabul ettiği kelimelerin kümesine, o makinenin **tanıdığı dil** denir ve $L(M)$ ile gösterilir.

Makinenin belleği yalnızca o anda bulunduğu **durumdan** ibarettir. Durum sayısı sonlu olduğu için makine, okuduğu kelime hakkında yalnızca sonlu miktarda bilgi tutabilir. Bir otomat tasarlarken sorulacak temel soru bu nedenle şudur: *Kelimenin şimdiye kadar okunan kısmı hakkında neyi hatırlamak yeterlidir?*

### 1.1 Formal Tanım

Bir sonlu otomat beş bileşenden oluşur: $M = (Q, \Sigma, \delta, q_0, F)$

| Bileşen | Adı | Anlamı |
|---|---|---|
| $Q$ | Durumlar kümesi | Makinenin bulunabileceği durumların sonlu kümesi |
| $\Sigma$ | Alfabe | Makinenin okuyabildiği semboller |
| $\delta$ | Geçiş fonksiyonu | Hangi durumda hangi sembol okunursa hangi duruma geçileceği |
| $q_0$ | Başlangıç durumu | Makinenin çalışmaya başladığı durum ($q_0 \in Q$) |
| $F$ | Kabul durumları | Kelime bittiğinde makine bu durumlardan birindeyse kelime kabul edilir ($F \subseteq Q$) |

### 1.2 Durum Diyagramı

Otomatlar çoğunlukla durum diyagramı ile gösterilir. Diyagramlarda şu gösterim kullanılır:

| Şekil | Anlamı |
|---|---|
| Hiçbir durumdan çıkmayan, dışarıdan gelen ok | **Başlangıç durumunu** gösterir. |
| Tek çizgili daire | Kabul durumu olmayan bir durum |
| Çift çizgili daire | **Kabul durumu** |
| Üzerinde sembol yazan ok | **Geçiş:** okun çıktığı durumda o sembol okunursa okun gösterdiği duruma geçilir. |
| Üzerinde `a,b` yazan ok | Aynı geçiş hem `a` hem `b` için geçerlidir. |

### 1.3 İlk Örnek: Dört Gösterim Yan Yana

$\Sigma = \{a, b\}$ üzerinde **çift sayıda $a$ içeren** kelimeleri kabul eden makineyi ele alalım. Makinenin hatırlaması gereken tek bilgi, o ana kadar okunan $a$ sayısının tek mi çift mi olduğudur; bu nedenle iki durum yeterlidir.

**(a) Durumların anlamı**
- $q_0$: Şimdiye kadar çift sayıda $a$ okundu.
- $q_1$: Şimdiye kadar tek sayıda $a$ okundu.

**(b) Durum diyagramı**

```mermaid
%%{init: {'flowchart': {'curve': 'basis'}}}%%
flowchart LR
    start[ ] --> q0(((q0)))
    style start fill:none,stroke:none
    
    q0 -->|a| q1((q1))
    q1 -->|a| q0
    q0 -->|b| q0
    q1 -->|b| q1
```

$q_0$ hem başlangıç hem kabul durumudur; çünkü hiç sembol okunmadığında $a$ sayısı sıfırdır ve sıfır çifttir.

**(c) Formal tanım**

$M = (Q, \Sigma, \delta, q_0, F)$, burada $Q = \{q_0, q_1\}$, $\Sigma = \{a, b\}$, başlangıç durumu $q_0$, $F = \{q_0\}$ ve

$\delta(q_0, a) = q_1, \quad \delta(q_0, b) = q_0, \quad \delta(q_1, a) = q_0, \quad \delta(q_1, b) = q_1$

**(d) Geçiş tablosu**

| Durum | $a$ okunursa | $b$ okunursa |
|---|---|---|
| $\rightarrow * q_0$ | $q_1$ | $q_0$ |
| $q_1$ | $q_0$ | $q_1$ |

Tabloda $\rightarrow$ başlangıç durumunu, $*$ kabul durumunu belirtir. Diyagram, formal tanım ve tablo aynı makinenin üç farklı yazımıdır; biri verildiğinde diğerleri elde edilebilir.

### 1.4 Bir Kelimenin İşlenmesi

Makine başlangıç durumundan başlar, her sembol için bir geçiş yapar ve kelime bittiğinde bulunduğu duruma göre karar verir. $abab$ kelimesi için:

| Adım | Bulunulan durum | Okunan sembol | Geçilen durum |
|---|---|---|---|
| 1 | $q_0$ | $a$ | $q_1$ |
| 2 | $q_1$ | $b$ | $q_1$ |
| 3 | $q_1$ | $a$ | $q_0$ |
| 4 | $q_0$ | $b$ | $q_0$ |

Kelime bittiğinde makine $q_0$ durumundadır ve $q_0 \in F$ olduğundan $abab$ **kabul edilir**. Bu işleyiş kısaca şöyle yazılır:

$q_0 \xrightarrow{a} q_1 \xrightarrow{b} q_1 \xrightarrow{a} q_0 \xrightarrow{b} q_0$

Aynı makinenin farklı kelimelerdeki davranışı:

| Kelime | Durum dizisi | Son durum | Sonuç |
|---|---|---|---|
| $\varepsilon$ | $q_0$ | $q_0$ | Kabul |
| $bb$ | $q_0 \xrightarrow{b} q_0 \xrightarrow{b} q_0$ | $q_0$ | Kabul |
| $aab$ | $q_0 \xrightarrow{a} q_1 \xrightarrow{a} q_0 \xrightarrow{b} q_0$ | $q_0$ | Kabul |
| $bab$ | $q_0 \xrightarrow{b} q_0 \xrightarrow{a} q_1 \xrightarrow{b} q_1$ | $q_1$ | Ret |
| $aaa$ | $q_0 \xrightarrow{a} q_1 \xrightarrow{a} q_0 \xrightarrow{a} q_1$ | $q_1$ | Ret |

> **Dikkat:** Karar yalnızca kelimenin **sonunda** bulunulan duruma göre verilir. Okuma sırasında bir kabul durumundan geçilmiş olması tek başına kabul anlamına gelmez ($aaa$ kelimesi ikinci sembolden sonra $q_0$'dadır, ancak reddedilir).

---

## 2. Deterministik Sonlu Otomata (DFA)

### 2.1 Tanım

**DFA (Deterministic Finite Automaton)**, her durumda ve alfabenin her sembolü için **tam olarak bir** geçişi bulunan sonlu otomattır. Formal olarak geçiş fonksiyonu $\delta : Q \times \Sigma \to Q$ biçimindedir.

Bunun iki sonucu vardır:
- Bir kelime için izlenecek yol **tektir**; makinenin seçim yapması gerekmez.
- Diyagramda her durumdan, alfabenin her sembolü için bir ok çıkmalıdır. Eksik ok bulunan bir diyagram DFA değildir.

Bölüm 1.3'teki makine bir DFA'dır. Aşağıdaki örneklerin her birinde sırasıyla dil, durumların anlamı, diyagram ve makinenin çeşitli kelimelerdeki işleyişi verilmiştir.

### 2.2 Örnekler

#### Örnek 1 — "ab" ile biten kelimeler

**Dil:** $\Sigma = \{a, b\}$ üzerinde son iki sembolü $ab$ olan kelimeler.

**Durumların anlamı:**
- $q_0$: Okunan kısım $a$ ile bitmiyor ve $ab$ ile bitmiyor (aranan dizinin hiçbir parçası elde yok).
- $q_1$: Okunan kısım $a$ ile bitiyor (aranan dizinin ilk sembolü elde).
- $q_2$: Okunan kısım $ab$ ile bitiyor (kabul).

```mermaid
%%{init: {'flowchart': {'curve': 'basis'}}}%%
flowchart LR
    start[ ] --> q0((q0))
    style start fill:none,stroke:none

    q0 -->|a| q1((q1))
    q0 -->|b| q0
    q1 -->|b| q2(((q2)))
    q1 -->|a| q1
    q2 --->|a| q1
    q2 ----->|b| q0
```

| Durum | $a$ | $b$ |
|---|---|---|
| $\rightarrow q_0$ | $q_1$ | $q_0$ |
| $q_1$ | $q_1$ | $q_2$ |
| $* q_2$ | $q_1$ | $q_0$ |

| Kelime | Durum dizisi | Sonuç |
|---|---|---|
| $ab$ | $q_0 \xrightarrow{a} q_1 \xrightarrow{b} q_2$ | Kabul |
| $aab$ | $q_0 \xrightarrow{a} q_1 \xrightarrow{a} q_1 \xrightarrow{b} q_2$ | Kabul |
| $abab$ | $q_0 \xrightarrow{a} q_1 \xrightarrow{b} q_2 \xrightarrow{a} q_1 \xrightarrow{b} q_2$ | Kabul |
| $aba$ | $q_0 \xrightarrow{a} q_1 \xrightarrow{b} q_2 \xrightarrow{a} q_1$ | Ret |
| $abb$ | $q_0 \xrightarrow{a} q_1 \xrightarrow{b} q_2 \xrightarrow{b} q_0$ | Ret |
| $\varepsilon$ | $q_0$ | Ret |

$aba$ ve $abb$ kelimeleri okuma sırasında $q_2$'den geçer, ancak kelime orada bitmediği için reddedilir. Kabul durumundan çıkan geçişlerin ($q_2 \to q_1$ ve $q_2 \to q_0$) gerekçesi budur.

#### Örnek 2 — Yalnızca "01" kelimesi (ölü durum)

**Dil:** $\Sigma = \{0, 1\}$ üzerinde $\{01\}$; yani tek elemanlı dil.

Bazı durumlarda okunan kısım, kelimenin devamı ne olursa olsun kabul edilemeyeceğini kesinleştirir. Makine bu durumda, kendisinden çıkış olmayan ve kabul durumu olmayan bir duruma geçer. Buna **ölü durum (trap state)** denir.

**Durumların anlamı:**
- $q_0$: Henüz hiçbir şey okunmadı.
- $q_1$: Okunan kısım $0$.
- $q_2$: Okunan kısım $01$ (kabul).
- $q_3$: Ölü durum; kelime artık $01$ olamaz.

```mermaid
%%{init: {'flowchart': {'curve': 'basis'}}}%%
flowchart LR
    start[ ] --> q0((q0))
    style start fill:none,stroke:none

    q0 -->|0| q1((q1))
    q0 -->|1| q3((q3:Ölü))
    q1 -->|1| q2(((q2)))
    q1 -->|0| q3
    q2 -->|0,1| q3
    q3 -->|0,1| q3
```

| Kelime | Durum dizisi | Sonuç |
|---|---|---|
| $01$ | $q_0 \xrightarrow{0} q_1 \xrightarrow{1} q_2$ | Kabul |
| $0$ | $q_0 \xrightarrow{0} q_1$ | Ret (kelime eksik) |
| $1$ | $q_0 \xrightarrow{1} q_3$ | Ret |
| $00$ | $q_0 \xrightarrow{0} q_1 \xrightarrow{0} q_3$ | Ret |
| $010$ | $q_0 \xrightarrow{0} q_1 \xrightarrow{1} q_2 \xrightarrow{0} q_3$ | Ret (kelime fazla) |

Ölü durum çizimde çoğu zaman göz ardı edilmek istenir; ancak DFA tanımı her durumdan her sembol için bir geçiş gerektirdiğinden çizilmesi zorunludur.

#### Örnek 3 — "b" ile başlayan kelimeler

**Dil:** $\Sigma = \{a, b\}$ üzerinde ilk sembolü $b$ olan kelimeler.

Karar ilk sembolde kesinleşir: $b$ okunursa kelimenin devamı sonucu değiştirmez; $a$ okunursa kelime hiçbir biçimde kabul edilemez.

- $q_0$: Henüz hiçbir şey okunmadı.
- $q_1$: İlk sembol $b$ idi (kabul; buradan çıkılmaz).
- $q_2$: İlk sembol $a$ idi (ölü durum).

```mermaid
%%{init: {'flowchart': {'curve': 'basis'}}}%%
flowchart LR
    start[ ] --> q0((q0))
    style start fill:none,stroke:none

    q0 -->|b| q1(((q1)))
    q0 -->|a| q2((q2:Ölü))
    q1 -->|a,b| q1
    q2 -->|a,b| q2
```

| Kelime | Durum dizisi | Sonuç |
|---|---|---|
| $b$ | $q_0 \xrightarrow{b} q_1$ | Kabul |
| $bab$ | $q_0 \xrightarrow{b} q_1 \xrightarrow{a} q_1 \xrightarrow{b} q_1$ | Kabul |
| $baa$ | $q_0 \xrightarrow{b} q_1 \xrightarrow{a} q_1 \xrightarrow{a} q_1$ | Kabul |
| $ab$ | $q_0 \xrightarrow{a} q_2 \xrightarrow{b} q_2$ | Ret |
| $\varepsilon$ | $q_0$ | Ret |

**Örnek 1 ile karşılaştırma:** "… ile başlar" koşulu ilk sembolde kesinleştiği için kabul durumu kalıcıdır. "… ile biter" koşulu ise her yeni sembolle yeniden değerlendirilir; bu nedenle Örnek 1'de kabul durumundan çıkan geçişler vardır.

#### Örnek 4 — İçinde "aba" geçen kelimeler

**Dil:** $\Sigma = \{a, b\}$ üzerinde $aba$ alt kelimesini içeren kelimeler.

Durumlar, aranan dizinin ne kadarının eşleştiğini tutar:
- $q_0$: Hiçbir sembol eşleşmedi.
- $q_1$: $a$ eşleşti.
- $q_2$: $ab$ eşleşti.
- $q_3$: $aba$ bulundu (kabul; buradan çıkılmaz).

```mermaid
%%{init: {'flowchart': {'curve': 'basis'}}}%%
flowchart LR
    start[ ] --> q0((q0))
    style start fill:none,stroke:none

    q0 -->|b| q0
    q0 -->|a| q1((q1))
    q1 -->|a| q1
    q1 -->|b| q2((q2))
    q2 -->|b| q0
    q2 -->|a| q3(((q3)))
    q3 -->|a,b| q3
```

| Kelime | Durum dizisi | Sonuç |
|---|---|---|
| $aba$ | $q_0 \xrightarrow{a} q_1 \xrightarrow{b} q_2 \xrightarrow{a} q_3$ | Kabul |
| $baba$ | $q_0 \xrightarrow{b} q_0 \xrightarrow{a} q_1 \xrightarrow{b} q_2 \xrightarrow{a} q_3$ | Kabul |
| $aaba$ | $q_0 \xrightarrow{a} q_1 \xrightarrow{a} q_1 \xrightarrow{b} q_2 \xrightarrow{a} q_3$ | Kabul |
| $abab$ | $q_0 \xrightarrow{a} q_1 \xrightarrow{b} q_2 \xrightarrow{a} q_3 \xrightarrow{b} q_3$ | Kabul |
| $abba$ | $q_0 \xrightarrow{a} q_1 \xrightarrow{b} q_2 \xrightarrow{b} q_0 \xrightarrow{a} q_1$ | Ret |
| $bbab$ | $q_0 \xrightarrow{b} q_0 \xrightarrow{b} q_0 \xrightarrow{a} q_1 \xrightarrow{b} q_2$ | Ret |

İki geçişe dikkat ediniz: $q_1$'de $a$ okunduğunda $q_0$'a dönülmez, $q_1$'de kalınır; çünkü son okunan $a$ yeni bir eşleşmenin başlangıcı olabilir ($aaba$ kelimesi). $q_2$'de $b$ okunduğunda ise $abb$ elde edilir ve eşleşmenin hiçbir parçası kalmadığından $q_0$'a dönülür.

#### Örnek 5 — 3'e bölünebilen ikili sayılar

**Dil:** $\Sigma = \{0, 1\}$ üzerinde, ikili (binary) sayı olarak okunduğunda 3'e tam bölünen kelimeler.

Sayının tamamını hatırlamak gerekmez; **3'e bölümünden kalan** yeterlidir. Okunan kısmın değeri $n$ ise sonuna $0$ eklendiğinde değer $2n$, $1$ eklendiğinde $2n + 1$ olur. Durumlar kalanı tutar:

- $q_0$: Kalan 0 (kabul)
- $q_1$: Kalan 1
- $q_2$: Kalan 2

| Durum (kalan) | $0$ okunursa ($2n$) | $1$ okunursa ($2n+1$) |
|---|---|---|
| $\rightarrow * q_0$ (0) | $q_0$ (0) | $q_1$ (1) |
| $q_1$ (1) | $q_2$ (2) | $q_0$ (3 → 0) |
| $q_2$ (2) | $q_1$ (4 → 1) | $q_2$ (5 → 2) |

```mermaid
%%{init: {'flowchart': {'curve': 'basis'}}}%%
flowchart LR
    start[ ] --> q0(((q0)))
    style start fill:none,stroke:none

    q0 -->|0| q0
    q0 -->|1| q1((q1))
    q1 -->|1| q0
    q1 -->|0| q2((q2))
    q2 -->|0| q1
    q2 -->|1| q2
```

| Kelime | Onluk değeri | Durum dizisi | Sonuç |
|---|---|---|---|
| $110$ | 6 | $q_0 \xrightarrow{1} q_1 \xrightarrow{1} q_0 \xrightarrow{0} q_0$ | Kabul |
| $1001$ | 9 | $q_0 \xrightarrow{1} q_1 \xrightarrow{0} q_2 \xrightarrow{0} q_1 \xrightarrow{1} q_0$ | Kabul |
| $0$ | 0 | $q_0 \xrightarrow{0} q_0$ | Kabul |
| $101$ | 5 | $q_0 \xrightarrow{1} q_1 \xrightarrow{0} q_2 \xrightarrow{1} q_2$ | Ret (kalan 2) |
| $111$ | 7 | $q_0 \xrightarrow{1} q_1 \xrightarrow{1} q_0 \xrightarrow{1} q_1$ | Ret (kalan 1) |

Bu makine boş kelimeyi de kabul eder; boş kelimenin değeri 0 sayılmıştır. Örnek, durumların her zaman "kelimenin bir parçasını" değil, kelime hakkında **hesaplanan bir özeti** de tutabileceğini göstermektedir.

### 2.3 Çözümlü DFA Örnekleri

**Çözümlü Örnek 1 (başlangıç ve bitiş koşulu):** $\Sigma = \{a, b\}$ alfabesinde, $a$ ile başlayıp $b$ ile biten kelimeleri kabul eden DFA'nın durum diyagramını çiziniz.

**Çözüm:** İki koşul birlikte sağlanmalıdır. İlk sembol $b$ ise kelime kabul edilemez; makine ölü duruma geçer. İlk sembol $a$ ise geriye yalnızca son sembolün izlenmesi kalır: son okunan $b$ ise kabul durumunda ($q_2$), $a$ ise $q_1$'de bulunulur.

```mermaid
%%{init: {'flowchart': {'curve': 'basis'}}}%%
flowchart LR
    start[ ] --> q0((q0))
    style start fill:none,stroke:none

    q0 -->|a| q1((q1))
    q0 -->|b| qDead((qÖlü))
    q1 -->|a| q1
    q1 -->|b| q2(((q2)))
    q2 -->|b| q2
    q2 -->|a| q1
    qDead -->|a,b| qDead
```

| Kelime | Durum dizisi | Sonuç |
|---|---|---|
| $ab$ | $q_0 \xrightarrow{a} q_1 \xrightarrow{b} q_2$ | Kabul |
| $aab$ | $q_0 \xrightarrow{a} q_1 \xrightarrow{a} q_1 \xrightarrow{b} q_2$ | Kabul |
| $abab$ | $q_0 \xrightarrow{a} q_1 \xrightarrow{b} q_2 \xrightarrow{a} q_1 \xrightarrow{b} q_2$ | Kabul |
| $aba$ | $q_0 \xrightarrow{a} q_1 \xrightarrow{b} q_2 \xrightarrow{a} q_1$ | Ret ($b$ ile bitmiyor) |
| $ba$ | $q_0 \xrightarrow{b} q_{Ölü} \xrightarrow{a} q_{Ölü}$ | Ret ($a$ ile başlamıyor) |

**Çözümlü Örnek 2 (alt kelime arama):** $\Sigma = \{0, 1\}$ alfabesinde, içinde ardışık olarak $11$ geçen kelimeleri tanıyan DFA'yı çiziniz.

**Çözüm:** Örnek 4'teki yaklaşım uygulanır. $q_1$, son okunan sembolün $1$ olduğunu tutar. Ardından bir $1$ daha gelirse $11$ bulunmuştur; $0$ gelirse eşleşme sıfırlanır. $11$ bir kez bulunduktan sonra kelimenin devamı sonucu değiştirmez.

```mermaid
%%{init: {'flowchart': {'curve': 'basis'}}}%%
flowchart LR
    start[ ] --> q0((q0))
    style start fill:none,stroke:none

    q0 -->|0| q0
    q0 -->|1| q1((q1))
    q1 -->|0| q0
    q1 -->|1| q2(((q2)))
    q2 -->|0,1| q2
```

| Kelime | Durum dizisi | Sonuç |
|---|---|---|
| $11$ | $q_0 \xrightarrow{1} q_1 \xrightarrow{1} q_2$ | Kabul |
| $0110$ | $q_0 \xrightarrow{0} q_0 \xrightarrow{1} q_1 \xrightarrow{1} q_2 \xrightarrow{0} q_2$ | Kabul |
| $1011$ | $q_0 \xrightarrow{1} q_1 \xrightarrow{0} q_0 \xrightarrow{1} q_1 \xrightarrow{1} q_2$ | Kabul |
| $1010$ | $q_0 \xrightarrow{1} q_1 \xrightarrow{0} q_0 \xrightarrow{1} q_1 \xrightarrow{0} q_0$ | Ret |

**Çözümlü Örnek 3 (geçiş tablosu):** Çözümlü Örnek 2'deki DFA'nın geçiş tablosunu oluşturunuz.

**Çözüm:**

| Durum | $0$ okunursa | $1$ okunursa |
|---|---|---|
| $\rightarrow q_0$ (son sembol $1$ değil) | $q_0$ | $q_1$ |
| $q_1$ (son sembol $1$) | $q_0$ | $q_2$ |
| $* q_2$ ($11$ bulundu) | $q_2$ | $q_2$ |

**Çözümlü Örnek 4 (sabit uzunluk):** $\Sigma = \{x, y\}$ alfabesinde, uzunluğu tam olarak 2 olan kelimeleri kabul eden DFA'yı çiziniz.

**Çözüm:** Hangi sembolün okunduğu önemli değildir; yalnızca kaç sembol okunduğu sayılır. İki sembolden sonra kabul durumuna varılır. Üçüncü bir sembol okunursa uzunluk koşulu bir daha sağlanamaz ve makine ölü duruma geçer.

```mermaid
%%{init: {'flowchart': {'curve': 'basis'}}}%%
flowchart LR
    start[ ] --> q0((q0))
    style start fill:none,stroke:none

    q0 -->|x,y| q1((q1))
    q1 -->|x,y| q2(((q2)))
    q2 -->|x,y| qDead((qÖlü))
    qDead -->|x,y| qDead
```

| Kelime | Durum dizisi | Sonuç |
|---|---|---|
| $xy$ | $q_0 \xrightarrow{x} q_1 \xrightarrow{y} q_2$ | Kabul |
| $yy$ | $q_0 \xrightarrow{y} q_1 \xrightarrow{y} q_2$ | Kabul |
| $x$ | $q_0 \xrightarrow{x} q_1$ | Ret (kısa) |
| $xyx$ | $q_0 \xrightarrow{x} q_1 \xrightarrow{y} q_2 \xrightarrow{x} q_{Ölü}$ | Ret (uzun) |

---
