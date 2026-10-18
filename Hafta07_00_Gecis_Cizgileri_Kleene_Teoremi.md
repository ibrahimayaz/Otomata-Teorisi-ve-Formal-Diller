# Hafta 6: Geçiş Çizgeleri (Transition Graphs)

## 1. Giriş
Geçiş çizgesi (transition graph), bir otomatanın görsel gösterimidir. Durumlar düğüm (node), geçişler ise etiketli ok (edge) olarak gösterilir. NFA'larda kenar etiketleri kelime (string) de olabilir, sadece tek sembol olmak zorunda değildir.

## 2. Geçiş Çizgesi Bileşenleri
- **Düğümler (states):** daireler
- **Kenarlar (transitions):** etiketli oklar
- **Başlangıç durumu:** giriş oku ile gösterilir
- **Kabul durumları:** çift çember ile gösterilir

```mermaid
graph LR
    Start((Başlangıç)) -->|ok| Q0((q0))
    Q0 -->|a| Q1((q1))
    Q1 -->|b| Q2(((q2 - kabul)))
```

## 3. Örnekler

**Örnek 1 — Kelime etiketli geçiş çizgesi (Generalized Transition Graph):**
q0'dan q1'e "ab" etiketiyle doğrudan geçiş:

```mermaid
stateDiagram-v2
    [*] --> q0
    q0 --> q1: ab
    q1 --> [*]
```

**Örnek 2 — Çoklu yol (birden fazla kabul durumu):**
"a" ile başlayan veya "b" ile biten dizeleri kabul eden çizge:

```mermaid
stateDiagram-v2
    [*] --> q0
    q0 --> q1: a
    q0 --> q2: b
    q1 --> q1: a,b
    q2 --> q2: a,b
    q1 --> [*]
    q2 --> [*]
```

**Örnek 3 — Döngü (loop) içeren geçiş çizgesi:**
Aynı durumdan kendine dönen kenar (self-loop):

```mermaid
stateDiagram-v2
    [*] --> q0
    q0 --> q0: a
    q0 --> q1: b
    q1 --> [*]
```

**Örnek 4 — ε-geçişli genelleştirilmiş çizge:**
İki alt otomatanın ε ile birleştirilmesi:

```mermaid
stateDiagram-v2
    [*] --> p0
    p0 --> p1: a
    p1 --> q0: ε
    q0 --> q1: b
    q1 --> [*]
```

**Örnek 5 — Birden fazla başlangıçtan tek kabule giden çizge (NFA görünümü):**

```mermaid
stateDiagram-v2
    [*] --> s1
    [*] --> s2
    s1 --> f: a
    s2 --> f: b
    f --> [*]
```

## 4. Geçiş Çizgesinden Geçiş Tablosuna Dönüşüm
Örnek 3 için tablo:

| Durum | a | b |
|---|---|---|
| →q0 | q0 | q1 |
| *q1 | - | - |

## 5. Alıştırma Soruları
1. Örnek 2'deki geçiş çizgesinin kabul ettiği dili küme gösterimiyle yazınız.
2. "aab" veya "bba" kelimelerini kabul eden bir genelleştirilmiş geçiş çizgesi çiziniz.
3. Bir geçiş çizgesini geçiş tablosuna dönüştürme adımlarını açıklayınız.
4. ε-geçişlerin geçiş çizgelerinde neden kullanışlı olduğunu tartışınız.

# Kleene Teoremi

## 1. Giriş
Kleene Teoremi, **düzenli ifadelerin**, **sonlu otomataların (DFA/NFA)** ve **düzenli dillerin** birbirine eşdeğer (equivalent) olduğunu kanıtlar. Bu üç ifade biçimi aynı dil sınıfını tanımlar.

```mermaid
graph LR
    A[Duzenli Ifade] <-->|esdeger| B[NFA]
    B <-->|esdeger| C[DFA]
    C <-->|esdeger| D[Duzenli Dil]
    A <-->|esdeger| D
```

## 2. Teoremin Bölümleri
1. **Bölüm 1:** Her düzenli ifade bir NFA'ya dönüştürülebilir (Thompson İnşası).
2. **Bölüm 2:** Her NFA bir DFA'ya dönüştürülebilir (Alt Küme İnşası / Subset Construction).
3. **Bölüm 3:** Her DFA'dan bir düzenli ifade elde edilebilir (Durum Eleme Yöntemi / Arden's Lemma).

## 3. Örnekler

**Örnek 1 — Düzenli ifadeden NFA'ya (Thompson İnşası):**
r = a*b için:

```mermaid
stateDiagram-v2
    [*] --> q0
    q0 --> q0: a
    q0 --> q1: b
    q1 --> [*]
```

**Örnek 2 — NFA'dan DFA'ya (Alt Küme İnşası):**
NFA durumları {q0}, {q0,q1} birleştirilerek DFA durumları oluşturulur.

| DFA Durumu | a | b |
|---|---|---|
| →{q0} | {q0} | {q1} |
| *{q1} | ∅ | ∅ |

**Örnek 3 — DFA'dan Düzenli İfadeye (Durum Eleme):**
Aşağıdaki DFA'dan q1 durumu elenerek düzenli ifade elde edilir:

```mermaid
stateDiagram-v2
    [*] --> q0
    q0 --> q1: a
    q1 --> q1: a
    q1 --> q2: b
    q2 --> [*]
```
q1 elendiğinde: q0 → q2 geçişi "aa*b" düzenli ifadesiyle etiketlenir.

**Örnek 4 — Birleşim işleminin NFA inşası:**
r = a+b için Thompson inşası, ε-geçişleriyle iki dala ayrılır:

```mermaid
stateDiagram-v2
    [*] --> s
    s --> q0: ε
    s --> q1: ε
    q0 --> f: a
    q1 --> f: b
    f --> [*]
```

**Örnek 5 — Kleene yıldızının NFA inşası:**
r = a* için:

```mermaid
stateDiagram-v2
    [*] --> s
    s --> f: ε
    s --> q0: ε
    q0 --> q0: a
    q0 --> f: ε
    f --> [*]
```

## 4. Arden's Lemma
X = AX + B denkleminin çözümü (A, ε'yi içermiyorsa): **X = A*B**

Bu, DFA'daki her durumu bir denklemle ifade edip çözerek düzenli ifade bulmamızı sağlar.

## 5. Alıştırma Soruları
1. r = (ab)* için Thompson yöntemiyle NFA çiziniz.
2. 3 durumlu bir NFA'yı alt küme inşası ile DFA'ya çeviriniz (örnek seçiniz).
3. Arden's Lemma kullanarak 2 durumlu bir DFA'dan düzenli ifade türetiniz.
4. Kleene teoreminin pratikteki (derleyici tasarımı gibi) önemini açıklayınız.
