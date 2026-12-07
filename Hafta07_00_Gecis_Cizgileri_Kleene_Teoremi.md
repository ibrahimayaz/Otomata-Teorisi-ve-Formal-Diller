# Hafta 7: Geçiş Çizgeleri (Transition Graphs) ve Kleene Teoremi

## 1. Giriş
Geçiş çizgesi (transition graph, TG), sonlu otomata kavramının genelleştirilmiş bir biçimidir. Durumlar düğüm (node), geçişler ise etiketli ok (edge) olarak gösterilir. DFA ve NFA'dan farklı olarak geçiş çizgelerinde:

- kenar etiketleri tek bir sembol olmak zorunda değildir; **kelime (string)** veya **ε** olabilir,
- bir durumdan aynı etiketle birden fazla duruma geçiş olabilir (nondeterminizm),
- birden fazla **başlangıç durumu** bulunabilir.

Bir kelime, başlangıç durumlarından birinden bir kabul durumuna giden ve kenar etiketlerinin art arda eklenmesiyle o kelimeyi veren **en az bir yol** varsa kabul edilir.

## 2. Geçiş Çizgesi Bileşenleri
- **Düğümler (states):** daireler
- **Kenarlar (transitions):** etiketli oklar
- **Başlangıç durumu:** herhangi bir durumdan gelmeyen bir giriş oku ile gösterilir
- **Kabul durumları:** çift çember ile gösterilir

```mermaid
graph LR
    S[ ] -->|başlangıç| Q0((q0))
    Q0 -->|a| Q1((q1))
    Q1 -->|b| Q2(((q2)))
    style S fill:none,stroke:none
```

## 3. Örnekler

**Örnek 1 — Kelime etiketli geçiş çizgesi (Generalized Transition Graph):**
q0'dan q1'e "ab" etiketiyle doğrudan geçiş yapılır. Kabul edilen dil: L = {ab}.

```mermaid
graph LR
    S[ ] --> q0((q0))
    q0 -->|ab| q1(((q1)))
    style S fill:none,stroke:none
```

**Örnek 2 — Çoklu yol (birden fazla kabul durumu):**
"a" ile başlayan **veya** "b" ile biten kelimeleri kabul eden çizge. Üst dal (q1) a ile başlayan kelimeleri, alt dal (q2, q3) b ile başlayıp b ile biten kelimeleri kabul eder.

```mermaid
graph LR
    S[ ] --> q0((q0))
    q0 -->|a| q1(((q1)))
    q1 -->|a,b| q1
    q0 -->|b| q2((q2))
    q2 -->|a,b| q2
    q2 -->|b| q3(((q3)))
    q0 -->|b| q3
    style S fill:none,stroke:none
```

Kabul edilen dil, çizgedeki yollar doğrudan okunarak:

- q0 → q1 yolu: a(a+b)*
- q0 → q3 doğrudan yolu: b
- q0 → q2 → q3 yolu: b(a+b)*b

L = a(a+b)* + b + b(a+b)*b

Bu ifade, daha kısa olarak **a(a+b)\* + (a+b)\*b** biçiminde de yazılabilir. Çünkü b ile biten bir kelime ya a ile başlar (ve zaten ilk terimdedir), ya tek başına "b"dir, ya da b ile başlayıp b ile biter.

**Örnek 3 — Döngü (loop) içeren geçiş çizgesi:**
Aynı durumdan kendine dönen kenar (self-loop). Kabul edilen dil: a*b

```mermaid
graph LR
    S[ ] --> q0((q0))
    q0 -->|a| q0
    q0 -->|b| q1(((q1)))
    style S fill:none,stroke:none
```

**Örnek 4 — ε-geçişli genelleştirilmiş çizge:**
İki alt otomatanın (L₁ = {a} ve L₂ = {b}) ε-geçişi ile art arda bağlanması (birleştirme / concatenation). Kabul edilen dil: L₁L₂ = {ab}.

```mermaid
graph LR
    S[ ] --> p0((p0))
    p0 -->|a| p1((p1))
    p1 -->|ε| q0((q0))
    q0 -->|b| q1(((q1)))
    style S fill:none,stroke:none
```

**Örnek 5 — Birden fazla başlangıç durumu olan geçiş çizgesi:**
Geçiş çizgelerinde birden fazla başlangıç durumuna izin verilir. Kabul edilen dil: {a, b}.

```mermaid
graph LR
    S1[ ] --> s1((s1))
    S2[ ] --> s2((s2))
    s1 -->|a| f(((f)))
    s2 -->|b| f
    style S1 fill:none,stroke:none
    style S2 fill:none,stroke:none
```

Kelime, başlangıç durumlarından **herhangi birinden** başlayan bir yolla kabul durumuna ulaşılabiliyorsa kabul edilir:

- "a": s1'den başlanır, s1 → f (a) → kabul.
- "b": s2'den başlanır, s2 → f (b) → kabul.
- "ab": iki başlangıçtan da bu kelimeyi okuyan bir yol yoktur → red.

Standart NFA tanımında ise yalnızca **tek** başlangıç durumu bulunur. Bu çizge, yeni bir başlangıç durumu s eklenip s'den s1 ve s2'ye ε-geçişleri tanımlanarak eşdeğer bir ε-NFA'ya dönüştürülür. ε-geçişi sembol okumadığından, s'den başlamak s1'den veya s2'den başlamakla aynı etkiyi yapar; dil değişmez:

```mermaid
graph LR
    S[ ] --> s((s))
    s -->|ε| s1((s1))
    s -->|ε| s2((s2))
    s1 -->|a| f(((f)))
    s2 -->|b| f
    style S fill:none,stroke:none
```

## 4. Geçiş Çizgesinden Geçiş Tablosuna Dönüşüm
Örnek 3 için geçiş tablosu (→ başlangıç, * kabul durumunu gösterir):

| Durum | a | b |
|---|---|---|
| →q0 | q0 | q1 |
| *q1 | - | - |

"-" ilgili geçişin tanımlı olmadığını belirtir. Tam (complete) bir DFA elde etmek için bu geçişler, kendine dönen bir **ölü duruma (dead/trap state)** yönlendirilir.

## 5. Alıştırma Soruları
1. Örnek 2'deki geçiş çizgesinin kabul ettiği dili küme gösterimiyle yazınız.
2. "aab" veya "bba" kelimelerini kabul eden bir genelleştirilmiş geçiş çizgesi çiziniz.
3. Bir geçiş çizgesini geçiş tablosuna dönüştürme adımlarını açıklayınız.
4. ε-geçişlerin geçiş çizgelerinde neden kullanışlı olduğunu tartışınız.

# Kleene Teoremi

## 1. Giriş
Kleene Teoremi, **düzenli ifadelerin**, **sonlu otomataların (DFA/NFA)** ve **geçiş çizgelerinin** tam olarak aynı dil sınıfını, yani **düzenli dilleri**, tanımladığını kanıtlar. Bir dil bu gösterimlerden biriyle ifade edilebiliyorsa diğer tümüyle de ifade edilebilir.

```mermaid
graph LR
    A["Düzenli İfade"] -->|Thompson İnşası| B["ε-NFA"]
    B -->|"ε-kapanış + Alt Küme İnşası"| C["DFA"]
    C -->|"Durum Eleme / Arden Lemması"| A
```

Geçiş çizgeleri de bu döngünün içindedir: her DFA aynı zamanda bir geçiş çizgesidir, durum eleme yöntemi ise doğrudan geçiş çizgeleri üzerinde çalışarak bir düzenli ifade üretir. Ara adımlarda kenar etiketleri düzenli ifadelere dönüştüğü için bu yöntem, genelleştirilmiş geçiş çizgelerinin doğal bir uygulamasıdır.

## 2. Teoremin Bölümleri
İspat, yukarıdaki döngüyü tamamlayan üç dönüşümden oluşur:

1. **Bölüm 1:** Her düzenli ifade bir ε-NFA'ya dönüştürülebilir (Thompson İnşası).
2. **Bölüm 2:** Her NFA (ε-NFA) bir DFA'ya dönüştürülebilir (ε-kapanış + Alt Küme İnşası / Subset Construction).
3. **Bölüm 3:** Her DFA'dan eşdeğer bir düzenli ifade elde edilebilir (Durum Eleme Yöntemi veya Arden Lemması).

## 3. Örnekler

**Örnek 1 — Düzenli ifadeden NFA'ya:**
r = a*b için sadeleştirilmiş NFA aşağıdadır. (Thompson inşası aynı dili tanıyan, ancak çok sayıda ε-geçişi içeren daha büyük bir ε-NFA üretir; ε-geçişleri giderilip gereksiz durumlar birleştirildiğinde bu çizgeye ulaşılır.)

```mermaid
graph LR
    S[ ] --> q0((q0))
    q0 -->|a| q0
    q0 -->|b| q1(((q1)))
    style S fill:none,stroke:none
```

**Örnek 2 — NFA'dan DFA'ya (Alt Küme İnşası):**
Σ = {a, b} üzerinde "ab" ile biten kelimeleri kabul eden NFA, yani (a+b)*ab:

```mermaid
graph LR
    S[ ] --> q0((q0))
    q0 -->|a,b| q0
    q0 -->|a| q1((q1))
    q1 -->|b| q2(((q2)))
    style S fill:none,stroke:none
```

NFA'nın geçiş tablosu:

| NFA | a | b |
|---|---|---|
| →q0 | {q0, q1} | {q0} |
| q1 | ∅ | {q2} |
| *q2 | ∅ | ∅ |

DFA'nın her durumu, NFA'nın o anda bulunabileceği durumların bir kümesidir. {q0} kümesinden başlanır; bir kümenin bir sembolle geçişi, kümedeki durumların o sembolle gittiği durumların birleşimidir. Örneğin {q0, q1} b ile {q0} ∪ {q2} = {q0, q2} kümesine gider. Yeni küme çıkmayana kadar devam edilir; q2'yi içeren kümeler kabul durumudur:

| DFA Durumu | a | b |
|---|---|---|
| →{q0} | {q0, q1} | {q0} |
| {q0, q1} | {q0, q1} | {q0, q2} |
| *{q0, q2} | {q0, q1} | {q0} |

A = {q0}, B = {q0, q1}, C = {q0, q2} adlandırmasıyla elde edilen DFA:

```mermaid
graph LR
    S[ ] --> A((A))
    A -->|b| A
    A -->|a| B((B))
    B -->|a| B
    B -->|b| C(((C)))
    C -->|a| B
    C -->|b| A
    style S fill:none,stroke:none
```

**Örnek 3 — DFA'dan Düzenli İfadeye (Durum Eleme):**
Aşağıdaki DFA'nın alfabesi {a, b}, başlangıç durumu q0 ve tek kabul durumu q2'dir. Her durumdan her harf için bir geçiş vardır. Kabul durumuna ulaşamayan d ölü durumu önce elenir; ardından q1 elenerek düzenli ifade elde edilir.

```mermaid
graph LR
    S[ ] --> q0((q0))
    q0 -->|a| q1((q1))
    q0 -->|b| d((d))
    q1 -->|a| q1
    q1 -->|b| q2(((q2)))
    q2 -->|a,b| d
    d -->|a,b| d
    style S fill:none,stroke:none
```

Durum eleme sırasında çizge, kenarları düzenli ifadelerle etiketlenebilen bir genelleştirilmiş geçiş çizgesine dönüştürülür. d durumundan kabul durumuna yol olmadığı için d üzerinden geçen yollar kabul edilen dile katkı sağlamaz. d elendikten sonra kalan çizgede q0'a gelen ve q2'den çıkan kenar yoktur; bu nedenle q1 doğrudan elenebilir.

Elenen bir q durumu için kural: p → q kenarı R₁, q üzerindeki döngü R₂, q → r kenarı R₃ ise, yeni p → r kenarının etiketi **R₁R₂\*R₃** olur (p → r arasında zaten bir R₄ kenarı varsa etiket R₁R₂\*R₃ + R₄ olur).

q1 elendiğinde R₁ = a, R₂ = a, R₃ = b olduğundan q0 → q2 kenarı **a·a\*·b = aa\*b** ile etiketlenir (eşdeğer olarak a⁺b). Sonuç, kenarı düzenli ifade ile etiketlenmiş bir genelleştirilmiş geçiş çizgesidir:

```mermaid
graph LR
    S[ ] --> q0((q0))
    q0 -->|"aa*b"| q2(((q2)))
    style S fill:none,stroke:none
```

**Örnek 4 — Birleşim (union) işleminin Thompson inşası:**
r = a+b için yeni bir başlangıç durumu s, iki alt otomataya ε-geçişleriyle dallanır; alt otomataların kabul durumları da ε-geçişleriyle yeni ve tek kabul durumu f'ye bağlanır:

```mermaid
graph LR
    S[ ] --> s((s))
    s -->|ε| q0((q0))
    s -->|ε| q2((q2))
    q0 -->|a| q1((q1))
    q2 -->|b| q3((q3))
    q1 -->|ε| f(((f)))
    q3 -->|ε| f
    style S fill:none,stroke:none
```

**Örnek 5 — Kleene yıldızının Thompson inşası:**
Thompson inşasında her düzenli ifade için tek başlangıç ve tek kabul durumu olan bir ε-NFA kurulur; büyük ifadelerin otomatası, küçük parçaların otomatalarından ε-geçişleriyle birleştirilerek elde edilir.

r = a* için adımlar:

1. Önce yalnızca "a"yı tanıyan otomata kurulur: q0 —a→ q1.
2. Bu otomata, yeni bir başlangıç durumu **s** ile yeni bir kabul durumu **f** arasına yerleştirilir.
3. Dört ε-geçişi eklenir:
   - s → q0: alt otomataya girmek (en az bir a okumak) için,
   - s → f: hiç a okumadan bitirmek, yani boş kelimeyi (ε) kabul etmek için,
   - q1 → q0: bir a okuduktan sonra **tekrar** a okumak için,
   - q1 → f: a okumayı bitirip kabul durumuna geçmek için.

```mermaid
graph LR
    S[ ] --> s((s))
    s -->|ε| q0((q0))
    q0 -->|a| q1((q1))
    q1 -->|ε| q0
    q1 -->|ε| f(((f)))
    s -->|ε| f
    style S fill:none,stroke:none
```

Bazı kelimeler için kabul yolları:

| Kelime | Yol |
|---|---|
| ε | s —ε→ f |
| a | s —ε→ q0 —a→ q1 —ε→ f |
| aa | s —ε→ q0 —a→ q1 —ε→ q0 —a→ q1 —ε→ f |
| aaa | q1 —ε→ q0 döngüsü iki kez kullanılır |

Daha basit görünen "q0 üzerinde a ile kendine dönen döngü" (Örnek 1'deki gibi) aynı dili tanır. Ancak Thompson inşası her zaman aynı kalıbı uygular, çünkü bu kalıp **herhangi bir** r için r* otomatasını kurmaya yarar. Örneğin (ab)* için alt otomata q0 —a→ q1 —b→ q2 olur ve aynı dört ε-geçişi q2 üzerinden eklenir.

## 4. Arden Lemması
P ve Q düzenli ifadeler olmak üzere, X = PX + Q denkleminin bir çözümü **X = P\*Q**'dur. P, ε'yi içermiyorsa bu çözüm **tektir**.

Bu lemma, DFA'daki her durum için "o durumdan kabul edilen kelimeler" denklemi yazılıp denklemler sırayla çözülerek düzenli ifade bulunmasını sağlar. Kabul durumlarının denklemine ε terimi eklenir.

**Bağımsız örnek — çift sayıda a içeren kelimeler:** Alfabesi {a} olan aşağıdaki DFA'da q0 başlangıç ve kabul durumudur. Her a okunduğunda iki durum arasında geçilir.

```mermaid
graph LR
    S[ ] --> q0(((q0)))
    q0 -->|a| q1((q1))
    q1 -->|a| q0
    style S fill:none,stroke:none
```

X₀ ve X₁, sırasıyla q0 ve q1 durumlarından başlanınca kabul edilen kelimelerin düzenli ifadeleri olsun. q0 kabul durumu olduğu için X₀ denklemine ε eklenir:

- X₀ = ε + a·X₁
- X₁ = a·X₀
- Yerine koyunca X₀ = ε + aa·X₀ = aa·X₀ + ε olur.
- Arden Lemması'nda P = aa ve Q = ε alınır. ε, P'nin dilinde bulunmadığından tek çözüm **X₀ = (aa)\***'dır.

Başlangıç durumu q0 olduğundan DFA'nın kabul ettiği dilin düzenli ifadesi **(aa)\***'dır; ε, aa, aaaa gibi kelimeleri içerir.

## 5. Alıştırma Soruları
1. r = (ab)* için Thompson yöntemiyle ε-NFA çiziniz.
2. 3 durumlu bir NFA'yı alt küme inşası ile DFA'ya çeviriniz (örnek seçiniz).
3. Arden Lemması kullanarak 2 durumlu bir DFA'dan düzenli ifade türetiniz.
4. Kleene teoreminin pratikteki (derleyici tasarımı, sözcüksel analiz gibi) önemini açıklayınız.
