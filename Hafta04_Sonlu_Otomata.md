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

## 3. Nondeterministik Sonlu Otomata (NFA)

### 3.1 Tanım

**NFA (Nondeterministic Finite Automaton)**, DFA'daki "her durum ve sembol için tam olarak bir geçiş" koşulunun kaldırıldığı sonlu otomattır. Bir NFA'da:

- Bir durumdan aynı sembolle **birden fazla** duruma geçiş bulunabilir.
- Bir durumdan bir sembol için **hiç** geçiş bulunmayabilir. Bu durumda o yol sona erer.
- Hiçbir sembol okunmadan yapılan **$\varepsilon$-geçişleri (boş geçiş)** bulunabilir.

Formal olarak geçiş fonksiyonu bir durum yerine bir **durum kümesi** verir: $\delta : Q \times (\Sigma \cup \{\varepsilon\}) \to \mathcal{P}(Q)$.

**Kabul koşulu:** Bir NFA bir kelimeyi, o kelime için izlenebilecek yollardan **en az biri** kabul durumunda bitiyorsa kabul eder. Kelimenin reddedilmesi için **hiçbir** yolun kabul durumunda bitmemesi gerekir.

### 3.2 NFA'da Bir Kelimenin İşlenmesi

Bir NFA aynı anda birden fazla durumda bulunabileceğinden, işleyiş tek bir durum yerine **etkin durumlar kümesi** ile izlenir:

1. Başlangıçta küme, başlangıç durumunu ve ondan $\varepsilon$-geçişleriyle ulaşılabilen durumları içerir.
2. Her sembol okunduğunda, kümedeki her durumdan o sembolle gidilebilen tüm durumlar (ve bunlardan $\varepsilon$ ile ulaşılabilenler) yeni kümeyi oluşturur.
3. Kelime bittiğinde kümede **en az bir kabul durumu** varsa kelime kabul edilir.

### 3.3 Örnekler

#### Örnek 6 — "ab" ile biten kelimeler (Örnek 1'in NFA'sı)

Örnek 1'deki dili tanıyan bir NFA:

```mermaid
%%{init: {'flowchart': {'curve': 'basis'}}}%%
flowchart LR
    start[ ] --> q0((q0))
    style start fill:none,stroke:none

    q0 -->|a,b| q0
    q0 -->|a| q1((q1))
    q1 -->|b| q2(((q2)))
```

$q_0$'da $a$ okunduğunda iki seçenek vardır: $q_0$'da kalmak veya $q_1$'e geçmek. $q_1$'e geçiş, "son iki sembol şimdi başlıyor" varsayımına karşılık gelir. $q_2$'den hiçbir geçiş yoktur; $ab$'den sonra bir sembol daha gelirse o yol sona erer.

$abab$ kelimesinin işlenmesi:

| Okunan sembol | Etkin durumlar | Açıklama |
|---|---|---|
| — | $\{q_0\}$ | Başlangıç |
| $a$ | $\{q_0, q_1\}$ | $q_0$'dan $a$ ile hem $q_0$'a hem $q_1$'e gidilir. |
| $b$ | $\{q_0, q_2\}$ | $q_0 \to q_0$, $q_1 \to q_2$ |
| $a$ | $\{q_0, q_1\}$ | $q_0 \to q_0, q_1$; $q_2$'den geçiş olmadığı için o yol sona erer. |
| $b$ | $\{q_0, q_2\}$ | $q_2$ kabul durumu → **Kabul** |

| Kelime | Son etkin durumlar | Sonuç |
|---|---|---|
| $ab$ | $\{q_0, q_2\}$ | Kabul |
| $bbab$ | $\{q_0, q_2\}$ | Kabul |
| $aba$ | $\{q_0, q_1\}$ | Ret |
| $b$ | $\{q_0\}$ | Ret |

Örnek 1'deki DFA ile aynı dili tanır ve aynı sayıda duruma sahiptir; ancak geçişleri dilin tarifini ("herhangi bir şey, ardından $ab$") doğrudan yansıtır.

#### Örnek 7 — $\varepsilon$-geçişi: $\{a, b\}$ dili

Aşağıdaki makine, başlangıç durumundan sembol okumadan iki ayrı kola geçer.

```mermaid
%%{init: {'flowchart': {'curve': 'basis'}}}%%
flowchart LR
    start[ ] --> q0((q0))
    style start fill:none,stroke:none

    q0 -->|ε| q1((q1))
    q0 -->|ε| q2((q2))
    q1 -->|a| q3(((q3)))
    q2 -->|b| q4(((q4)))
```

$\varepsilon$-geçişleri nedeniyle başlangıçtaki etkin durumlar kümesi $\{q_0, q_1, q_2\}$'dir. $q_3$ ve $q_4$'ten çıkan geçiş bulunmadığından makine yalnızca tek sembollü $a$ ve $b$ kelimelerini kabul eder: $L(M) = \{a, b\}$.

| Kelime | Etkin durumlar | Sonuç |
|---|---|---|
| $a$ | $\{q_0, q_1, q_2\} \xrightarrow{a} \{q_3\}$ | Kabul |
| $b$ | $\{q_0, q_1, q_2\} \xrightarrow{b} \{q_4\}$ | Kabul |
| $\varepsilon$ | $\{q_0, q_1, q_2\}$ | Ret (kümede kabul durumu yok) |
| $ab$ | $\{q_0, q_1, q_2\} \xrightarrow{a} \{q_3\} \xrightarrow{b} \emptyset$ | Ret (tüm yollar sona erdi) |

#### Örnek 8 — $\varepsilon$-geçişi ile birleşim: yalnızca $a$'lardan veya yalnızca $b$'lerden oluşan kelimeler

**Dil:** $\{\varepsilon, a, aa, aaa, \dots\} \cup \{\varepsilon, b, bb, bbb, \dots\}$

$\varepsilon$-geçişlerinin tipik kullanımı, iki ayrı makineyi tek bir başlangıç durumuna bağlayarak **birleşim** dilini tanımaktır. Üst kol yalnızca $a$'ları, alt kol yalnızca $b$'leri okur.

```mermaid
%%{init: {'flowchart': {'curve': 'basis'}}}%%
flowchart LR
    start[ ] --> q0((q0))
    style start fill:none,stroke:none

    q0 -->|ε| q1(((q1)))
    q0 -->|ε| q2(((q2)))
    q1 -->|a| q1
    q2 -->|b| q2
```

| Kelime | Etkin durumlar | Sonuç |
|---|---|---|
| $\varepsilon$ | $\{q_0, q_1, q_2\}$ | Kabul |
| $aaa$ | $\{q_0, q_1, q_2\} \xrightarrow{a} \{q_1\} \xrightarrow{a} \{q_1\} \xrightarrow{a} \{q_1\}$ | Kabul |
| $bb$ | $\{q_0, q_1, q_2\} \xrightarrow{b} \{q_2\} \xrightarrow{b} \{q_2\}$ | Kabul |
| $ab$ | $\{q_0, q_1, q_2\} \xrightarrow{a} \{q_1\} \xrightarrow{b} \emptyset$ | Ret |

İlk sembol okunduğunda kollardan biri sona erer; makine bundan sonra yalnızca diğer kolda ilerler.

#### Örnek 9 — Sondan üçüncü sembolü 1 olan kelimeler

**Dil:** $\Sigma = \{0, 1\}$ üzerinde sondan üçüncü sembolü $1$ olan kelimeler.

Makine kelimenin nerede biteceğini bilmez. NFA, herhangi bir $1$ okunduğunda "bu, sondan üçüncü semboldür" varsayımıyla $q_1$'e geçen bir yol açar; varsayım doğruysa bu yol tam iki sembol sonra $q_3$'te biter.

```mermaid
%%{init: {'flowchart': {'curve': 'basis'}}}%%
flowchart LR
    start[ ] --> q0((q0))
    style start fill:none,stroke:none

    q0 -->|0,1| q0
    q0 -->|1| q1((q1))
    q1 -->|0,1| q2((q2))
    q2 -->|0,1| q3(((q3)))
```

$0100$ kelimesinin işlenmesi:

| Okunan sembol | Etkin durumlar |
|---|---|
| — | $\{q_0\}$ |
| $0$ | $\{q_0\}$ |
| $1$ | $\{q_0, q_1\}$ |
| $0$ | $\{q_0, q_2\}$ |
| $0$ | $\{q_0, q_3\}$ → **Kabul** |

| Kelime | Sondan üçüncü sembol | Son etkin durumlar | Sonuç |
|---|---|---|---|
| $0100$ | $1$ | $\{q_0, q_3\}$ | Kabul |
| $111$ | $1$ | $\{q_0, q_1, q_2, q_3\}$ | Kabul |
| $1011$ | $0$ | $\{q_0, q_1, q_2\}$ | Ret |
| $11$ | yok | $\{q_0, q_1, q_2\}$ | Ret |

Aynı dili tanıyan bir DFA, son üç sembolü hatırlamak zorundadır ve en az $2^3 = 8$ duruma ihtiyaç duyar. NFA ise 4 durumla yetinir.

---

## 4. DFA ve NFA Arasındaki Temel Farklar

| Özellik | DFA | NFA |
|---|---|---|
| **Geçiş sayısı** | Her durum ve sembol için tam olarak bir geçiş | Sıfır, bir veya birden fazla geçiş |
| **Geçiş fonksiyonu** | $\delta : Q \times \Sigma \to Q$ | $\delta : Q \times (\Sigma \cup \{\varepsilon\}) \to \mathcal{P}(Q)$ |
| **$\varepsilon$-geçişi** | Yoktur; her adımda bir sembol okunur. | Olabilir; sembol okunmadan durum değiştirilebilir. |
| **İşleyiş** | Her kelime için tek bir yol | Birden fazla yol; etkin durumlar kümesi ile izlenir. |
| **Kabul koşulu** | Tek yolun son durumu kabul durumu ise | Yollardan en az biri kabul durumunda bitiyorsa |
| **Benzetim maliyeti** | Kelime uzunluğu kadar adım | Her adımda bir durum kümesi güncellenir. |
| **Tasarım** | Durum sayısı büyüyebilir (Örnek 9: 8 durum). | Çoğunlukla daha az durumla ve dilin tarifine daha yakın biçimde yazılır (Örnek 9: 4 durum). |

DFA ve NFA **aynı dil sınıfını** tanır: Her NFA için aynı dili tanıyan bir DFA oluşturulabilir. Dolayısıyla NFA daha güçlü bir model değil, daha kısa bir yazım biçimidir.

---

## 5. Çözümlü NFA Örnekleri

**Çözümlü Örnek 5 (NFA tasarımı):** $\Sigma = \{a, b\}$ alfabesinde, sondan ikinci sembolü $b$ olan kelimeleri kabul eden bir NFA çiziniz. DFA yerine NFA kullanılması tasarımı nasıl kolaylaştırmıştır?

**Çözüm:** Örnek 9'daki yaklaşım uygulanır: Herhangi bir $b$ okunduğunda, bunun sondan ikinci sembol olduğu varsayımıyla $q_1$'e geçen bir yol açılır; ardından tam bir sembol daha okunarak $q_2$'ye varılır.

```mermaid
%%{init: {'flowchart': {'curve': 'basis'}}}%%
flowchart LR
    start[ ] --> q0((q0))
    style start fill:none,stroke:none

    q0 -->|a,b| q0
    q0 -->|b| q1((q1))
    q1 -->|a,b| q2(((q2)))
```

| Kelime | Etkin durumlar | Sonuç |
|---|---|---|
| $ba$ | $\{q_0\} \xrightarrow{b} \{q_0, q_1\} \xrightarrow{a} \{q_0, q_2\}$ | Kabul |
| $abb$ | $\{q_0\} \xrightarrow{a} \{q_0\} \xrightarrow{b} \{q_0, q_1\} \xrightarrow{b} \{q_0, q_1, q_2\}$ | Kabul |
| $ab$ | $\{q_0\} \xrightarrow{a} \{q_0\} \xrightarrow{b} \{q_0, q_1\}$ | Ret |
| $baa$ | $\{q_0\} \xrightarrow{b} \{q_0, q_1\} \xrightarrow{a} \{q_0, q_2\} \xrightarrow{a} \{q_0\}$ | Ret |

*Kolaylık:* Aynı dil için bir DFA son iki sembolü hatırlamak zorundadır ve $2^2 = 4$ durum gerektirir. NFA, olası konumları ayrı yollar olarak izlediği için 3 durumla yetinir ve diyagramı dilin tarifiyle birebir örtüşür.

**Çözümlü Örnek 6 (kavram sorusu):** NFA ile DFA arasındaki iki temel farkı yazınız. $\varepsilon$-geçişi NFA'da nasıl çalışır ve DFA'da neden bulunmaz?

**Çözüm:**
1. **Geçişlerin sayısı:** DFA'da her durum ve her sembol için tam olarak bir geçiş vardır; bu nedenle her kelime için tek bir yol izlenir. NFA'da bir durum ve sembol için birden fazla geçiş bulunabilir veya hiç bulunmayabilir; bu nedenle aynı kelime için birden fazla yol oluşabilir ve yollardan birinin kabul durumunda bitmesi yeterlidir.
2. **$\varepsilon$-geçişi:** NFA, girdiden sembol okumadan bir durumdan diğerine geçebilir. Bir duruma ulaşıldığında, ondan $\varepsilon$ ile ulaşılabilen durumlar da etkin durumlar kümesine eklenir (Örnek 7 ve 8).

*DFA'da neden bulunmaz:* DFA'nın geçiş fonksiyonu $\delta : Q \times \Sigma \to Q$ biçimindedir; yani her adım tam olarak bir sembolün okunmasına karşılık gelir ve sonucu tek bir durumdur. $\varepsilon$-geçişi, makineye "bu durumda kal" ile "sembol okumadan diğer duruma geç" arasında bir seçim imkânı verir; bu ise determinizmi ortadan kaldırır. Dolayısıyla $\varepsilon$-geçişi içeren bir makine tanım gereği DFA değildir.
