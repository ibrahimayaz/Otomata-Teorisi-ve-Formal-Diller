# Hafta 7: Çıktılı Sonlu Otomata (Mealy ve Moore Makineleri)

## 1. Giriş
Çıktılı sonlu otomata, bir kelimeyi yalnızca kabul/red etmek yerine her adımda bir **çıktı** üreten makinelerdir (sonlu durumlu dönüştürücü, *finite-state transducer*). Bu makinelerde kabul durumu kavramı yoktur; sonuç, üretilen çıktı dizisidir. İki temel türü vardır:

- **Moore Makinesi:** çıktı, yalnızca bulunulan durumun fonksiyonudur → λ(q)
- **Mealy Makinesi:** çıktı, durum ve okunan girdi sembolünün fonksiyonudur → λ(q, a)

```mermaid
graph TD
    A["Çıktılı Sonlu Otomata"] --> B["Moore Makinesi: çıktı durumda"]
    A --> C["Mealy Makinesi: çıktı geçişte"]
```

## 2. Formal Tanımlar
Her iki makine de altılı (6-tuple) olarak tanımlanır: M = (Q, Σ, Δ, δ, λ, q0)

- Q: sonlu durumlar kümesi
- Σ: girdi alfabesi
- Δ: çıktı alfabesi
- δ: Q × Σ → Q geçiş fonksiyonu
- q0 ∈ Q: başlangıç durumu
- λ: çıktı fonksiyonu
  - **Moore:** λ: Q → Δ
  - **Mealy:** λ: Q × Σ → Δ

**Çıktı uzunluğu:** n uzunluğundaki bir girdi için Moore makinesi, başlangıç durumunun çıktısı da dahil olmak üzere **n + 1** sembollük, Mealy makinesi ise **n** sembollük çıktı üretir.

## 3. Örnekler

> Gösterim: Moore makinelerinde çıktı durumun içine **"durum / çıktı"** biçiminde, Mealy makinelerinde ise kenarın üzerine **"girdi / çıktı"** biçiminde yazılır. Çıktılı otomatalarda kabul durumu olmadığından çift çember kullanılmaz.

**Örnek 1 — Moore Makinesi: okunan 1'lerin sayısının mod 2 değerini (eşlik/parity) veren makine:**
q0: şimdiye kadar çift sayıda 1 okundu, q1: tek sayıda 1 okundu.

```mermaid
graph LR
    S[ ] --> q0(("q0 / 0"))
    q0 -->|1| q1(("q1 / 1"))
    q1 -->|1| q0
    q0 -->|0| q0
    q1 -->|0| q1
    style S fill:none,stroke:none
```

Örnek: girdi 1101 → durumlar q0 q1 q0 q0 q1 → çıktı 01001.

**Örnek 2 — Mealy Makinesi: ardışık iki bitin XOR'unu üreten makine:**
Durum, bir önceki okunan biti saklar (q0: önceki bit 0, q1: önceki bit 1; başlangıçta önceki bit 0 kabul edilir). Her geçişte çıktı = (önceki bit) XOR (okunan bit) olur. Kenarlar "girdi / çıktı" biçiminde etiketlenir.

```mermaid
graph LR
    S[ ] --> q0((q0))
    q0 -->|"0 / 0"| q0
    q0 -->|"1 / 1"| q1((q1))
    q1 -->|"0 / 1"| q0
    q1 -->|"1 / 0"| q1
    style S fill:none,stroke:none
```

Örnek: girdi 0110 → çıktı 0101.

**Örnek 3 — Moore Makinesi: '11' alt dizesini algılayan makine:**
Son okunan iki sembol "11" ise çıktı 1, aksi halde 0 olur (örtüşen oluşumlar da algılanır). q1: son sembol 1 ancak öncesinde "11" yok, q2: son iki sembol "11".

```mermaid
graph LR
    S[ ] --> q0(("q0 / 0"))
    q0 -->|1| q1(("q1 / 0"))
    q0 -->|0| q0
    q1 -->|1| q2(("q2 / 1"))
    q1 -->|0| q0
    q2 -->|1| q2
    q2 -->|0| q0
    style S fill:none,stroke:none
```

Örnek: girdi 0111 → durumlar q0 q0 q1 q2 q2 → çıktı 00011. Çıktıdaki 1'lerin sayısı, girdideki (örtüşen) "11" oluşumlarının sayısını verir.

**Örnek 4 — Mealy Makinesi: girdi sembolünü tersine çeviren (NOT) makine:**
Tek durumlu, her girdi biti için tümleyenini üreten dönüştürücü.

```mermaid
graph LR
    S[ ] --> q0((q0))
    q0 -->|"0 / 1"| q0
    q0 -->|"1 / 0"| q0
    style S fill:none,stroke:none
```

**Örnek 5 — Mealy'den Moore'a dönüşüm:**
Yöntem: Mealy makinesinde q durumuna **b çıktısıyla gelen** her geçiş için Moore makinesinde λ = b olan ayrı bir [q, b] durumu oluşturulur. Geçişler şöyle tanımlanır:

δ'([q, b], a) = [δ(q, a), λ(q, a)]

Başlangıç durumu q0'a hiç geçiş gelmiyorsa ek olarak [q0, -] gibi bir başlangıç durumu eklenir; Moore makinesinin ilk çıktısı (başlangıç durumunun çıktısı) eşdeğerlik karşılaştırmasında göz ardı edilir.

Örnek 4'teki NOT makinesine uygulayalım. q0'a hem 0 hem 1 çıktısıyla geçiş geldiği için q0 iki duruma bölünür: [q0, 0] ve [q0, 1].

| Moore Durumu | Çıktı | 0 | 1 |
|---|---|---|---|
| →[q0, 0] | 0 | [q0, 1] | [q0, 0] |
| [q0, 1] | 1 | [q0, 1] | [q0, 0] |

```mermaid
graph LR
    S[ ] --> A(("[q0,0] / 0"))
    A -->|0| B(("[q0,1] / 1"))
    A -->|1| A
    B -->|0| B
    B -->|1| A
    style S fill:none,stroke:none
```

Örnek: girdi 011 → Moore çıktısı 0**100**; ilk sembol atıldığında Mealy çıktısı 100 elde edilir.

**Ters yön (Moore'dan Mealy'ye):** Daha kolaydır; durumlar aynı kalır ve her geçişin çıktısı, gidilen durumun çıktısı olarak tanımlanır: λ'(q, a) = λ(δ(q, a)).

## 4. Moore vs Mealy Karşılaştırması
| Özellik | Moore | Mealy |
|---|---|---|
| Çıktı neye bağlı | Yalnızca duruma | Duruma ve girdiye |
| Çıktı nerede gösterilir | Durum üzerinde | Geçiş (kenar) üzerinde |
| n uzunluklu girdi için çıktı | n + 1 sembol | n sembol |
| Durum sayısı | Genelde daha fazla | Genelde daha az |
| Girdiye tepki | Bir saat çevrimi gecikmeli | Aynı çevrimde (anlık) |

İki model ifade gücü bakımından **eşdeğerdir**: her Moore makinesi için eşdeğer bir Mealy makinesi vardır ve tersi de geçerlidir.

## 5. Alıştırma Soruları
1. Girdi dizisindeki 0 sayısını mod 3 hesaplayan bir Moore makinesi tasarlayınız.
2. Σ = {a, b} üzerinde, son okunan iki sembol "ab" olduğunda 1, aksi halde 0 çıktısı veren bir Mealy makinesi tasarlayınız.
3. Örnek 2'deki Mealy makinesini Moore makinesine dönüştürünüz.
4. Mealy ve Moore makinelerinin hangi uygulama alanlarında (örn. sayaçlar, kontrol devreleri) kullanıldığını araştırınız.
