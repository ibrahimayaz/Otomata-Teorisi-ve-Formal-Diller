# Hafta 2: Özyinelemeli Tanımlar

## 1. Giriş

Formal dillerin çoğu sonsuz sayıda kelime içerir; bu nedenle elemanlarını tek tek listeleyerek tanımlanamazlar. **Özyinelemeli tanım (recursive definition)**, sonsuz bir kümeyi sonlu sayıda kuralla, kesin ve belirsizliğe yer bırakmayacak biçimde tanımlamanın standart yoludur.

Temel fikir şudur: Bir nesne, **kendisinin daha basit bir örneği** cinsinden tanımlanır. Bunun için en basit örneğin doğrudan verilmesi ve daha basit bir örnekten bir sonrakine nasıl geçileceğinin belirtilmesi yeterlidir.


### 1.1 Sezgisel Bir Örnek: Karanlık Sinema Salonu

Karanlık bir sinema salonunda kaçıncı sırada oturduğunuzu bilmediğinizi düşünün. Öğrenmek için önünüzdeki kişiye "Kaçıncı sıradasınız?" diye sorarsınız. O da bilmediği için aynı soruyu kendi önündekine sorar. Soru, en öndeki kişiye ulaşana kadar bu şekilde iletilir.

![Karanlık sinema salonunda sorunun öne doğru iletilmesi ve cevabın 1 eklenerek geri dönmesi](gorseller/sinema-ozyineleme.gif)

Animasyonda beş kişilik bir sıra yer almaktadır; en sağdaki kişi sizsiniz ve başlangıçta hiç kimse sırasını bilmemektedir. Süreç üç aşamada ilerler:

| Aşama | Ne olur? | Kullanılan kural |
|---|---|---|
| **1. Gidiş** | "Kaçıncı sıradasınız?" sorusu sizden başlayarak kişi kişi öne doğru iletilir. Henüz hiçbir cevap bilinmez; herkes önündekinin cevabını bekler. | Özyineleme kuralı (cevap öndekine bağlıdır) |
| **2. Temel durum** | Soru en öndeki kişiye ulaşır. Bu kişi cevabı doğrudan bilir: "1. sıradayım." Soru daha ileri iletilmez. | sıra(en öndeki) = 1 |
| **3. Dönüş** | Cevap arkaya doğru döner; herkes önündekinin cevabına 1 ekler: $1 + 1 = 2$, $2 + 1 = 3$, $3 + 1 = 4$, $4 + 1 = 5$. | sıra(kişi) = sıra(önündeki) + 1 |

Sonuç olarak 5. sırada olduğunuz bulunur. Özetle:

- En öndeki kişi sorunun cevabını kimseye sormadan bilir: "1. sıradayım." Bu, **temel durumdur**.
- Diğer herkes, önündekinin cevabına 1 ekleyerek kendi sırasını bulur ve arkasına iletir. Bu, **özyineleme kuralıdır**.

| | Sinema salonu | Genel ifade |
|---|---|---|
| **Temel durum** | sıra(en öndeki) = 1 | Cevabı doğrudan bilinen en basit durum |
| **Özyineleme kuralı** | sıra(kişi) = sıra(önündeki) + 1 | Problemin, daha küçük bir örneğinin çözümü cinsinden ifadesi |

Burada dikkat edilmesi gereken nokta, hiç kimsenin salonun tamamını saymamış olmasıdır. Her kişi yalnızca tek bir yerel işlem yapmış, sonuç bu işlemlerin zincirlenmesiyle ortaya çıkmıştır.

---

## 2. Özyinelemeli Tanımın Bileşenleri

Bir $S$ kümesinin özyinelemeli tanımı üç bileşenden oluşur:

| Bileşen | Cevapladığı soru | Genel biçimi |
|---|---|---|
| **1. Temel durum** | Kümenin başlangıç elemanları hangileridir? | $x_0 \in S$ |
| **2. Özyineleme kuralı** | Mevcut elemanlardan yeni elemanlar nasıl elde edilir? | $x \in S$ ise $f(x) \in S$ |
| **3. Kapanış kuralı** | Kümede başka eleman var mıdır? | 1 ve 2 ile elde edilemeyen hiçbir eleman $S$'de değildir. |

```mermaid
graph TD
    A["Temel durum<br>başlangıç elemanları kümeye alınır"] --> B["Özyineleme kuralı<br>mevcut elemanlardan yenileri üretilir"]
    B --> B
    B --> C["Kapanış kuralı<br>bunların dışındaki her şey kümenin dışındadır"]
```

Bu üç bileşen, bölümün geri kalanında **tek bir örnek** üzerinde sırayla incelenecektir.

### 2.1 Çalışma Örneği: $L$ Dili

$\Sigma = \{a, b\}$ alfabesi üzerinde $L$ dili şu üç satırla tanımlansın:

> **Örnek tanım — $L$ dili**
>
> 1. **Temel durum:** $a \in L$
> 2. **Özyineleme kuralı:** $w \in L$ ise $wb \in L$
> 3. **Kapanış kuralı:** 1 ve 2'nin sonlu sayıda uygulanmasıyla elde edilemeyen hiçbir kelime $L$'de değildir.

Aşağıdaki animasyon bu tanımın adım adım işleyişini göstermektedir. Sol panelde o anda uygulanan satır vurgulanır; sağ panelde $L$'nin o ana kadarki içeriği yer alır.

![L dilinin temel durum, özyineleme kuralı ve kapanış kuralıyla adım adım tanımlanması](gorseller/ozyinelemeli-tanim-1.gif)


### 2.2 Birinci Satır: Temel Durum

> $L$ tanımının 1. satırı: $\quad a \in L$

Temel durum, kümeye **koşulsuz olarak** ait olan elemanları belirtir. Bu satır, hiçbir ön koşul aranmadan $a$ kelimesinin $L$'de olduğunu söyler; $a$'nın üyeliği başka hiçbir kelimeye dayanmaz.

- **Nasıl tanınır:** İfadede "… ise" koşulu bulunmaz.
- **Bu satır olmasaydı:** 2. satırın uygulanabileceği hiçbir kelime bulunmazdı ve $L$ boş kalırdı.

**Bu aşamada bilinen:** $a \in L$. Başka hiçbir kelime hakkında henüz bir şey söylenemez.

### 2.3 İkinci Satır: Özyineleme Kuralı

> $L$ tanımının 2. satırı: $\quad w \in L$ ise $wb \in L$

Özyineleme kuralı, kümede **bulunduğu bilinen** bir elemandan yeni bir eleman üretir. Bu satır, $L$'deki herhangi bir kelimenin sonuna $b$ eklenmesiyle elde edilen kelimenin de $L$'de olduğunu söyler.

Bölüm 2.2'nin sonunda $L$'de olduğu bilinen tek kelime $a$ idi. Kural bu kelimeye uygulanır; ardından kendi ürettiği kelimelere tekrar tekrar uygulanır:

| Uygulama | Girdi ($w \in L$) | Çıktı ($wb \in L$) |
|---|---|---|
| 1 | $a$ (temel durumdan) | $ab$ |
| 2 | $ab$ (1. uygulamanın çıktısı) | $abb$ |
| 3 | $abb$ (2. uygulamanın çıktısı) | $abbb$ |
| ⋮ | ⋮ | ⋮ |

- **Nasıl tanınır:** Her zaman "… $\in L$ ise … $\in L$" biçimindedir; tanımlanan kümenin adı hem koşulda hem sonuçta geçer.
- **"Özyineleme" adının kaynağı:** Kural, $L$'ye ait olmayı yine $L$'ye ait olmak cinsinden ifade eder. Tablodaki gibi, her uygulamanın çıktısı bir sonraki uygulamanın girdisidir.
- **Bu satır olmasaydı:** $L$ yalnızca $\{a\}$ olurdu. Sonsuz bir kümenin tek bir satırla tanımlanabilmesini sağlayan bu kuraldır.

**Bu aşamada bilinen:** $a, ab, abb, abbb, \dots$ kelimelerinin tümü $L$'dedir. Ancak $ba$ veya $aab$ gibi kelimelerin $L$'de **olmadığı** henüz söylenemez.

### 2.4 Üçüncü Satır: Kapanış Kuralı

> $L$ tanımının 3. satırı: $\quad$ 1 ve 2 ile elde edilemeyen hiçbir kelime $L$'de değildir.

İlk iki satır yalnızca hangi kelimelerin $L$'de **olduğunu** söyler. Bölüm 2.3'ün sonunda açık kalan soru, yani $ba$ ve $aab$ gibi kelimelerin durumu, bu satırla cevaplanır:

- $ba \notin L$, çünkü her türetim $a$ ile başlar ve 2. satır yalnızca **sona** $b$ ekler; $b$ ile başlayan bir kelime elde edilemez.
- $aab \notin L$, çünkü ikinci bir $a$ üreten satır yoktur.

**Bu satır olmasaydı:** İlk iki satırı sağlayan birden çok küme bulunurdu. Örneğin $\Sigma^*$ da bu iki satırı sağlar ($a \in \Sigma^*$ ve $w \in \Sigma^*$ ise $wb \in \Sigma^*$), fakat $ba$ ve $aab$ kelimelerini de içerir. Kapanış kuralı, bu kümeler arasından **en küçüğünün** kastedildiğini belirtir.

**Bu aşamada bilinen:** $L$ tam olarak $\{a, ab, abb, abbb, \dots\}$ kümesidir; ne eksik ne fazla.

Kapanış kuralı çoğu kaynakta açıkça yazılmaz, ancak her özyinelemeli tanımda geçerli olduğu varsayılır.

### 2.5 Üç Satır Birlikte: Türetim ve Üyelik

Üç satır birlikte şu üyelik ölçütünü verir:

> Bir kelime $L$'ye aittir **ancak ve ancak** temel durumdan başlanıp özyineleme kuralı sonlu sayıda uygulanarak elde edilebiliyorsa.

Bu uygulama dizisine **türetim** denir. Aynı örnek üzerinde:

- **Üyeliği göstermek** için bir türetim yazılır: $abb \in L$, çünkü $a \Rightarrow ab \Rightarrow abb$ (1. satır bir kez, 2. satır iki kez).
- **Üye olmadığını göstermek** için hiçbir türetimin bulunamayacağı gerekçelendirilir: $ba \notin L$, çünkü $L$'nin her elemanı $a$ ile başlar.

Bölüm 2.1'deki animasyonun adımları, yukarıdaki bölümlerle şu şekilde eşleşir:

| Animasyon adımı | Uygulanan satır | Sonuç | İlgili bölüm |
|---|---|---|---|
| 1 | — | Küme başlangıçta boştur. | 2.1 |
| 2 | 1. Temel durum | $a$ kümeye alınır. | 2.2 |
| 3 | 2. Özyineleme kuralı ($w = a$) | $ab$ üretilir. | 2.3 |
| 4 | 2. Özyineleme kuralı ($w = ab$) | $abb$ üretilir. | 2.3 |
| 5 | 2. Özyineleme kuralı ($w = abb$) | $abbb$ üretilir; süreç sınırsız sürdürülebilir. | 2.3 |
| 6 | 3. Kapanış kuralı | $ba \notin L$ | 2.4 |
| 7 | 3. Kapanış kuralı | $aab \notin L$ | 2.4 |
| 8 | — | $abb \in L$; türetimi $a \Rightarrow ab \Rightarrow abb$ | 2.5 |

Sonuç olarak $L = \{a, ab, abb, abbb, \dots\}$ elde edilir; yani bir $a$ ve ardından sıfır veya daha fazla $b$. Animasyonun son karesindeki $ab^*$ gösterimi bu dilin düzenli ifade ile yazımıdır ve ilerleyen haftalarda ele alınacaktır.

---

## 3. Sayı Kümelerinin Özyinelemeli Tanımı

### 3.1 Çift Sayılar

Bu bölümde tanımlanacak kümeye $E$ adını verelim $E$ bir **sayı kümesidir** ve şu şekilde tanımlanır:

1. **Temel durum:** $0 \in E$
2. **Özyineleme kuralı:** $n \in E$ ise $n + 2 \in E$
3. **Kapanış kuralı:** 1 ve 2 ile elde edilemeyen hiçbir sayı $E$'de değildir.

![E kümesinin sayı doğrusu üzerinde 0'dan başlayıp ikişer artarak oluşması](gorseller/cift-sayilar-ozyineleme.gif)

Animasyonda küme sayı doğrusu üzerinde oluşturulmaktadır:

- **Temel durum** uygulandığında yalnızca $0$ işaretlenir.
- **Özyineleme kuralı** her uygulandığında, kümedeki son elemandan $+2$ ilerlenir: $0 \Rightarrow 2 \Rightarrow 4 \Rightarrow 6 \Rightarrow 8 \Rightarrow 10 \Rightarrow \cdots$ Her adımın girdisi bir önceki adımın çıktısıdır.
- **$3 \in E$ midir?** Hayır. $0$'dan başlayan ve ikişer artan hiçbir türetim $3$'e ulaşmaz.
- **$-2 \in E$ midir?** Hayır. $-2$ bir çift tam sayıdır; ancak kural yalnızca toplama yapar ve $0$'dan geriye doğru bir adım tanımlı değildir. Bu örnek önemli bir noktayı gösterir: **Bir kümenin elemanlarını sezgimiz değil, yazılan kurallar belirler.** Bu tanım, negatif olmayan çift tam sayıları üretmektedir.
- **$6 \in E$ midir?** Evet. Türetimi: $0 \Rightarrow 2 \Rightarrow 4 \Rightarrow 6$ (temel durum bir kez, özyineleme kuralı üç kez).

### 3.2 Doğal Sayılar

Aynı yapı, adım büyüklüğü $1$ alınarak doğal sayılar kümesini ($\mathbb{N}$) tanımlar:

1. **Temel durum:** $0 \in \mathbb{N}$
2. **Özyineleme kuralı:** $n \in \mathbb{N}$ ise $n + 1 \in \mathbb{N}$
3. **Kapanış kuralı:** 1 ve 2 ile elde edilemeyen hiçbir sayı $\mathbb{N}$'de değildir.

---

## 4. $\Sigma^*$ Kümesinin Özyinelemeli Tanımı

Hafta 1'de $\Sigma^*$, bir $\Sigma$ alfabesi üzerindeki tüm kelimelerin kümesi olarak tanıtılmıştı. Bu küme özyinelemeli olarak şöyle tanımlanır:

1. **Temel durum:** $\varepsilon \in \Sigma^*$
2. **Özyineleme kuralı:** $w \in \Sigma^*$ ve $x \in \Sigma$ ise $wx \in \Sigma^*$
3. **Kapanış kuralı:** 1 ve 2 ile elde edilemeyen hiçbir kelime $\Sigma^*$'da değildir.

**Örnek** ($\Sigma = \{a, b\}$): $aba \in \Sigma^*$, çünkü $\varepsilon \Rightarrow a \Rightarrow ab \Rightarrow aba$.

Bölüm 2'deki $L$ diliyle karşılaştırıldığında fark, kuralın izin verdiği semboldedir: $L$'de yalnızca $b$ eklenebilirken burada alfabenin her sembolü eklenebilir. Bu nedenle $\Sigma^*$, alfabe üzerindeki tüm kelimeleri içerir.

---

## 5. Özyinelemeli Fonksiyonlar

Özyineleme yalnızca küme tanımlamak için değil, **fonksiyon tanımlamak** için de kullanılır. Bu durumda temel durum fonksiyonun en basit girdideki değerini verir; özyineleme kuralı ise fonksiyonun değerini daha küçük bir girdideki değeri cinsinden ifade eder.

### 5.1 Faktöriyel

- **Temel durum:** $0! = 1$
- **Özyineleme kuralı:** $n! = n \cdot (n-1)!$, $\; n \geq 1$

Programlama gösterimiyle: `fak(0) = 1` ve `fak(n) = n * fak(n-1)`.

![fak(4) hesaplanırken çağrıların temel duruma kadar inmesi ve sonuçların geri dönmesi](gorseller/faktoriyel-ozyineleme.gif)

Animasyon, `fak(4)` değerinin hesaplanmasını iki aşamada göstermektedir. Sağ üst panelde tanımın o anda kullanılan satırı (animasyonda "taban" ve "adım" olarak etiketlenmiştir), sol panelde çağrı yığını, alt satırda ise ifadenin güncel açılımı yer alır.

**1. Aşama — İniş:** Her çağrı, sonucunu hesaplayabilmek için bir küçük girdiyle fonksiyonu yeniden çağırır ve o çağrının sonucunu bekler.

```
fak(4) = 4 · fak(3)        bekliyor
  fak(3) = 3 · fak(2)      bekliyor
    fak(2) = 2 · fak(1)    bekliyor
      fak(1) = 1 · fak(0)  bekliyor
        fak(0) = 1         temel durum; yeni çağrı açılmaz
```

**2. Aşama — Çıkış:** Temel durum değerini döndürdükten sonra bekleyen çağrılar, açılış sırasının tersine tamamlanır.

```
fak(1) = 1 · 1 = 1
fak(2) = 2 · 1 = 2
fak(3) = 3 · 2 = 6
fak(4) = 4 · 6 = 24
```

Bekleyen çağrıların tutulduğu yapıya **çağrı yığını (call stack)** denir. İniş ve çıkış aşamaları, Bölüm 1.1'deki örnekle birebir örtüşür: sorunun öne doğru iletilmesi inişe, cevabın arkaya doğru dönmesi çıkışa karşılık gelir.

> **Not:** Temel durumu bulunmayan veya özyineleme kuralı temel duruma yaklaşmayan bir tanım sonlanmaz. Kuralın her uygulamada girdiyi temel duruma **yaklaştırması** gerekir (burada $n \to n-1$).

---

## 6. Dil Tanımlama Örnekleri

**Örnek 1 — Çift uzunluklu kelimeler**

1. **Temel durum:** $\varepsilon \in L_{\text{çift}}$ (uzunluğu $0$)
2. **Özyineleme kuralı:** $w \in L_{\text{çift}}$ ve $x, y \in \Sigma$ ise $xwy \in L_{\text{çift}}$
3. **Kapanış kuralı**

Kural her uygulamada uzunluğu $2$ artırır; dolayısıyla üretilen her kelimenin uzunluğu çifttir. Türetim örneği: $\varepsilon \Rightarrow ab \Rightarrow babb$ (uzunluklar: $0, 2, 4$). Bu yapı, Bölüm 3.1'deki $n \to n + 2$ kuralının kelimelerdeki karşılığıdır.

**Örnek 2 — Palindromlar** (tersten okunuşu kendisiyle aynı olan kelimeler)

1. **Temel durum:** $\varepsilon \in L_{\text{pal}}$ ve her $x \in \Sigma$ için $x \in L_{\text{pal}}$
2. **Özyineleme kuralı:** $w \in L_{\text{pal}}$ ve $x \in \Sigma$ ise $xwx \in L_{\text{pal}}$
3. **Kapanış kuralı**

Türetim örneği: $a \Rightarrow bab \Rightarrow ababa$. Bu tanımda birden fazla temel durum bulunduğuna dikkat ediniz: $\varepsilon$ çift uzunluklu, tek sembollü kelimeler ise tek uzunluklu palindromların başlangıcıdır.

---

## 7. Özyineleme ve İterasyon

| | İterasyon (döngü) | Özyineleme |
|---|---|---|
| **Yaklaşım** | Bir işlemi koşul sağlanana kadar tekrarlar | Problemi daha küçük bir örneğine indirger |
| **Yön** | Başlangıçtan sonuca doğru ilerler | Önce temel duruma iner, sonra sonuçları birleştirerek döner |
| **Sonlanma** | Döngü koşulu ile | Temel durum ile |
| **Faktöriyel için** | $1$'den $n$'e kadar çarparak ilerle | $n! = n \cdot (n-1)!$ |

İki yaklaşım hesaplama gücü bakımından eşdeğerdir. Bu derste özyinelemeli tanımlar özellikle önemlidir; çünkü ilerleyen haftalarda görülecek düzenli ifadeler ve gramerler özyinelemeli olarak tanımlanır.

---

## 8. Alıştırmalar

**1.** $\Sigma = \{a, b, c\}$ üzerinde, **tam olarak bir tane** $a$ içeren kelimelerin dilini özyinelemeli olarak tanımlayınız.

* **Çözüm:**
  * **Temel durum:** $a \in L$
  * **Özyineleme kuralı:** $w \in L$ ve $x \in \Sigma \setminus \{a\}$ ise $xw \in L$ ve $wx \in L$
  * **Kapanış kuralı:** Bu kurallarla elde edilemeyen hiçbir kelime $L$'de değildir.

**2.** $2$'nin kuvvetlerinden oluşan $\{2^0, 2^1, 2^2, \dots\}$ kümesini özyinelemeli olarak tanımlayınız.

* **Çözüm:**
  * **Temel durum:** $1 \in P$
  * **Özyineleme kuralı:** $x \in P$ ise $2x \in P$
  * **Kapanış kuralı:** Bu kurallarla elde edilemeyen hiçbir sayı $P$'de değildir.

**3.** $\Sigma = \{0, 1\}$ üzerinde, $0$ ile başlayan kelimelerin dilini özyinelemeli olarak tanımlayınız.

* **Çözüm:**
  * **Temel durum:** $0 \in L$
  * **Özyineleme kuralı:** $w \in L$ ve $x \in \Sigma$ ise $wx \in L$ (sembol yalnızca **sona** eklenir; böylece ilk sembol değişmez)
  * **Kapanış kuralı:** Bu kurallarla elde edilemeyen hiçbir kelime $L$'de değildir.

**4. Öğrenci numarasına bağlı dizi** *(kişiye özel)*

Öğrenci numaranızın **son iki hanesini** temel durum olarak alınız. Özyineleme kuralı, her adımda öğrenci numaranızın **ilk hanesini** eklesin.

* *Örnek:* Numara **3**4501**99** ise temel durum $99$, kural $n \to n + 3$; dizi: $99, 102, 105, \dots$
* *İstenen:* Bu kümeyi tanımlayan temel durumu, özyineleme kuralını ve kapanış kuralını formal biçimde yazınız. İlk üç türetim adımını gösteriniz.

**5. Ada bağlı kelime üretimi** *(kişiye özel)*

Temel durum olarak **adınızın ilk harfini** alınız. Özyineleme kuralı, mevcut kelimenin **hem başına hem sonuna adınızın son harfini** eklesin.

* *Örnek:* Ad "AHMET" ise temel durum $A$; türetim: $A \Rightarrow TAT \Rightarrow TTATT$
* *İstenen:* Kendi adınız için temel durumu, özyineleme kuralını ve kapanış kuralını yazınız. Kuralı uygulayarak elde edilen ilk üç kelimeyi listeleyiniz.
