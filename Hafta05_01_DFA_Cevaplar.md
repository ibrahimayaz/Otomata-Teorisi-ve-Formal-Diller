# Hafta 5: DFA Soruları — Cevap Anahtarı

Başlangıç durumu dışarıdan gelen okla gösterilmiştir. Çift çemberli durumlar kabul durumlarıdır. Her diyagramda, belirtilen alfabenin her sembolü için her durumdan tam olarak bir geçiş vardır.

## 1. Tam olarak bir tane `1`

`q0` hiç `1` görülmediğini, `q1` tam bir `1` görüldüğünü, `q2` ise en az iki `1` görüldüğünü hatırlar.

```mermaid
flowchart LR
    start[ ] --> q0((q0))
    style start fill:none,stroke:none
    q0 -->|0| q0
    q0 -->|1| q1(((q1)))
    q1 -->|0| q1
    q1 -->|1| q2((q2))
    q2 -->|0,1| q2
```

## 2. En fazla iki tane `a`

`q0`, `q1` ve `q2` sırasıyla sıfır, bir ve iki `a` görüldüğünü belirtir. Üçüncü `a` sayacı ölü duruma taşır.

```mermaid
flowchart LR
    start[ ] --> q0(((q0)))
    style start fill:none,stroke:none
    q0 -->|b| q0
    q0 -->|a| q1(((q1)))
    q1 -->|b| q1
    q1 -->|a| q2(((q2)))
    q2 -->|b| q2
    q2 -->|a| qDead((qDead))
    qDead -->|a,b| qDead
```


## 3. Tek uzunluktaki kelimeler

`qEven` şimdiye kadar çift sayıda, `qOdd` tek sayıda sembol okunduğunu belirtir. Her sembol pariteyi değiştirir.

```mermaid
flowchart LR
    start[ ] --> qEven((qEven))
    style start fill:none,stroke:none
    qEven -->|a,b| qOdd(((qOdd)))
    qOdd -->|a,b| qEven
```

## 4. `01` ile başlayan kelimeler

`q0`, ilk sembolün `0` olmasını bekler; `q1`, ilk sembol `0` iken ikinci sembolü bekler. Önek tamamlandığında `qAccept` durumunda kalınır; koşulun bozulduğu durumda `qDead` durumuna geçilir.

```mermaid
flowchart LR
    start[ ] --> qStart((qStart))
    style start fill:none,stroke:none
    qStart -->|0| q0((q0))
    qStart -->|1| qDead((qDead))
    q0 -->|0| qDead
    q0 -->|1| qAccept(((qAccept)))
    qAccept -->|0,1| qAccept
    qDead -->|0,1| qDead
```

## 5. `00` ile biten kelimeler

`q0` son sembolün `0` olmadığını (veya henüz sembol okunmadığını), `q1` son sembolün `0` olduğunu, `q2` ise son iki sembolün `00` olduğunu belirtir.

```mermaid
flowchart LR
    start[ ] --> q0((q0))
    style start fill:none,stroke:none
    q0 -->|0| q1((q1))
    q0 -->|1| q0
    q1 -->|0| q2(((q2)))
    q1 -->|1| q0
    q2 -->|0| q2
    q2 -->|1| q0
```

## 6. Hem `0` hem de `1` içeren kelimeler

`qNone`, henüz sembol okunmadığını; `qOnly0` ve `qOnly1` yalnızca ilgili sembolün görüldüğünü; `qBoth` ise iki sembolün de görüldüğünü belirtir.

```mermaid
flowchart LR
    start[ ] --> qNone((qNone))
    style start fill:none,stroke:none
    qNone -->|0| qOnly0((qOnly0))
    qNone -->|1| qOnly1((qOnly1))
    qOnly0 -->|0| qOnly0
    qOnly0 -->|1| qBoth(((qBoth)))
    qOnly1 -->|0| qBoth
    qOnly1 -->|1| qOnly1
    qBoth -->|0,1| qBoth
```


## 7. Yan yana aynı sembolleri içermeyen kelimeler

`q0` son sembolün `0`, `q1` son sembolün `1` olduğunu belirtir. Aynı sembol art arda okunursa `qDead` durumuna geçilir. Başlangıç durumu da kabul durumudur; boş kelimede tekrar bulunmaz.

```mermaid
flowchart LR
    start[ ] --> qStart(((qStart)))
    style start fill:none,stroke:none
    qStart -->|0| q0(((q0)))
    qStart -->|1| q1(((q1)))
    q0 -->|0| qDead((qDead))
    q0 -->|1| q1
    q1 -->|0| q0
    q1 -->|1| qDead
    qDead -->|0,1| qDead
```

## 8. Her `a` sembolünün hemen ardından `b` gelmesi

`qReady`, yeni bir `a` veya `b` okuyabilecek durumda olunduğunu; `qNeedB`, önceki sembol `a` olduğu için sıradaki sembolün `b` olması gerektiğini belirtir. Kelime `qNeedB` durumunda biterse reddedilir.

```mermaid
flowchart LR
    start[ ] --> qReady(((qReady)))
    style start fill:none,stroke:none
    qReady -->|a| qNeedB((qNeedB))
    qReady -->|b| qReady
    qNeedB -->|b| qReady
    qNeedB -->|a| qDead((qDead))
    qDead -->|a,b| qDead
```

## 9. Bütün `a` sembollerinin bütün `b` sembollerinden önce gelmesi

`qA`, henüz `b` aşamasına geçilmediğini; `qB`, en az bir `b` okunduktan sonra `b` aşamasında olunduğunu belirtir. Bu aşamada `a` görülmesi koşulu bozar.

```mermaid
flowchart LR
    start[ ] --> qA(((qA)))
    style start fill:none,stroke:none
    qA -->|a| qA
    qA -->|b| qB(((qB)))
    qB -->|b| qB
    qB -->|a| qDead((qDead))
    qDead -->|a,b| qDead
```

## 10. `ab` alt kelimesinin tam olarak bir kez geçmesi

`q0` ve `q1`, henüz eşleşme bulunmadığını; sırasıyla son sembolün `a` olmadığını ve `a` olduğunu belirtir. `q2` ve `q3` bir eşleşme bulunduğunu, `qD` ise en az iki eşleşme bulunduğunu belirtir. `q2` ve `q3` kabul durumlarıdır.

```mermaid
flowchart LR
    start[ ] --> q0((q0))
    style start fill:none,stroke:none
    q0 -->|a| q1((q1))
    q0 -->|b| q0
    q1 -->|a| q1
    q1 -->|b| q2(((q2)))
    q2 -->|a| q3(((q3)))
    q2 -->|b| q2
    q3 -->|a| q3
    q3 -->|b| qD((qD))
    qD -->|a,b| qD
```


## 11. Üçüncü sembolü `1` olan kelimeler

`q0`, `q1` ve `q2` sırasıyla sıfır, bir ve iki sembol okunduğunu belirtir. Üçüncü sembol `1` ise kabul durumuna, `0` ise ölü duruma geçilir.

```mermaid
flowchart LR
    start[ ] --> q0((q0))
    style start fill:none,stroke:none
    q0 -->|0,1| q1((q1))
    q1 -->|0,1| q2((q2))
    q2 -->|1| qAccept(((qAccept)))
    q2 -->|0| qDead((qDead))
    qAccept -->|0,1| qAccept
    qDead -->|0,1| qDead
```

## 12. İlk ve son sembolü aynı olan kelimeler

Her durum, ilk sembolü ve şimdiye kadar okunan son sembolü tutar. `q00` ve `q11`, ilk ve son sembol aynı olduğundan kabul durumlarıdır.

```mermaid
flowchart LR
    start[ ] --> qStart((qStart))
    style start fill:none,stroke:none
    qStart -->|0| q00(((q00)))
    qStart -->|1| q11(((q11)))
    q00 -->|0| q00
    q00 -->|1| q01((q01))
    q01 -->|0| q00
    q01 -->|1| q01
    q10 -->|0| q10
    q10 -->|1| q11
    q11 -->|0| q10
    q11 -->|1| q11
```
