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
