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

**Örnek 1 — Moore Makinesi: son okunan biti gösterme**
q0'ın çıktısı 0, q1'in çıktısı 1'dir. Başlangıç durumu q0 olduğundan henüz girdi okunmadan ilk çıktı 0'dır. Her bit okunduğunda makine, o bitin çıktısını taşıyan duruma geçer.

```mermaid
graph LR
    S[ ] --> q0(("q0 / 0"))
    q0 -->|0| q0
    q0 -->|1| q1(("q1 / 1"))
    q1 -->|0| q0
    q1 -->|1| q1
    style S fill:none,stroke:none
```

Girdi **101** → durumlar q0, q1, q0, q1 → çıktı **0101**.

**Örnek 2 — Moore Makinesi: okunan 1'lerin sayısı tek mi?**
q0, şimdiye kadar çift sayıda 1 okunduğunu ve 0 çıktısını; q1, tek sayıda 1 okunduğunu ve 1 çıktısını gösterir. 0 okununca durum değişmez, 1 okununca durum değişir.

```mermaid
graph LR
    S[ ] --> q0(("q0 / 0"))
    q0 -->|0| q0
    q0 -->|1| q1(("q1 / 1"))
    q1 -->|0| q1
    q1 -->|1| q0
    style S fill:none,stroke:none
```

Girdi **110** → durumlar q0, q1, q0, q0 → çıktı **0100**.

**Örnek 3 — Mealy Makinesi: biti tersleme**
Tek durumlu makine, okuduğu 0 için 1; 1 için 0 üretir. Kenar etiketleri "girdi / çıktı" biçimindedir.

```mermaid
graph LR
    S[ ] --> q0((q0))
    q0 -->|"0 / 1"| q0
    q0 -->|"1 / 0"| q0
    style S fill:none,stroke:none
```

Girdi **011** → çıktı **100**.

**Örnek 4 — Mealy Makinesi: art arda iki 1'i algılama**
q0'da önceki bit 1 değildir; q1'de önceki bit 1'dir. Yalnızca q1 durumunda bir 1 daha okunursa çıktı 1 olur. Diğer geçişlerde çıktı 0'dır.

```mermaid
graph LR
    S[ ] --> q0((q0))
    q0 -->|"0 / 0"| q0
    q0 -->|"1 / 0"| q1((q1))
    q1 -->|"0 / 0"| q0
    q1 -->|"1 / 1"| q1
    style S fill:none,stroke:none
```

Girdi **0111** → çıktı **0011**. Üçüncü ve dördüncü bitler okunurken bir önceki bit de 1'dir.

### Mealy'den Moore'a dönüşüm
Yöntem: Mealy makinesinde q durumuna **b çıktısıyla gelen** her geçiş için Moore makinesinde λ = b olan ayrı bir [q, b] durumu oluşturulur. Geçişler şöyle tanımlanır:

δ'([q, b], a) = [δ(q, a), λ(q, a)]

Başlangıç durumu q0'a hiç geçiş gelmiyorsa ek olarak [q0, -] gibi bir başlangıç durumu eklenir; Moore makinesinin ilk çıktısı (başlangıç durumunun çıktısı) eşdeğerlik karşılaştırmasında göz ardı edilir.

Örnek 3'teki bit tersleme makinesine uygulayalım. q0'a hem 0 hem 1 çıktısıyla geçiş geldiği için q0 iki duruma bölünür: [q0, 0] ve [q0, 1].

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
3. Örnek 4'teki Mealy makinesini Moore makinesine dönüştürünüz.
4. Mealy ve Moore makinelerinin hangi uygulama alanlarında (örn. sayaçlar, kontrol devreleri) kullanıldığını araştırınız.
