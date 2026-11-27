# 第4章 串 · 答案与解析

## 串的基本操作

### 单选 4.2-01

原书第 115 页 · [返回本题](../chapters/04-strings.md#单选-42-01)

C

求子串操作是从串s中截取第，个字符起长度为/的子串，A错。BD明显错。选C。

## 串的模式匹配算法——KMP算法

### 单选 4.2-02

原书第 115 页 · [返回本题](../chapters/04-strings.md#单选-42-02)

B

在KMP算法的比较过程中，主串不会回溯，所以主串的指针不会变小。选B。

### 单选 4.2-03

原书第 115 页 · [返回本题](../chapters/04-strings.md#单选-42-03)

C. D

尽管实际应用中，一般情况下简单的模式匹配算法的时间复杂度近似为。（秫+ 〃），但它的理论时间复杂度还是O（mn）.选C。KMP算法的时间复杂度为0（次+ 〃），选D。

### 单选 4.2-04

原书第 115–116 页 · [返回本题](../chapters/04-strings.md#单选-42-04)

A

1）设 next[l]=0, next[2]=lo编号 1 2 3 4

s a a a b

next 0 1

2\) j=3 时 k=next [ j -1 ] =next [ 2 ] =1,观察 S[j-1](S[2])与 S[k] (S[l])是否相等,

```text
S [2]=a, S[l]=a, S[2]=S[1],所以 next [ j ] =k+1=2 o
    I j-1=2
```

a a a b

a a a b

```text
t k=1
```

3\) j=4 时 k=next[j-l]=next[3]=2,观察 (S[3])与 S[k] (S[2])是否相等,

```text
S [3] =a, S [2] =a, S [3]=S [2],所以 next [ j ] =k+1=3»
            Ij-l=3
```

a a a b

a a a b

```text
t k=2
```

### 单选 4.2-05

原书第 116 页 · [返回本题](../chapters/04-strings.md#单选-42-05)

C

这道题采用手工求next数组的方法。先求串S=' ababaaababaa *的部分匹配值：

•的前后缀都为空，最长相等前后缀长度为0。

・，ab，的前缀{am后缀{b} = 0,最长相等前后缀长度为0。

・'aba'的前缀{a,ab}n后缀{a,ba} = {a},最长相等前后缀长度为1。

• ' abab'的前缀{a, ab, aba}0后缀{b,ab,bab} = (ab) ＞最长相等前后缀长度为2。

### 单选 4.2-06

原书第 116 页 · [返回本题](../chapters/04-strings.md#单选-42-06)

C

解析见上题，选C。注意，next数组是否整体加1都正确，需根据题意具体分析。

注意：在实际KMP算法中，为了使公式更简洁、计算简单，如果串的位序是从1开始的,则next数组才需要整体加1;如果串的位序是从0开始的，则next数组不需要整体加1。

原书关联题：[单选 4.2-05](../chapters/04-strings.md#单选-42-05)。

### 单选 4.2-08

原书第 117 页 · [返回本题](../chapters/04-strings.md#单选-42-08)

C

由题中"失配s [i]/t[j]时，i=j=5”，可知题中的主串和模式串的位序都是从0开始的（要注意灵活应变）。按照next数组生成算法，对于t有编号 0 1 2 3 4 5

t a b a a b c

next -1 0 0 1 1 2发生失配时，主串指针i不变，子串指针j回退到nextfj]位置重新比较，当s [i]/t[j]时，i=j=5,由 next 表得知 next [ j ] =next [5] =2 （位序从 0 开始）。因此，i=5, j=2»

### 单选 4.2-09

原书第 117 页 · [返回本题](../chapters/04-strings.md#单选-42-09)

B

假设位序从0开始的，按照next数组生成算法，对于S有编号 0 1 2 3 4 5

s a b a a b c

next -1 0 0 1 1 2第一趟连续比较6次，在模式串的5号位和主串的5号位匹配失败，模式串的下一个比较位置为next [5],即下一次比较从模式串的2号位和主串的5号位开始，然后直到模式串5号位和主串8号位匹配，第二趟比较4次，匹配成功。单个字符的比较次数为10次，因此选B。

### 综合 4.2-01

原书第 117–118 页 · [返回本题](../chapters/04-strings.md#综合-42-01)

【解答】

1） 当模式串中的第一个字符与主串的当前字符比较不相等时，next[l]=0,表示模式串应右移一位，主串当前指针后移一位，再和模式串的第一字符进行比较。

2） 当主串的第i个字符与模式串的第j个字符失配时，主串i不回溯，则假定模式串的第k个字符与主串的第i个字符比较，k值应满足条件l<k< j且，pi • • • Pk-i' =' Pj*” • • • Pj_i，，即k为模式串的下次比较位置。k值可能有多个，为了不使向右移动丢失可能的匹配，右移距离应该取最小，由于j-k表示右移的距离，所以取max（k}o k的最大值为j-L

3）除上面两种情况外，发生失配时，主串指针i不回溯，在最坏情况下，模式串从第1个字符开始与主串的第i个字符比较。

### 综合 4.2-02

原书第 118–119 页 · [返回本题](../chapters/04-strings.md#综合-42-02)

【解答】

1） P=Wabaac，，按照next数组生成算法，对于P有：

① 设 next [1]=0, next[2]=lo编号 1 2 3 4 5 6

s a a b a a c

next 0 1

② j=3 时 k=next [j-l]=next [2]=1,观察 S[j-1] (S[2])与 S[k] (S[l])是否相

```text
等,S[2]=a, S[l]=a, S [2] =S [1],所以 next [ j ] =k+1=2o
        Ij-l=2
```

a a b a a c

a a b a a c

```text
t k=l
```

③ j=4 时 k=next[j-l]=next[3]=2,观察 S[j-1] (S[3])与 S[k] (S[2])是否相

等，S[3]=b, S [2]=a S[3]!=S[2]=

```text
Ij-l=3
```

a a baa c

a aba a c

```text
t k=2
```

此时 k=next[k]=l,观察 S[3]与 S[k] (S[l])是否相等,S[3]=b, S[l]=a,S [3] ! =S [ 1] o k=next[k]=0,因为 k=0,所以 next [ j ] =lo

```text
Ij-l=3
```

a a b a a c

a a b a a c

```text
f k=0
```

④ j=5 时 k=next[j-l]=next[4]=l,观察 S[j-1] (S[4])与 S[k] (S[l])是否相

```text
等,S[4]=a, S[l]=a, S[4]=S[1],所以 next[j]=k+l=2o
                I j-l=4
```

a a b a a c

a a b a a c

```text
t k=1
```

⑤ j=6 时 k=next [j-l]=next [5]=2,观察 S[j-1] (S[5])与 S[k] (S[2])是否相

```text
等,S[5]=a, S[2]=a, S[5]=S[2],所以 next [ j ] =k+1=3o
                    I j-1=5
```

a a b a a c •

a a b a a c

```text
t k=2
```

最后的结果为

编号 1 2 3 4 5 6

S a a b a a .c

next 0 1 2 1 2 3也可以通过求部分匹配值表的方法来求next数组。

2）利用KMP算法的匹配过程如下。

第一趟：从主串和模式串的第一个字符开始比较，失配时i=6, j=6。

主串 a a b a a b a a b a a c

a a b a a c

第二趟：next [6] =3,主串当前位置和模式串的第3个字符继续比较，失配时i=9, j=6。

主串 a a b a a b a a b a a c

a a b a a c

第三趟：next[6]»3,主串当前位置和模式串的第3个字符继续比较，匹配成功。

主串 a a b a - a b a a b a a c

a a b a a c

## KMP算法的进一步优化

### 单选 4.2-07

原书第 116–117 页 · [返回本题](../chapters/04-strings.md#单选-42-07)

C

nextval从0开始，可知串的位序从1开始。第一步，令nextval [ 1 ] =next [ 1 ] =0o编号 1 2 3 4 5 6 7 ' 8 9 10 11 12

s a b a b a a a b a b a a

next 0 1 1 2 3 4 2 2 3 4 5 6

nextval 0 1 0 1 0 4 2 1 0 1 0 4从j=2开始，依次判断Pj是否等于Pnexttj] •若是则将next [ j ]修正为next [next [ j ]],直至两者不相等为止。由下述推理可知，答案选C。

```text
第2步: P2=b、 Pnext [2]=a, P2尹Pnext⑵,nextval [2] =next [2]=1;
第3步: P3=a、 Pnext[3)=a, P3=Pnext[3]» nextval [3] =nextval [next [3] ] =nextval [1] =0;
第4步: P4=b、 Pnext[4】=b, p4=Pnext[4],nextval [4] =nextval [next [4] ] =nextval [2] =1;
第5步: P5=a、 Pnext[5[=a, p5=Pnext(5],nextval [5] =nextval [next [5] ] =nextval [3] =0;
第6步: P6=a、Pnext[6J=b, Pe^Pnext⑹,nextval [6] =next [6]=4;
第7步: P7=a、Pnext[7]=b, P7#Pnext⑺,nextval [7] =next [7] =2;
第8步: P8=b、Pnext[8)=b, P8=Pnext[8]» nextval [8] =nextval [next [8] ] =nextval [2] =1;
第9步: p9=a、Pnext[9]~a» P9=Pnext〔9],nextval [9] =nextval [next [ 9] ] =nextval [3] =0;
```

第 10 步：Pio=b> Pnext〔i0]=b，Pio=Pnext[io]» nextval [10] =nextval [next [10]] =nextval [4 ] =1 ；

第 11 步：pn=a、Pnext[ii]=a» Pn=Pnext[ii]» nextval [11] =nextval [next [11]] =nextval [5] =0;

第12步: Pi2=a、Pnext【i2]=a, Pio=Pnext[12]» nextval [ 12] =nextval [next [ 12] ] =nextval [6] =4；

在第5步的推理中，P5=Pnext(51=a)按前面的讲解部分，应该继续让P3和Pnex"3]比较(恰好P3=Pnext[3]=i)>注意到此时nextval [3]的值已存在，故直接将nextval [5]赋值为nextval [3]«对于一般情况，nextval数组是从前往后逐步求解的，发生Pj=Pnext[j)时，因为nextval[next [ j ]]早已求得，所以直接将 nextval [ j ]赋值为 nextval [next [ j ]]。

### 拓展 4

原书第 119 页 · [返回本题](../chapters/04-strings.md#拓展-4)

**补充参考解法**（原书此题仅给题目）。若“完全匹配”按可重叠计数，先为非空模式串建立最长相等真前后缀长度数组。用 KMP 扫描主串，每次完整匹配就把计数加 1，并将已匹配的长度回退到模式串的最长相等真前后缀长度，继续扫描。例：模式串 aaa 在 aaaa 中出现 2 次。若要求不重叠，每次完整匹配后将已匹配的长度置 0。

## 原题号索引

### 4.2.5 答案与解析

单项选择题　[01](../answers/04-strings.md#单选-42-01) · [02](../answers/04-strings.md#单选-42-02) · [03](../answers/04-strings.md#单选-42-03) · [04](../answers/04-strings.md#单选-42-04) · [05](../answers/04-strings.md#单选-42-05) · [06](../answers/04-strings.md#单选-42-06) · [07](../answers/04-strings.md#单选-42-07) · [08](../answers/04-strings.md#单选-42-08) · [09](../answers/04-strings.md#单选-42-09)

综合应用题　[01](../answers/04-strings.md#综合-42-01) · [02](../answers/04-strings.md#综合-42-02)
