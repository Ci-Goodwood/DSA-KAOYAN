# 第2章 线性表 · 答案与解析

## 线性表的定义

### 单选 2.1-01

原书第 12 页 · [返回本题](../chapters/02-linear-lists.md#单选-21-01)

C •

线性表是由具有相同数据类型的有限数据元素组成的，数据元素是由数据项组成的。

### 单选 2.1-02

原书第 12–13 页 · [返回本题](../chapters/02-linear-lists.md#单选-21-02)

B

线性表定义的要求为：相同数据类型、有限序列。选项C的元素个数是无穷个，错误；选项A集合中的元素没有前后驱关系，错误；选项D属于存储结构，线性表是一种逻辑结构，不要将二者混为一谈。只有选项B符合线性表定义的要求。

### 单选 2.1-03

原书第 13 页 · [返回本题](../chapters/02-linear-lists.md#单选-21-03)

A

线性表中，除最后一个(或第一不)元素外，每个元素都只有一个后继(或前驱)元素。

## 顺序表的定义

### 单选 2.2-01

原书第 18 页 · [返回本题](../chapters/02-linear-lists.md#单选-22-01)

A

顺序表不像链表那样要在结点中存放指针域，因此存储密度较大，A正确。B和C是链表的优点。D是错误的，比如对于树形结构，顺序表显然不如链表表示起来方便。

### 单选 2.2-02

原书第 18 页 · [返回本题](../chapters/02-linear-lists.md#单选-22-02)

A

本题易误选B。注意，存取方式是指读写方式。顺序表是一种支持随机存取的存储结构，根据起始地址加上元素的序号，可以很方便地访问任意一个元素，这就是随机存取的概念。

### 单选 2.2-03

原书第 18 页 · [返回本题](../chapters/02-linear-lists.md#单选-22-03)

B

顺序表所占的存储空间=表长*sizeof (元素的类型)，表长和元素的类型显然会影响存储空间的大小。若元素为结构体类型，则元素中各字段的类型也会影响存储空间的大小。

### 单选 2.2-04

原书第 18 页 · [返回本题](../chapters/02-linear-lists.md#单选-22-04)

D

题干实际要求能最快存取第1-1、，'和，+1个元素值。A、B、C都只能从头结点依次顺序查找，时间复杂度为。(")；只有顺序表可以按序号随机存取，时间复杂度为。(1)。

### 单选 2.2-11

原书第 19 页 · [返回本题](../chapters/02-linear-lists.md#单选-22-11)

D

顺序存储需要连续的存储空间，在申请时需申请n + m个连续的存储空间，然后将线性表原来的n个元素复制到新申请的n + m个连续的存储空间的前n个单元。

## 顺序表的插入

### 单选 2.2-09

原书第 19 页 · [返回本题](../chapters/02-linear-lists.md#单选-22-09)

C

在第，个位置插入一个元素，需要移动n-i+ 1个元素，时间复杂度为O(n)。

### 单选 2.2-10

原书第 19 页 · [返回本题](../chapters/02-linear-lists.md#单选-22-10)

B

线性表元素的序号是从1开始，而在第«+1个位置插入相当于在表尾追加。

## 顺序表的删除与元素移动

### 单选 2.2-05

原书第 18 页 · [返回本题](../chapters/02-linear-lists.md#单选-22-05)

A

只有顺序表可以按序号随机存取，且在最后进行插入和删除操作时不需要移动任何元素。

### 单选 2.2-06

原书第 18 页 · [返回本题](../chapters/02-linear-lists.md#单选-22-06)

C

I解析略；II中，在最后位置插入新结点不需要移动元素，时间复杂度为O(1)； III中，被删结点后的结点需依次前移，时间复杂度为O(n)；IV中，需要后移〃 T个结点，时间复杂度为O(«)o

### 单选 2.2-08

原书第 18 页 · [返回本题](../chapters/02-linear-lists.md#单选-22-08)

C

需要将如〜a“元素依次前移一位，共移动"-(，+1)+1 =n-i个元素。

### 综合 2.2-02

原书第 19 页 · [返回本题](../chapters/02-linear-lists.md#综合-22-02)

【解答】

算法思想：扫描顺序表Z的前半部分元素，对于元素L.data[i] (0<=i<L.length/2),将其与后半部分的对应元素L. data [L. length-i-1]进行交换。

本题代码如下：

```text
void Reverse(Sqlist &L){
    ElemType temp; //辅助变量
    for(int i^O;i<L.length/2;i++){
        temp=L.data [i]; //交换 L.data [i]与 L.data [L.length-i-1 ]
        L.data[i]=L.data[L.length-i-1];
        L, data[L.length-i-1]^temp;
}
```

### 综合 2.2-03

原书第 20 页 · [返回本题](../chapters/02-linear-lists.md#综合-22-03)

[解答】

解法1：用人记录顺序表Z中不等于x的元素个数(即需要保存的元素个数)，扫描时将不等于x的元素移动到下标左的位置，并更新*值。扫描结束后修改Z的长度。

本题代码如下： ' ■- .

```text
void del_x_l(Sqlist &L,ElemType x)(
//本算法茹潮除顺序表L中所有值为x的数据元素
    int k=0,i; 〃记录值不等于x的元素个数
    for(i=0;i<L.length;i++)
        if(L.data[i]!=x)(
                L.data[k]=L.data[i];
                k++; 〃不等于x的元素增1
        }
    L.length==k; //顺序表L的长度等于k
}
```

解法2：用上记录顺序表£中等于x的元素个数，边扫描％边统计队并将不等于x的元素前移*个位置。扫描结束后修改£的长度。

本题代码如下：

```text
void del_x_2(Sqlist &L,ElemType x){
    int k=0,i=0; //k记录值等于x的元素个数
    while(i<L.length){
        if(L.data[i]==x)
                k++;
        else
```

L.data[i-k]=L.data[i]; //当前元素前移k个位置

```text
i++;
```

.

```text
L. length=L. length-k; //顺序表L的长度递减
```

此外，本题还可以考虑设头、尾两个指针= 从两端向中间移动，在遇到最左端值X的元素时，直接将最右端值非X的元素左移至值为X的数据元素位置，直到两指针相遇。但这种方法会改变原表中元素的相对位置。

### 综合 2.2-04

原书第 20–21 页 · [返回本题](../chapters/02-linear-lists.md#综合-22-04)

[解答】

在很多教材中(包括本书)指的“有序”，如无特别说明，通常是指"递增有序”。注意本题与上题的区别，因为是有序表，所以删除的元素必然是相连的整体。算法思想：先寻找值大于或等于s的第一个元素(第一个删除的元素)，然后寻找值大于f的第一个元素(最后一个删除的元素的下一个元素)，要将这段元素删除，只需直接将后面的元素前移。

本题代码如下：

```text
bool Del_s__t2 (SqList &L,ElemType s,ElemType t) {
//删除有丽律表L中值在给定值s与t之间的所有元素
    int j;
    if(s>=t||L.length==0)
        return false;
    for (i=0; i<L. lengths&L.data [i] <s; i++) ; //寻找值大于或等于 s 的第一个元素
    if(i>=L・length)
        return- false; //所有元素值均小于s,返回
```

for (j=i;j<L. lengths&L.data [j ] <=t; j++); //寻找值大于 t 的第一个元素

```text
for(;j<L.length;i++,j++)
        L.data [i] =L. data [ j ]; //前移,填补被删元素位置
L.length=i;
return true;
```

)

原书关联题：[综合 2.2-03](../chapters/02-linear-lists.md#综合-22-03)。

### 综合 2.2-05

原书第 21 页 · [返回本题](../chapters/02-linear-lists.md#综合-22-05)

【解答】

算法思想：从前向后扫描顺序表A,用&记录下元素值在s到/之间元素的个数(初始时k =

0)o对于当前扫描的元素，若其值不在s到/之间，则前移A个位置；否则执行k++。由于这样每个不在s到，之间的元素仅移动一次，因此算法效率高。

本题代码如下：

```text
bool Del_s_t(SqList &LrElemType s,ElemType t){
//删除顺段L中值在给定值s与t (要求s<t)之间的所有元素
    int i,k=0;
    if(L.length==0||s>=t)
        return false;. //线性表为空或s、t不合法,返回
    for(i=0;i<L.length;i++){
        if(L.data[i]>=s&&L.data[i]<=t)
                k++;
        else 、
```

L.data[i-k]=L.data[i]; 〃当前元素前移k个位置

```text
} //for
L. length-=k; 〃长度减小
return true;
```

)

注意：本题也可从后向前扫描顺序表，每遇到一个值在S到，之间的元素，则删除该元素，其后的所有元素全部前移。但移动次数远大于前者，效率不够高。

### 综合 2.2-06

原书第 21 页 · [返回本题](../chapters/02-linear-lists.md#综合-22-06)

【解答】

算法思想：注意是有序顺序表，值相同的元素一定在连续的位置上，用类似于直接插入排序的思想，初始时将第一个元素视为非重复的有序表。之后依次判断后面的元素是否与前面非重复有序表的最后一个元素相同，若相同，则继续向后判断，若不同，则插入前面的非重复有序表的最后，直至判断到表尾为止。

本题代码如下：

```text
bool Delete_Same(SeqList& L){
    if(L.1ength==0)
        return false;
    int ir j; 〃i存储第一个不相同的元素,j为工作指针
    for(i=0,j=l;j<L.length;j++)
        if (L.data[i] ! =L.data[ j ]) //查找下一个与上个元素值不同的元素
            L.data[++i]=L.data[j]; //找到后,将元素前移
    L.length=i+1;
    return true;
}
```

对于本题的算法，请读者用序列1,2, 2, 2, 2, 3, 3, 3,4, 4, 5来手动模拟算法的执行过程，在模拟过程中要标注i和j所指示的元素。

思考：如果将本题的有序表改为无序表，你能想到时间复杂度为。(")的方法吗？

(提示：使用散列表。)

### 综合 2.2-08

原书第 22 页 · [返回本题](../chapters/02-linear-lists.md#综合-22-08)

【解答】

算法思想：先将数组丑所+如]中的全部元素(由,a2,413,…,am, b\, b2, b„)原地逆置为(M an, am-\,如土…，4),再对前n个元素和后m个元素分别使用逆置算法，即可得到(b\, b2, a2,么,…，如)，从而实现顺序表的位置互换。

本题代码如下：

```text
typedef int DataType;
void Reverse(DataType A[],int left,int right,int arraySize){
//逆转(aleft, aleft+1, aleft+2…,aright)为(aright, aright-1, •••, aleft)
    if(left>=rightI|right>=arraySize)
        return false;
    int mid== (left+right) /2;
    for(int i=0;i<=mid-left;i++){
        DataType temp=A[left+i];
        A[left+i]=A[right-i];
        A[right-i]=temp;
    }
```

)

```text
void Exchange(DataType A[],int m,int n,int arraySize){
```

/*数组A[m+n]中，从0到存放顺序表(al, a2, a3,…，am),.从m到m+n-l存放顺序表(bl,b2,b3,…，bn),算法将这两个表的位置互换*/

```text
Reverse(A,0zm+n-1,arraySize);
Reverse(A,0,n-1,arraySize);
Reverse(A,n,m+n-1,arraySize);
```

### 综合 2.2-10

原书第 23–24 页 · [返回本题](../chapters/02-linear-lists.md#综合-22-10)

[解答】

1\) 算法的基本设计思想：

可将问题视为把数组泌转换成数组遍(a代表数组的前p个元素，3代表数组中余下的个元素)，先将。逆置得到。再将方逆置得到厂尸，最后将整个厂尸逆置得到= 设Reverse函数执行将数组逆置的操作，对abcdefgh向左循环移动3 (p = 3)个位置的过程如下：

Reverse (0,p-1)得至U cbadefgh；

Reverse (p, n-1)得至U cbahgfed；

Reverse (0, n-1)得至!J defghabc；

注：在Reverse中，两个参数分别表示数组中待转换元素的始末位置。

2\) 使用C语言描述算法如下：

```text
void Reverse(int R[]z int from,int to) {
    int i,temp;
    for(1=0;i<(to-from+1)/2;i++)
    {temp=R[from+i];R[from+i]=R[to-i];R[to-i]=temp;)
}//Reverse
void ConversR(int R[],int n,int p){
    Reverse(R,0,p-1);
    Reverse(R,p,n-1);
    Reverse(R,0,n-1);
```

3\) 上述算法中三个Reverse函数的时间复杂度分别为。(力2)、。(伽-。)/2)和。何/2),故所设计的算法的时间复杂度为O(n),空间复杂度为O(1)。

另解，借助辅助数组来实现。算法思想：创建大小为，的辅助数组S,将我中前P个整数依次暂存在S中，同时将R中后个整数左移，然后将S中暂存的p个数依次放回到R中的后续单元。时间复杂度为0(”)，空间复杂度为。伽)。

## 顺序表上基本操作的实现

### 综合 2.2-01

原书第 19 页 · [返回本题](../chapters/02-linear-lists.md#综合-22-01)

【解答】

算法思想：搜索整个顺序表，查找最小值元素并记住其位置，搜索结束后用最后一个元素填补空出的原最小值元素的位置。

本题代码如下：

```text
bool Del_Min(SqList &LZElemType &value){
//删除顺亩表L中最小值元素结点,并通过引用型参数value返回其值
//若删除成功,则返回true;否则返回false
    if(L.length==0)
        return false; //表空,中止操作返回
    value=L.data[0];
    int pos=0; 〃假定0号元素的值最小
    for(int i=1;i<L.length;i++) //循环,寻找具有最小值的元素
        if(L.data[i]<value){ //让value记忆当前具有最小值的元素
                value-L.data[i];
                pos=i;
```

)

```text
L.data[pos]=L.data[L.length-1]; //空出的位置由最后一个元素填补
L.length--;
return true; //此时,value即为最小值
```

注意：本题也可用函数返回值返回，两者的区别是：函数返回值只能返回一个值，而参数返回(引用传参)可以返回多个值。

### 综合 2.2-07

原书第 22 页 · [返回本题](../chapters/02-linear-lists.md#综合-22-07)

【解答】

算法思想：首先，按顺序不断取下两个顺序表表头较小的结点存入新的顺序表中。然后，看哪个表还有剩余，将剩下的部分加到新的顺序表后面。

本题代码如下：

```text
bool Merge(SeqList A,SeqList B,SeqList &C){
    //将有序顺序表A与B合并为一个新的有序顺序表C
    if(A.length+B.length>C.maxSize) //大于顺序表的最大长度
        return false; 、
    int i=0z j=0,k=0;
    while(i<A.length&&j<B.length){ //循环,两两比较,小者存入结果表
        if(A.data(i]<=B.data[j])
```

C.data[k++]=A.data[i++]；

```text
else
```

C.data[k++]=B.data[j++];

```text
}
while(i<A.length) //还剩一个没有比较完的顺序表
```

C.data[k++]=A.data[i++];

```text
while(j<B.length)
```

C.data [k++ ] =B..data [ j++]；

C. length=k;

```text
    return true;
}
```

注意：本算法的方法非常典型，需牢固掌握。

### 综合 2.2-09

原书第 23 页 · [返回本题](../chapters/02-linear-lists.md#综合-22-09)

【解答】

算法思想：顺序存储的线性表递增有序，可以顺序查找，也可以折半查找。题目要求“用最少的时间在表中查找数值为x的元素”，这里应使用折半查找法。

本题代码如下：

```text
void SearchExchangelnsert(ElemType A[],ElemType x)(
    int low=0, high=n-1,mid; //low和high指向顺序表下界和上界的下标
    while(low<=high){
        mid= (low+high) /2; //找中间位置
        if (A[mid] ==x) break; //找到 x,退出 while 循环
```

else if (A [mid] <x) low=mid+l; //到中点 mid 的右半部去查

```text
    else high=mid-1; //到中点mid的左半部去查
} //下面两个if语句只会执行一个
if (A[mid] ==x&&mid! =n-1) { //若最后一个元素与x相等,则不存在与其后
```

继交换的操作

```text
        t=A[mid]; A[mid]=A[mid+1]; A[mid+1]=t;
    }
    if (low>high) { //查找失败,插入数据元素x
        for (i=n-1;i>high;i --) A[i+l]=A[i]; //后移元素
        A[i+l]=x; .//插入 x
    } //结束插入
}
```

本题的算法也可写成三个函数：查找函数、交换后继函数与插入函数。写成三个函数的优点是逻辑清晰、易读。

### 综合 2.2-11

原书第 24 页 · [返回本题](../chapters/02-linear-lists.md#综合-22-11)

【解答】

1)算法的基本设计思想如下。

分别求两个升序序列S、8的中位数，设为a和3,求序列/、8的中位数过程如下：

① 若a = Z>,则a或力即为所求中位数，算法结束。

② 若a<b,则舍弃序列/中较小的一半，同时舍弃序列B中较大的一半，要求两次舍弃的长度相等。

③ 若a>代则舍弃序列幺中较大的一半，同时舍弃序列8中较小的一半，要求两次舍弃的长度相等。

在保留的两个升序序列中，重复过程①、②、③，直到两个序列中均只含一个元素时为止，较小者即为所求的中位数。

2)本题代码如下:

```text
int M__Search (int A [ ], int B [ ] z int n) {
    int sl=0,s2=0,d2=n-1,m2;
    //分别表示序列A和B的首位数、末位数和中位数
    while(si!=dl||s2!=d2){
        ml-(sl+dl)/2;
        m2=(s2+d2)/2;
        if(A[ml]==B[m2])
            return A[ml]; //满足条件①
        if(A[ml]<B[m2])( //满足条件②
            if((sl+dl)%2==0){ //若元素个数为奇数
                    sl=ml; //舍弃A中间点以前的部分且保留中间点
                    d2=m2; //舍弃B中间点以后的部分且保留中间点
            else ( //元素个数为偶数
                    sl=ml+l; //舍弃A中间点及中间点以前部分
                    d2=m2; //舍弃B中间点以后部分且保留中间点
                }
        }
        else( //满足条件③
            if((s2+d2)%2==0){ //若元素个数为奇数
                    dl=ml; //舍弃A中间点以后的部分且保留中间点
                    s2=m2; //舍弃B中间点以前的部分且保留中间点
            else ( 〃元素个数为偶数
                    dl=ml; //舍弃A中间点以后部分且保留中间点
                    s2=m2+1; //舍弃B中间点及中间点以前部分
                }
        }
    }
    return A[sl]<B[s2]? A[sl]:B[s2];
}
```

3)算法的时间复杂度为O(log2”),空间复杂度为O(1)。

### 综合 2.2-12

原书第 25 页 · [返回本题](../chapters/02-linear-lists.md#综合-22-12)

[解答】

1） 算法的基本设计思想：算法的策略是从前向后扫描数组元素，标记出一个可能成为主元素的元素Num。然后重新计数，确认Num是否是主元素。

算法可分为以下两步：

① 选取候选的主元素。依次扫描所给数组中的每个整数，将第一个遇到的整数Num保存到c中，记录Num的出现次数为1；若遇到的下一个整数仍等于Num,则计数加1,否则计数减1;当计数减到0时，将遇到的下一个整数保存到c中，计数重新记为1,开始新一轮计数，即从当前位置开始重复上述过程，直到扫描完全部数组元素。

② 判断c中元素是否是真正的主元素。再次扫描该数组，统计c中元素出现的次数，若大于”/2,则为主元素；否则，序列中不存在主元素。

2） 算法实现如下：

```text
int Majority(int A[]z int n){
    int I,c,count=1; //c用来保存候选主元素,count用来计数
    C^A[0]; ' //设置A[0]为候选主元素
    for(i=1;i<n;i++) //查找候选主元素
        if (A⑴==c)
            count++; //对A中的候选主元素计数
        else
            if(count>0) //处理不是候选主元素的情况
                count--;
            else( //更换候选主元素,重新计数
                c=A[i];
                count«l;
            }
    if(count>0)
        for(i^count=O;i<n;i++) //统计候选主元素的实际出现次数
            if(A[i]==c)
                count++;
    if(count>n/2) return c; //确认候选主元素
    else return -1; //不存在主元素
```

3）实现的程序的时间复杂度为。（《）,空间复杂度为0（1）。

说明：本题如果采用先排好序再统计的方法[时间复杂度可为0（M10g2M）],只要解答正确，最高可拿11分。即便是写出。（"2）的算法，最高也能拿10分，因此对于统考算法题，花费大量时间去思考最优解法是得不偿失的。

### 综合 2.2-13

原书第 25–26 页 · [返回本题](../chapters/02-linear-lists.md#综合-22-13)

【解答】

1）算法的基本设计思想：

要求在时间上尽可能高效，因此采用空间换时间的办法。分配一个用于标记的数组B[n],用来记录A中是否出现了 l~n中的正整数，B[0]对应正整数1, B[n-1]对应正整数n,初始化B中全部为0。由于A中含有n个整数，因此可能返回的值是l~n+l,当A中n个数恰好为1〜n时返回n+1。当数组A中出现了大于或等于0或大于n的值时，会导致1〜n中出现空余位置，返回结果必然在1〜n中，因此对于A中出现了大于或等于0或大于n的值，可以不采取任何操作。

经过以上分析可以得出算法流程:从A[0]开始遍历A,若0<A[i]<=n,则令B[A[i]-l]=l;

否则不做操作。对A遍历结束后，开始遍历数组B,若能查找到第一个满足B[i]==0的下标i,返回i + 1即为结果，此时说明A中未出现的最小正整数在1〜n之间。若B[i]全部不为0,返回i+1 （跳出循环时i=n, i + 1等于n+1）,此时说明A中未出现的最小正整数是n+L 2\) 算法实现：

```text
int findMissMin(int A[]z int n)
```

(

```text
    int i,*B; //标记数组
    B= (int *)malloc (sizeof (int)11 n) ; //分配空间
    memset(B,0,sizeof(int)*n); //赋初值为0
    for(i=0;i<n;i++)
        if(A[i]>0&&A[i]<=n) //若A[i]的值介于l~n,则标记数组B
    for(i=0;i<n;i++) //扫描数组B,找到目标值
        if (B[i]==0) break;
    return i+1; //返回结果
}
```

3\) 时间复杂度：遍历A一次，遍历B一次, 两次循环内操作步骤为0（1）量级，因此时间复杂度为0（"）。空间复杂度：额外分配了 B[n],空间复杂度为0（"）。

### 综合 2.2-14

原书第 26–27 页 · [返回本题](../chapters/02-linear-lists.md#综合-22-14)

【解答】

分析。由D=\a-b\ + \b-c\ + |c-a|N0有如下结论。

① 当a = 8 = c时，距离最小。

② 其余情况。不失一般性，假设aWbWc,观察下面的数轴:

Zq L,

b A

L\=\a- b\

```text
L2 = \b- c\
```

3 = |c — a\

```text
D = \a - b\ + \b - c\ + \c - a\ = L\ +£2 + ^3 = 2Z3
```

由。的表达式可知，事实上决定。大小的关键是a和c之间的距离，于是问题就可以简化为每次固定c找一个a,使得L-s = \c- a\最小。

1） 算法的基本设计思想

① 使用。mm记录所有已处理的三元组的最小距离，初值为一个足够大的整数。

② 集合S|、S2和S3分别保存在数组A、B、C中。数组的下标变量i=j = k = O,当z'<|S|、，y$2|且k<\S3\时（同表示集合s中的元素个数），循环执行下面的a）〜c）。

a） 计算（A[/]; B[/], C[A]）的距离。；（计算b） 若 D<Dmin,则 Omn=D；（更新。）

c） 将A[z]> B[/]、C内中的最小值的下标+1；（对照分析：最小值为a,最大值为c,这里c不变而更新a,试图寻找更小的距离Q）

③ 输出Dmin，结束。

2） 算法实现：

♦define INT_MAX 0x7fffffff .

```text
int abs_(int a) {//计算绝对值
    if (a<0) return -a;
    else return a;
}
```

bool xls_min (int a, int bz int c) {//a是否是三个数中的最小值

```text
    if(a<=b&&a<=c) return true;
    return false;
}
int f indMinofTrip (int A[ ].z int n, int B [ ], int m, int C [ ] z int p) {
    //D_min用于记录三元组的最小距离,初值赋为INT_MAX
    int i=0,j=0,k=0,D_min=INT_MAX,D;
    while (i<n&&j<m&&k<p&&D__min>0) {
        D=abs_(A[i]-B[j] )+abs_(B[j]-C[k] )+abs_(C[k]-A[i]); 〃计算 D
        if (D<D_min) D__min=D; //更新 D
        if (xls_min (A[i] rB[j],C[k])) i++; //更新 a
        else if(xls_min(B[j]zC[k]zA[i])) j++;
        else k++;
    }
    return D_min;
```

)

3)设7=(函+函+'篇福时间复杂度为0(")，空间复杂度为。(1)。

## 单链表的定义

### 单选 2.3-09

原书第 41 页 · [返回本题](../chapters/02-linear-lists.md#单选-23-09)

C

单链表设置头结点的目的是方便运算的实现，主要好处体现在：第一，有头结点后，插入和删除数据元素的算法就统一了，不再需要判断是否在第一个元素之前插入或删除第一个元素；第二，不论链表是否为空，其头指针是指向头结点的非空指针，链表的头指针不变，因此空表和非空表的处理也就统一了。

### 单选 2.3-11

原书第 41 页 · [返回本题](../chapters/02-linear-lists.md#单选-23-11)

B.  A

在带头结点的单链表中，头指针head指向头结点，头结点的next域指向第一个元素结点，head->next==NULL表示该单链表为空。在不带头结点的单链表中，head直接指向第一个元素结点，head==NULL表示该单链表为空。

### 单选 2.3-25

原书第 43 页 · [返回本题](../chapters/02-linear-lists.md#单选-23-25)

D

插入前，结点的顺序为 c→a→e→b→d。“链接地址”是指结点 next 所指的内存地址。当结点 f 插入后，a 指向 f，f 指向 e，e 指向 b。显然 a、e 和 f 的“链接地址”分别是 f、b 和 e 的内存地址，即 1014H、1004H 和 1010H。

## 单链表的建立

### 单选 2.3-07

原书第 41 页 · [返回本题](../chapters/02-linear-lists.md#单选-23-07)

D

若先建立链表，然后依次插入建立有序表，则每插入一个元素就需遍历链表寻找插入位置，即直接插入排序，时间复杂度为若先将数组排好序，然后建立链表，建立链表的时间复杂度为0(”)，数组排序的最好时间复杂度为0("10g2")，总时间复杂度为。(血Og2”)。故选D。

## 单链表的查找与插入

### 单选 2.3-06

原书第 41 页 · [返回本题](../chapters/02-linear-lists.md#单选-23-06)

C

S插入后，q成为S的前驱，而P成为S的后继，选C。

注意：可能会有读者认为选项C中的两条语句交换才正确。实际上，因为本题插入位置的前后结点都有指针指示(这与前面介绍的插入操作是不同的)，所以选项C中的语句顺序并不会造成断链。在此也提醒读者在学习过程中一定要多动脑思考，而不要生搬硬套。

### 单选 2.3-15

原书第 42 页 · [返回本题](../chapters/02-linear-lists.md#单选-23-15)

B

设单链表递增有序，首先要在单链表中找到第一个大于x的结点的直接前驱p,在p之后插入该结点。查找的时间复杂度为0("),插入的时间复杂度为O(1)，总时间复杂度为。(")。

## 单链表的删除

### 综合 2.3-01

原书第 43–44 页 · [返回本题](../chapters/02-linear-lists.md#综合-23-01)

【解答】

设f(L,X)的功能是删除以L为首结点指针的单链表中所有值等于X的结点，显然有f (L->next,x)的功能是删除以L->next为首结点指针的单链表中所有值等于x的结点。由此,可以推出递归模型如下。

终止条件：f(L,x)=不做任何事情； 若L为空表递归主体：f (L, x)=删除*匕结点;f (L->next, x); 若 L->data==x

```text
f (L, x) =f (L->next, x); 其他情况
```

本题代码如下：

```text
void Del_X_3(Linklist &L,ElemType x)(
    LNode *p; //p指向待删除结点
    if(L==NULL) 〃递归出口
        return;
    if(L->data==x){ //若L所指结点的值为x
        p=L; //删除*L,并让L指向下一结点
        L=L->next;
        free(p);
        Del_X_3(Lrx); //递归调用
```

)

```text
    else 〃若L所指结点的值不为x
} 一 Del__X_3 (L->nextr x) ; //递归调用
```

算法需要借助一个递归工作栈，深度为O(n),时间复杂度为O(n)。有读者认为直接去掉p结点会造成断链，实际上因为L为引用，是直接对原链表进行操作的，因此不会断链。

### 综合 2.3-02

原书第 44–45 页 · [返回本题](../chapters/02-linear-lists.md#综合-23-02)

【解答】

解法1：用p从头至尾扫描单链表，pre指向大p结点的前驱。若p所指结点的值为x,则删除，并让p移向下一个结点，否则让pre、p指针同步后移一个结点。

本题代码如下：

```text
void Del_X_1(Linklist &L,ElemType x){
```

LN ode *p=L->next/ *pre=L, *q; //置 p 和 pre 的初始值

```text
while(p!=NULL){
    if(p->data==x){
        q=p; //q指向被删结点
        p=p->next;
        pre->next=p; //将*q结点从链表中断开
        free(q); //释放*q结点的空间
    }
    else { //否则,pre和p同步后移
        pre=p;
        p=p->next;
    }//else
}//while
```

本算法是在无序单链表中删除满足某种条件的所有结点，这里的条件是结点的值为x。实际上，这个条件是可以任意指定的，只要修改if条件即可。比如，我们要求删除值介于mink和maxk之间的所有结点，则只需将if语句修改为if (p->data>mink &&p->data<maxk)。

解法2：采用尾插法建立单链表。用p指针扫描L的所有结点，当其值不为x时，将其链接到L之后，否则将其释放。

本题代码如下：

```text
void Del_X_2(Linklist &L,ElemType x){
    LNode *p=L->nextz *r=Lz *q //r指向尾结点,其初值为头结点
    while(p!=NULL){
        if(p->data!=x){ //*p结点值不为x时将其链接到L尾部
                r->next=p;
                r=P;
                p=p->next; //继续扫描
```

)

```text
    else { 〃*p结点值为x时将其释放
        q=p;
        p=p->next; //继续扫描
        free(q); //释放穿间
    }
}//while
r->next=NULL; //插入结束后置尾结点指针为NULL
```

上述两个算法扫描一遍链表，时间复杂度为0("),空间复杂度为O(1)。

### 综合 2.3-04

原书第 45–46 页 · [返回本题](../chapters/02-linear-lists.md#综合-23-04)

【解答】

算法思想：用p从头至尾扫描单链表，pre指向*p结点的前驱，用minp保存值最小的结点指针(初值为p), minpre指向*minp结点的前驱(初值为pre)。一边扫描，一边比较，若p->data小于minp->data,则将p、pre分别赋值给minp> minpre,如下图所示。当p扫描完毕时，minp指向最小值结点，minpre指向最小值结点的前驱结点，再将minp所指结点删除即可。

本题代码如下：

```text
LinkList Delete_Min(LinkList &L){
```

LN ode *pre=Lz *p=pre->next; //p 为工作指针，pm 指向其前驱LNode *minpre=pre, *minp=p; //保存最小值结点及其前驱

```text
        while(p!=NULL){
            if(p->data<minp->data){
                minp=p; //找到比之前找到的最小值结点更小的结点
                minpre=pre;
            }
            pre=p; //继续扫描下一个结点
            p=p->next;
    }
    minpre->next=sminp->next; //删除最小值结点
    free(minp); *
    return L;
}
```

算法需要从头至尾扫描链表，时间复杂度为0("),空间复杂度为O(1)。

若本题改为不带头结点的单链表，则实现上会有所不同，请读者自行思考。

### 综合 2.3-07

原书第 47–48 页 · [返回本题](../chapters/02-linear-lists.md#综合-23-07)

【解答】

因为链表是无序的，所以只能逐个结点进行检查，执行删除。

本题代码如下：

```text
void RangeDelete(LinkList &L,int min, int max){
    LNode *pr=Lr *p=L->link; 〃p是检测指针,pr是其前驱
    while(p!=NULL)
        if (p->data>min&&p->data<max) { //寻找到被删结点,删除
                pr->link=p->link;
                free(p);
                p=pr-*>link;
```

)

```text
            else( //否则继续寻找被删结点
                    pr=p;
            p=p->link;
        }
}
```

### 综合 2.3-09

原书第 49 页 · [返回本题](../chapters/02-linear-lists.md#综合-23-09)

【解答】

算法思想：对链表进行遍历，在每次遍历中找出整个链表的最小值元素，输出并释放结点所占空间；再查找次小值元素，输出并释放空间，如此下去，直至链表为空，最后释放头结点所占存储空间。该算法的时间复杂度为0(/)。

本题代码如下：

```text
void Min__Delete (LinkList Shead) {
    while (head->next !>=NULL) { //循环到仅剩头结点
        LNode *pres=head; //pre为元素最小值结点的前驱结点的指针
        LNode *p=s:pre->next; //P为工作指针
        LNode *u; //指向被删除结点
        while(p->next!=NULL){
                if(p->next->data<pre->next->data)
                    pre=p; //记住当前最小值结点的前驱
            p=p->next;
        }
        print (pre->next->data) ; //输出元素最小值结点的数据
        u=pre->next; 〃删除元素值最小的结点,释放结点空间
        pre->next=u->next;
        free(u);
    }
    free (head); 〃释放头结点
}
```

若题设不限制数组辅助空间的使用，则可先将链表的数据复制在数组中，再采用时间复杂度为。(血0g2”)的排序算法进行排序，然后将数组元素输出，时间复杂度为0("10g2”)。

### 综合 2.3-12

原书第 50–51 页 · [返回本题](../chapters/02-linear-lists.md#综合-23-12)

【解答】

算法思想：由于是有序表，所有相同值域的结点都是相邻的。用p扫描递增单链表L,若*p结点的值域等于其后继结点的值域，则删除后者，否则p移向下一个结点。

本题代码如下：

```text
void Del__Same (LinkList &L) {
    LNode *p=L->nextz *q; //p为扫描工作指针
    if (p==NULL)
        return;
    while(p->next!=NULL){
        q=p->next; //q指向*p的后继结点
        if (p->data=s=q->data) { //找到重复值的结点
            p->next=q->next; //释放*q结点
                free(q); //释放相同元素值的结点
```

)

```text
    else
        p=p->next;
}
```

本算法的时间复杂度为0("),空间复杂度为O(1)。

本题也可采用尾插法，将头结点摘下，然后从第一结点开始，依次与己经插入结点的链表的最后一个结点比较，若不等则直接插入，否则将当前遍历的结点删除并处理下一个结点，直到最后一个结点为止。

### 综合 2.3-24

原书第 58–59 页 · [返回本题](../chapters/02-linear-lists.md#综合-23-24)

【解答】

1)算法的基本设计思想：

・算法的核心思想是用空间换时间。使用辅助数组记录链表中已出现的数值，从而只需对链

表进行一趟扫描。

•因为|data|W〃，故辅助数组q的大小为〃+1,各元素的初值均为0。依次扫描链表中的各结点，同时检查q [ I data | ]的值，若为0则保留该结点，并令q[ I data | ] =1；否则将该结点从链表中删除。

2\) 使用C语言描述的单链表结点的数据类型定义：

```text
typedef struct node (
    int data;
    struct node *link;
INODE;
Typedef NODE *PNODE;
```

3\) 算法实现如下：

```text
void func (PNODE h,int n){
    PNODE p=h,r;
    int *qzm;
```

q= (int *)malloc (sizeof (int) * (n+1) ) ; //申请 n+1 个位置的辅助空间

```text
    for (int i=0;i<n+l;i++) //数组元素初值置 0
        *(q+i)=0;
    while(p->link!-NULL){
        m=p->iink->data>0? p~>link->data:-p->link->data;
        if (* (q+m) ==0) { //判断该结点的data是否己出现过
            * (q+m)=l; //首次出现
            p=p->link; //保留
        }
        else( //重复出现
            r=p~>link; //删除
            p->link=r->link;
            free (r);
        }
} .
    free(q);
```

4)参考答案所给算法的时间复杂度为。(巾)，空间复杂度为

## 单链表上基本操作的实现

### 单选 2.3-08

原书第 41 页 · [返回本题](../chapters/02-linear-lists.md#单选-23-08)

C

先遍历长度为m的单链表，找到该单链表的尾结点，然后将其next域指向另一个单链表的首结点，其时间复杂度为O(m).

### 单选 2.3-10

原书第 41 页 · [返回本题](../chapters/02-linear-lists.md#单选-23-10)

B

删除单链表的最后一个结点需置其前驱结点的指针域为NULL,需要从头开始依次遍历找到该前驱结点，需要0(”)的时间，与表长有关。其他操作均与表长无关，读者可自行模拟。

### 综合 2.3-03

原书第 45 页 · [返回本题](../chapters/02-linear-lists.md#综合-23-03)

【解答】

考虑到从头到尾输出比较简单。求解本题时，我们会很自然地想到借助上题中的链表逆置法,改变链表的方向，然后就可从头到尾实'现反向输出。

此外，本题还可借助一个栈来实现，每经过一个结点时，将该结点放入栈中。遍历完整个链

表后，再从栈顶开始输出结点值即可。(—

```text
L->next!=NULL; 打印输出 结束)
```

这种实现方法请读者在学习完第3章后 Vf 函数调用自行思考(实现时可直接使用栈的基本

```text
操作函数)。 L->next!=NULL; 打印输出
```

函数调用

既然能用栈的思想解决，我们也就很自然地联想到了用递归来实现。每当 L->next!=NULL; 打印输出函数调用访问一个结点时，先递归输出它后面的结点，再输出该结点自身，这样链表就 L->next==NULL;

不再调用 打印输出

反向输出了，如右图所示。

本题代码如丁：

```text
void R__Print (LinkList L) {
    if(L->next!=NULL){
        R_Print (L->next) ; //递归
```

)//if

```text
        if (L!=NULL) print (L->data) ; //输出函数
}
void R_Ignore_Head(LinkList L){
    if (L->next! =NULL) R__Print (L->next);
```

)

原书关联题：[综合 2.3-02](../chapters/02-linear-lists.md#综合-23-02)。

### 综合 2.3-05

原书第 46–47 页 · [返回本题](../chapters/02-linear-lists.md#综合-23-05)

【解答】

解法1：将头结点摘下，然后从第一结点开始，依次插入到头结点的后面(头插法建立单链

表)，直到最后一个结点为止，这样就实现了链表的逆置，如下图所示。

本题代码如下:

```text
LinkList Reverse__l (LinkList L) {
    LNode *p, *r; //P为工作指针,r为p的后继,以防断链
    p=L->next; //从第一个元素结点开始
    L->next=NULL; 〃先将头结点L的next域置为NULL
    while(p!=NULL)( //依次将元素结点摘下
        r=p->next; .//暂存P的后继
        p->next=L->next; //将P结点插入到头结点之后
        L->next-p;
        p=r;
```

)

```text
    return L;
}
```

解法2：大部分辅导书都只介绍解法1,这对读者的理解和思维是不利的。为了将调整指针这个复杂的过程分析清楚，我们借助图形来进行直观的分析。

假设pre、p和r指向3个相邻的结点，如下图所示。假设经过若干操作后，*pre之前的结点的指针都己调整完毕，它们的next都指向其原前驱结点。现在令*p结点的next域指向*pre结点，注意到一旦调整指针的指向，*p的后继结点的链就会断开，为此需要用r来指向原*p的后继结点。处理时需要注意两点：一是在处理第一个结点时，应将其next域置为NULL,而不是指向头结点(因为它将作为新表的尾结点)；二是在处理完最后一个结点后，需要将头结点的指针指向它。

pre P r

本题代码如下：

LinkList Reverse__2 (LinkList L) (

```text
LNode *prer *p=L->nextz *r=p->next; '
p->next=NULL; 〃处理第一个结点
while (r! =NULL) { //r为空,则说明p为最后一个结点
    pre=p; //依次继续遍历
    p=r;
        r=r->next;
        p->next=pre; //指针反转
    }
    L->next=p; //处理最后一个结点
    return L;
}
```

上述两个算法的时间复杂度为0(”),空间复杂度为O(1)。

### 综合 2.3-06

原书第 47 页 · [返回本题](../chapters/02-linear-lists.md#综合-23-06)

【解答】

算法思想：采用直接插入排序算法的思想，先构成只含一个数据结点的有序单链表，然后依次扫描单链表中剩下的结点(直至p==NULL为止)，在有序表中通过比较查找插入*p的前驱结点*pre,然后将插入到★pre之后，如下图所示。

本题代码如下:

```text
void Sort(LinkList &L)(
    LNode *p=L->next,*pre;
    LNode *r=p->next; //r保持*p后继结点指针,以保证不断链
    p->next-NULL; //构造只含一个数据结点的有序表
    p=r;
    while(p!=NULL){
        r=p->next; //保存*P的后继结点指针
        pre=L;
        while(pre->next!=NULL&&pre->next->data<p->data)
            pre=pre->next; //在有序表中查找插入的前驱结点★pre
        p->next=pre->next; //将插入到*pre之后
        pre->next=p;
        p=r; //扫描原单链表中剩下的结点
```

)

```text
}
```

细心的读者会发现该算法的时间复杂度为0(/),为达到最佳的时间性能，可先将链表的数据复制到数组中，再采用时间复杂度为0("10g2")的排序算法进行排序，然后将数组元素依次插入到链表中，此时的时间复杂度为O(nlog2n),显然这是以空间换时间的策略。

### 综合 2.3-08

原书第 48–49 页 · [返回本题](../chapters/02-linear-lists.md#综合-23-08)

【解答】

两个单链表有公共结点，即两个链表从某一结点开始，它们的next都指向同一个结点。由于每个单链表结点只有一个next域，因此从第一个公共结点开始，之后它们所有的结点都是重合的，不可能再出现分叉。所以两个有公共结点而部分重合的单链表，拓扑形状看起来像Y,而不可能像X。

本题极容易联想到“蛮”方法：在第一个链表上顺序遍历每个结点，每遍历一个结点，在第二个链表上顺序遍历所有结点，若找到两个相同的结点，则找到了它们的公共结点。显然，该算法的时间复杂度为O(lenlxlen2)o接下来我们试着去寻找一个线性时间复杂度的算法。先把问题简化：如何判断两个单向链表有没有公共结点？应注意到这样一个事实：若两个链表有一个公共结点，则该公共结点之后的所有结点都是重合的，即它们的最后一个结点必然是重合的。因此，我们判断两个链表是不是有重合的部分时，只需要分别遍历两个链表到最后一个结点。若两个尾结点是一样的，则说明它们有公共结点，否则两个链表没有公共结点。

然而，在上面的思路中，顺序遍历两个链表到尾结点时，并不能保证在两个链表上同时到达尾结点。这是因为两个链表长度不一定一样。但假设一个链表比另一个长左个结点，我们先在长的链表上遍历《个结点，之后再同步遍历，此时我们就能保证同时到达最后一个结点。由于两个链表从第一个公共结点开始到链表的尾结点，这一部分是重合的，因此它们肯定也是同时到达第一公共结点的。于是在遍历中，第一个相同的结点就是第一个公共的结点。

根据这一思路中，我们先要分别遍历两个链表得到它们的长度，并求出两个长度之差。在长的链表上先遍历长度之差个结点之后，再同步遍历两个链表，直到找到相同的结点，或者一直到链表结束。此时，该方法的时间复杂度为。(lenl+len2)。

本题代码如下：

LinkList Search_lst__Common (LmkList LI, LmkList L2) (

```text
int dist;
int lenl=Length (LI), len2=Length (L2); 〃计算两个链表的表长
LinkList longList, shortList; //分别指向表长较长和较短的链表
if (lenl>len2) { .//L1 表长较长
    longList=Ll->next; shortList=L2->next;
    dist=lenl-len2; //表长之差
}
else{ 〃L2表长较长
    longList=sL2->next; shortList=Ll->next;
    dist=len2-lenl; //表长之差
}
while(dist--) //表长的链表先遍历到第dist个结
```

点，然后同步

```text
    longLists=longList->next;
while(longList!-NULL){ //同步寻找共同结点
    if (longList=s=shortList) 〃找到第一个公共结点
        return longList;
    else( //继续同步寻找
        longList=longList->next;
        shortList=shortList->next;
```

)

```text
    }//while
    return NULL;
}
```

### 综合 2.3-10

原书第 49–50 页 · [返回本题](../chapters/02-linear-lists.md#综合-23-10)

【解答】

算法思想：设置一个访问序号变量(初值为0),每访问一个结点序号自动加1,然后根据序号的奇偶性将结点插入到A表或B表中。重复以上操作直到表尾。

本题代码如下:

```text
LinkList DisCreat_1(LinkList &A){
    int i=0; 〃i记录表A中结点的序号
    LinkList B=(LinkList)malloc(sizeof(LNode)); //创建B表表头
    B->next=NULL; //B表的初始化
    LNode *ra=Az *rb=B,*p //ra和rb将分别指向将创建的A表和B
```

表的尾结点

```text
    p=A->next; //p为链表工作指针,指向待分解的结点
    A->next-NULL; //置空新的A表
    while(p!=NULL)(
        i++; //序号加1
        if(i%2==0){ //处理序号为偶数的链表结点
            rb->next=sp; //在B表尾插入新结点
            rb=p; //rb指向新的尾结点
        }
        else( //处理原序号为奇数的结点
            ra->next~p; //在A表尾插入新结点
            ra=p;
    p=p->next; 〃将p恢复为指向新的待处理结点
} //while 结束
ra->next=NULL;
rb->next=NULL;
return B;
```

为了保持原来结点中的顺序，本题采用尾插法建立单链表。此外，本算法完全可以不用设置序号变量owhile循环中的代码改为将结点插入到表A中并将下一结点插入到表B中，这样while中第一处理的结点就是奇数号结点，第二处理的结点就是偶数号结点。

### 综合 2.3-11

原书第 50 页 · [返回本题](../chapters/02-linear-lists.md#综合-23-11)

【解答】

算法思想：采用上题的思路，不设序号变量。二者的差别仅在于对B表的建立不采用尾插法,而是采用头插法。

本题代码如下：

```text
LinkList DisCreat_2(LinkList &A) {
```

LinkList B= (LinkList)malloc (sizeof (LNode)); 〃创建 B 表表头

```text
B->next=NULL; //B表的初始化
LNode *p-A->next,*q; //p为工作指针
LNode *ra-A; //ra始终指向A的尾结点
while(p!=NULL)(
    ra->next=p; ra=p; //将*?链到A的表尾
    p=p->next;
    if(p!=NULL){
        q=p->next; //头插后,*?将断链,因此用q记忆*p的后继
        p->nextssB->next; 〃将*p插入到B的前端
        B->next=p;
        p=q;
    }
}
ra->next=NULL; //A尾结点的next域置空
return B;
```

该算法特别需要注意的是，采用头插法插入结点后，*p的指针域已改变，若不设变量保存其后继结点，则会引起断链，从而导致算法出错。

原书关联题：[综合 2.3-10](../chapters/02-linear-lists.md#综合-23-10)。

### 综合 2.3-13

原书第 51 页 · [返回本题](../chapters/02-linear-lists.md#综合-23-13)

【解答】

算法思想：两个链表已经按元素值递增次序排序，将其合并时，均从第一个结点起进行比较,将小的结点链入链表中，同时后移工作指针。该问题要求结果链表按元素值递减次序排列，故新链表的建立应该采用头插法。比较结束后，可能会有一个链表非空，此时用头插法将剩下的结点依次插入新链表中即可。

本题代码如下：

```text
void MergeList(LinkList &La, LinkList &Lb ){
    LNode *r,*pa=La->nextr *pb=Lb->next; //分别是表La和Lb的工作指针
    La->next=NULL; //La作为结果链表的头指针,先将结果
```

链表初始化为空

```text
while(pa&&pb) //当两链表均不为空时,循环
    if(pa->data<=pb->data) {
        r=pa->next; //r暂存pa的后继结点指针
        pa->next=La->next;
        La->next=pa; 〃将pa结点链于结果表中,同时逆置
```

(头插法)

```text
pa=r; 〃恢复pa为当前待比较结点
```

)

```text
else(
    r=spb->next; //r暂存pb的后继结点指针
    pb->next=sLa->next;
    La->next=pb; //将pb结点链于结果表中,同时逆置
```

(头插法)

```text
        pb=r; //恢复pb为当前待比较结点
    }
if(pa)
    pb=pa; //通常情况下会剩一个链表非空,处理
```

剩下的部分

```text
    while(pb){ //处理剩下的一个非空链表
        r=pb->next; //依次插入到La中(头插法)
        pb->next=La->next;
        La->next=pb;
        pb=r;
    free(Lb);
}
```

### 综合 2.3-14

原书第 51–52 页 · [返回本题](../chapters/02-linear-lists.md#综合-23-14)

【解答】

算法思想：表A、B都有序，可从第一个元素起依次比较A、B两表的元素，若元素值不等,则值小的指针往后移，若元素值相等，则创建一个值等于两结点的元素值的新结点，使用尾插法插入到新的链表中，并将两个原表指针后移一位，直到其中一个链表遍历到表尾。

本题代码如下:

```text
void Get_Common(LinkList A,LinkList B){
    LNode *p=A->next,*q=B->next,*rz *s;
    LinkList C=(LinkList)malloc(sizeof(LNode)); //建立表c
    r=C; //r始终指向C的尾结点
    while(p!=NULL&&q!=NULL)( //循环跳出条件
        if(p->data<q->data)
            p=p->next; //若A的当前元素较小,后移指针
        else if(p->data>q->data)
                q«=q->next; //若B的当前元素较小,后移指针
        else ( 〃找到公共元素结点
                s=(LNode*)malloc(sizeof(LNode));
                s->data=p->data; 〃复制产生结点*s
                r->next=s; //将*$链接到C上(尾插法)
                r^s;
            p=p->next; //表A和B继续向后扫描
                q=q->next;
        }
    }
    r->next=NULL; //置C尾结点指针为空
```

### 综合 2.3-15

原书第 52–53 页 · [返回本题](../chapters/02-linear-lists.md#综合-23-15)

【解答】

算法思想：采用归并的思想，设置两个工作指针pa和pb,对两个链表进行归并扫描，只有同时出现在两集合中的元素才链接到结果表中且仅保留一个，其他的结点全部释放。当一个链表遍历完毕后，释放另一个表中剩下的全部结点。

本题代码如下：

```text
LinkList Union(LinkList &la,LinkList &lb){
    LNode *pa=la->next; //设工作指针分别为pa和pb
    LNode *pb=lb->next;
    LNode *uz *pc=sla; //结果表中当前合并结点的前驱指针pc
    while(pa&&pb){
        if(pa->data==pb->data){ //交集并入结果表中
            pc->next=pa; //A中结点链接到结果表
            pc=pa;
            pa=pa->next;
            u=pb; //B中结点释放
            pb=pb->next;
                free(u);
        }
```

else if (pa->data\<pb->data) ( //若A中当前结点值小于B中当前结点值

```text
        u=pa;
        pa=pa->next; //后移指针
        free (u); //释放A中当前结点
    }
    else( //若B中当前结点值小于A中当前结点值
        u=pb;
        pb=pb->next; //后移指针
        free(u); //释放B中当前结点
} //while 结束
while(pa){ //B已遍历完,A未完
        u=pa;
    pa=pa~>next;
        free(u); //释放A中剩余结点
while(pb){ //A已遍历完,B未完
        u=pb;
    pb=pb->next;
        free(u); //释放B中剩余结点
pc->next=NULL; //置结果链表尾指针为NULL
free(lb); //释放B表的头结点
return la;
```

链表归并类型的试题在各学校历年真题中出现的频率很高，故应扎实掌握解决此类问题的思想。该算法的时间复杂度为O(lenl+len2),空间复杂度为O(1)。

### 综合 2.3-16

原书第 53 页 · [返回本题](../chapters/02-linear-lists.md#综合-23-16)

【解答】

算法思想：因为两个整数序列已存入两个链表中，操作从两个链表的第一个结点开始，若对应数据相等，则后移指针；若对应数据不等，则A链表从上次开始比较结点的后继开始，B链表仍从第一个结点开始比较，直到B链表到尾表示匹配成功。A链表到尾而B链表未到尾表示失败。

操作中应记住A链表每次的开始结点，以便下次匹配时好从其后继开始。

本题代码如下：

```text
int Pattern(LinkList A,LinkList B){
    LNode *p=A; //p为A链表的工作指针,本题假定A和B均无头结点
    LNode *pre=p; //pre记住每趟比较中A链表的开始结点
    LNode *q=B; 〃q是B链表的工作指针
    while (p&&q)
```

if (p->data==q->data) ( 〃结点值相同

```text
        p=p->next;
        q==q->next;
    else(
        pre=pre->next;
        p=pre; //A链表新的开始比较结点
        q=B; //q从B链表第一个结点开始
if(q==NULL) //B己经比较结束
    return 1; //说明B是A的子序列
else
    return 0; 〃B不是A的子序列
```

注意：该题其实是字符串模式匹配的链式表示形式，读者应该结合字符串模式匹配的内容重新考虑能否优化该算法。

### 综合 2.3-22

原书第 56–57 页 · [返回本题](../chapters/02-linear-lists.md#综合-23-22)

【解答】

1） 算法的基本设计思想如下：

问题的关键是设计一个尽可能高效的算法，通过链表的一次遍历，找到倒数第k个结点的位置。算法的基本设计思想是：定义两个指针变量P和q,初始时均指向头结点的下一个结点（链

表的第一个结点），P指针沿链表移动；当P指针移动到第k个结点时，q指针开始与P指针同步移动；当P指针移动到最后一个结点时，q指针所指示结点为倒数第k个结点。以上过程对链

表仅进行一遍扫描。

2） 算法的详细实现步骤如下:

① count=0, P和q指向链表表头结点的下一个结点。

② 若p为空，转⑤。

③ 若count等于k,则q指向下一个结点；否则，count=count+l«

④ p指向下一个结点，转②。

⑤ 若count等于k,则查找成功，输出该结点的data域的值，返回1；否则，说明k值超过了线性表的长度，查找失败，返回0。

⑥ 算法结束。

3)算法实现如下:

```text
    typedef int ElemType; //链表数据的类型定义
    typedef struct LNode( //链表结点的结构定义
        ElemType data; //结点数据
        struct LNode *link; //结点链接指针
    }LNode, *LinkList;
int Search_k(LinkList list, int k) {
    LNode *p=list->linkz *q=list->link; 〃指针p、q指示第一个结点
    int count=0;
    while(p!=NULL){ //遍历链表直到最后一个结点
        if (count<k) count++; 〃计数,若count<k只移动p
        else q=q->link;
        p=p->link; //之后让p、q同步移动
```

)//while

```text
    if(count<k)
        return 0; 〃查找失败返回0
    else ( //否则打印并返回1
    printf(M%dH,q~>data);
    return 1;
    }
} //Search__k
```

评分说明：若所给出的算法采用一遍扫描方式就能得到正确结果，可给满分15分；若采用两遍或多遍扫描才能得到正确结果，最高分为10分。若采用递归算法得到正确结果，最高给10分；

若实现算法的空间复杂度过高(使用了大小与k有关的辅助数组)，但结果正确，最高给10分。

### 综合 2.3-23

原书第 57–58 页 · [返回本题](../chapters/02-linear-lists.md#综合-23-23)

【解答】

本题的结构体是单链表，采用双指针法。用指针p、q分别扫描strl和str2,当p、q指向同一个地址时，即找到共同后缀的起始位置。

1\) 算法的基本设计思想如下：

① 分别求出strl和str2所指的两个链表的长度zw和"。

② 将两个链表以表尾对齐：令指针p、q分别指向strl和str2的头结点，若mNn,则指针P先走，使p指向链表中的第m-n + 1个结点；若m <n,则使q指向链表中的第n-m+l个结点，即使指针p和q所指的结点到表尾的长度相等。

③ 反复将指针p和q同步向后移动，当p、q指向同一位置时停止，即为共同后缀的起始位置，算法结束。

2\) 本题代码如下：

```text
typedef struct Node(
    char data;
    struct Node *next;
JSNode;
```

/*求链表长度的函数*/

```text
int listlen(SNode *head)(
    int len=0;
    while(head~>next!^NULL)(
        len++;
        head=head->next;
    }
    return len;
}
```

/*找出共同后缀的起始地址"

```text
SNode* find_addr(SNode *strl,SNode *str2){
    int m,n;
    SNode *p,*q;
    m=listlen(strl); //求strl的长度
    n=listlen(str2); //求str2的长度
    for(p=strl;m>n;m-- —) //若m>n,使p指向链表中的第m-n+1个结点
            p=p->next;
    for(q=str2;m<n;n--) //若m<n,使q指向链表中的第n-m+l个结点
        q=q->next;
```

while (p->next! =NULL&&p~>next! =q->next) ( //将指针 p 和 q 同步向后移动

```text
p=p->next;
q=q->next;
```

)//while

```text
return p->next; //返回共同后缀的起始地址
```

3)时间复杂度为O(lenl + len2)或O(max(lenl, Ien2)),其中lenl、len2分别为两个链表的长度。

### 综合 2.3-25

原书第 59 页 · [返回本题](../chapters/02-linear-lists.md#综合-23-25)

【解答】

1\) 算法的基本设计思想

先观察£ = (a1,a2,a3,---,a„_2,a„_|,a„)和〃= 发现〃是由 L 摘取第一个元素，再摘取倒数第一个元素……依次合并而成的。为了方便链表后半段取元素，需要先将匕后半段原地逆置［题目要求空间复杂度为O(1),不能借助栈］,否则每取最后一个结点都需要遍历一次链表。①先找出链表Z的中间结点，为此设置两个指针p和q,指针p每次走一步，指针q每次走两步，当指针q到达链尾时，指针p正好在链表的中间结点；②然后将Z的后半段结点原地逆置。③从单链表前后两段中依次各取一个结点，按要求重排。

2\) 算法实现

```text
void change_list(NODE*h){
    NODE *p,*q,*r,*s;
    p=q=h;
    while (q->next! =NULL) { //寻找中间结点
        p=p->next; 〃p 走一步
        q=q->next;
        if (q->next! =NULL) q=q->next; //q 走两步
    q=p->next; //p所指结点为中间结点,q为后半段链表的首结点
    p->next=NULL;
    while(q!=NULL)( 〃将链表后半段逆置
        r=q->next;
        q->next=p->next;
        p->next=q;
        q=r;
    }
    s=h->next; //S指向前半段的第一个数据结点,即插入点
    q=p->next; //q指向后半段的第一个数据结点
    p->next=NULL;
    while(q!=NULL) ( //将链表后半段的结点插入到指定位置
        r=q->next; //r指向后半段的下一个结点
        q->next=s->next; 〃将q所指结点插入到S所指结点之后
        s->next=q;
        s=q->next; //s指向前半段的下一个插入点
        q=r;
    }
}
```

3)第1步找中间结点的时间复杂度为0("),第2步逆置的时间复杂度为0("),第3步合并链表的时间复杂度为O(n)，所以该算法的时间复杂度为。(")。

## 双链表

### 单选 2.3-13

原书第 42 页 · [返回本题](../chapters/02-linear-lists.md#单选-23-13)

D

为了在p之前插入结点q,可以将p的前一个结点的next域指向q,将q的next域指向p,将q的prior域指向p的前一个结点，将p的prior域指向q。仅D满足条件。

### 单选 2.3-14

原书第 42 页 · [返回本题](../chapters/02-linear-lists.md#单选-23-14)

A

与上一题的分析基本类似，只不过这里是删除一个结点，注意将p的前、后两结点链接起来。

关键是要保证在结点指针的修改过程中不断链！

注意，请读者仔细对比上述两题，弄清双链表的插入和删除方法。

原书关联题：[单选 2.3-13](../chapters/02-linear-lists.md#单选-23-13)。

### 单选 2.3-16

原书第 42 页 · [返回本题](../chapters/02-linear-lists.md#单选-23-16)

D

在插入和删除操作上，单链表和双链表都不用移动元素，都很方便，但双链表修改指针的操作更为复杂，A错误。双链表中可以快速访问任何一个结点的前驱和后继结点，D正确。

### 综合 2.3-20

原书第 55 页 · [返回本题](../chapters/02-linear-lists.md#综合-23-20)

【解答】

此题主要考查双链表的查找、删除和插入算法。

算法思想：首先在双向链表中查找数据值为x的结点，查到后，将结点从链表上摘下，然后顺着结点的前驱链查找该结点的插入位置(频度递减，且排在同频度的第一个，即向前找到第一个比它的频度大的结点，插入位置为该结点之后)，并插入到该位置。

本题代码如下：,八一

```text
DLinkList Locate(DLinkList &L,ElemType x){
    DNode *p=L->nextr *q; //p为工作指针,q为p的前驱,用于查找插入位置
    while(p&&p->data * =x)
        p=p->next; //查找值为x的结点
    if(!p)
        exit (0) ; //不存在值为x的结点
    else{
        p->freq++; //令元素值为x的结点的freq域加1
        if(p->pre==L||p->pre->freq>p->freq)
            return p; 〃p是链表首结点,或freq值小于前驱
        if(p->next!=NULL) p->next->pre=p->pre;
```

p->pre->next=p->next; 〃将p结点从链表上摘下

```text
q=p->pre; //以下查找p结点的插入位置
while(q!=L&&q->freq<=p->freq)
        q=q->pre;
.p->next=q->next;
```

if (q->next! =NULL) q->next->pre=p; //将 p 结点排在同频率的第—个

```text
        p->pre=sq;
        q->next=p;
    }
    return p; //返回值为x的结点的指针
}
```

## 循环链表

### 单选 2.3-17

原书第 42 页 · [返回本题](../chapters/02-linear-lists.md#单选-23-17)

D

循环双链表L判空的条件是头结点(头指针)的prior和next域都指向它自身。

### 单选 2.3-18

原书第 42 页 · [返回本题](../chapters/02-linear-lists.md#单选-23-18)

A

在链表的末尾插入和删除一个结点时，需要修改其相邻结点的指针域。而寻找尾结点及尾结点的前驱结点时，只有带头结点的双循环链表所需要的时间最少。

### 单选 2.3-19

原书第 42 页 · [返回本题](../chapters/02-linear-lists.md#单选-23-19)

C

对于A,删除尾结点*p时，需要找到*?的前一个结点，时间复杂度为。(“)。对于B,删除首结点*p时，需要找到*?结点，这里没有直接给出头结点指针，而通过尾结点的prior指针找到*?结点的时间复杂度为。(")。对于D,删除尾结点*p时，需要找到+p的前一个结点，时间复杂度为0(")。对于C,执行这4种算法的时间复杂度均为O(1)。

### 单选 2.3-20

原书第 42 页 · [返回本题](../chapters/02-linear-lists.md#单选-23-20)

C

对于A,在最后一个元素之后插入元素的情况与普通单链表相同，时间复杂度为。(门)；

而删除表中第一个元素时，为保持单循环链表的性质(尾结点的指针指向第一个结点)，需要先遍历整个链表找到尾结点，再做删除操作，时间复杂度为<9(»)»对于B,双链表的情况与单链表的相同，一个是0("), 一个是O(1)。对于C,与A的分析对比，有尾结点的指针，省去了遍历链表的过程，因此时间复杂度均为O(1)。对于D,要在最后一个元素之后插入一个元素，需要遍历整个链表才能找到插入位置，时间复杂度为O(n)；删除第一个元素的时间复杂度为。⑴。

### 单选 2.3-23

原书第 42–43 页 · [返回本题](../chapters/02-linear-lists.md#单选-23-23)

D

对一个空循环单链表，有 head->next==head,推理 head->next->next==head->next==heado对含有1个元素的循环单链表，头结点(头指针head指示)的next域指向该唯一元素结点，该元素结点的next域指向头结点，因此也有head->next->next=heado故选D。

### 单选 2.3-24

原书第 43 页 · [返回本题](../chapters/02-linear-lists.md#单选-23-24)

D

选项A第二句代码，相当于将p前驱结点的后继指针指向其自身，错误；选项B和C的第一句代码，相当于将p后继结点的前驱指针指向其自身，错误。只有D正确。

### 单选 2.3-26

原书第 43 页 · [返回本题](../chapters/02-linear-lists.md#单选-23-26)

D

要删除带头结点的非空单循环链表中的第一个元素，先用临时指针 q 指向待删结点，`q=h->next;`，然后将 q 从链表中断开，`h->next=q->next;`（这一步也可写成 `h->next=h->next->next;`）。此时要考虑一种特殊情况：若待删结点是链表的尾结点，即循环单链表中只有一个元素（p 和 q 指向同一个结点），则在删除后要将尾指针指向头结点，即 `if(p==q) p=h;`。最后释放 q 结点即可，答案选 D。

### 综合 2.3-17

原书第 53–54 页 · [返回本题](../chapters/02-linear-lists.md#综合-23-17)

【解答】

算法思想：让p从左向右扫描，q从右向左扫描，直到它们指向同一结点(p==q,当循环双链表中结点个数为奇数时)或相邻(p->next=q或q->prior=p,当循环双链表中结点个数，为偶数时)为止，若它们所指结点值相同，则继续进行下去，否则返回Oo若比较全部相等，则返回1。

本题代码如下:

```text
int Symmetry(DLinkList L) {
    DNode *p=L->nextz *q=L->prior; //两头工作指针
    while(p!=q&&q->next!=p) //循环跳出条件
        if(p->data==q->data){ //所指结点值相同则继续比较
            p=p->next;
            q=q->prior;
            }
        else //否则,返回0
            return 0;
    return 1; //比较结束后返回1
```

注意：while循环第二个判断条件易误写成p->next!=q,分析这样会产生什么问题。

### 综合 2.3-18

原书第 54 页 · [返回本题](../chapters/02-linear-lists.md#综合-23-18)

【解答】

算法思想：先找到两个链表的尾指针，将第一个链表的尾指针与第二个链表的头结点链接起来，再使之成为循环的。

本题代码如下：

```text
LinkList Link(LinkList &hlz LinkList &h2){
//将循环链表h2链接到循环链表hl之后,使之仍保持循环链表的形式
    LNode *p,*q; //分别指向两个链表的尾结点
    p=hl;
    while(p->next!=hl) 〃寻找hl的尾结点
        p=p->next;
    q=h2;
    while(q->next!=h2) //寻找h2的尾结点
        q=q->next;
```

p->next=h2; ■//将h2链接到hl之后

```text
q->next=hl; 〃令h2的尾结点指向hl
return hl;
```

)

### 综合 2.3-19

原书第 54–55 页 · [返回本题](../chapters/02-linear-lists.md#综合-23-19)

【解答】

对于循环单链表L,在不空时循环：每循环一次查找一个最小结点(由minp指向最小值结点，minpre指向其前驱结点)并删除它。最后释放头结点疽本题代码如下：

```text
void Del__All (LinkList &L) {
    LNode *p,*prez *minp,*minpre;
    while(L->next!=L){ //表不空,循环
        p=L->next; pre=L; //p为工作指针,pre指向其前驱
        minp=p; minpre=pre; //minp指向最小值结点
        while(p!=L){ //循环一趟,查找最小值结点
                if(p->data<minp->data){
                    minp=p; 〃找到值更小的结点
                    minpre=pre;
                }
            pre=p; //查找下一个结点
            p=p->next;
        }
        printf (n%d*\minp->data); //输出最小值结点元素
        minpre->next=minp->next; //最小值结点从表中"断”开
        free(minp); //释放空间
    }
    free (L) ; //释放头结点
}
```

### 综合 2.3-21

原书第 55–56 页 · [返回本题](../chapters/02-linear-lists.md#综合-23-21)

【解答】

1)算法的基本设计思想

设置快慢两个指针分别为fast和slow,初始时都指向链表头heado slow每次走一步，BP slow=slow->next； fast 每次走两步，艮P fast=fast->next->next。由于 fast bt slow走得快，如果有环，那么fast 一定会先进入环，而slow后进入环。当两个指针都进入环后，经过若干操作后两个指针定能在环上相遇。这样就可以判断一个链表是否有环。

如下图所示，当slow刚进入环时，fast早已进入环。因为fast每次比slow多走一步且fast与slow的距离小于环的长度，所以fast与slow相遇时，slow所走的距离不超过环的长度。

head

如下图所示，设头结点到环的入口点的距离为a,环的入口点沿着环的方向到相遇点的距离为x,环长为r,相遇时fast绕过了 n圈。

则有2（a+x）=a+n*r+x,即a=n*r-x。显然从头结点到环的入口点的距离等于n倍的环长减去环的入口点到相遇点的距离。因此可设置两个指针，一个指向head, 一个指向相遇点，两个指针同步移动（均为一次走一步），相遇点即为环的入口点。

2）本题代码如下：

LNode* FindLoopStart(LNode *head)(

```text
LNode *fast=head, *slow-head; //设置快慢两个指针
while(fast!=NULL&&fast->next!=NULL){
    slow=slow->next; //每次走一步
    fast=fast->next->next; //每次走两步
    if(slow==fast). break; //相遇
```

)

```text
    if (fast==NULL | | fast->next==NULL)
        return NULL; //没有环,返回NULL
    LNode *pl=head, *p2=slow ; //分别指向开始点、相遇点
    while(pl!=p2){
        pl=pl->next;
        p2=p2->next;
    }
    return pl; 〃返回入口点
}
```

3）当fast与slow相遇时，slow肯定没有遍历完链表，故算法的时间复杂度为0（"）,空间复杂度为。⑴。

## 静态链表

### 单选 2.3-21

原书第 42 页 · [返回本题](../chapters/02-linear-lists.md#单选-23-21)

C

静态链表中的指针又称游标，指示下一个元素在数组中的下标。

### 单选 2.3-22

原书第 42 页 · [返回本题](../chapters/02-linear-lists.md#单选-23-22)

B

静态链表用数组表示，因此需要预先分配较大的连续空间，静态链表同时还具有一般链表的特点，即插入和删除不需要移动元素。

## 顺序表和链表的比较

### 单选 2.2-07

原书第 18 页 · [返回本题](../chapters/02-linear-lists.md#单选-22-07)

C

对于II,顺序表仅需3次交换操作；链表则需要分别找到两个结点前驱，第4个结点断链后再插入到第2个结点后，效率较低。对于III,需依次顺序访问每个元素，时间复杂度相同。

### 单选 2.3-01

原书第 40–41 页 · [返回本题](../chapters/02-linear-lists.md#单选-23-01)

B

两种存储结构有不同的适用场合，不能简单地说谁好谁坏，I错误。链式存储用指针表示逻辑结构，而指针的设置是任意的，故可以很方便地表示各种逻辑结构；顺序存储只能用物理上的邻接关系来表示逻辑结构，II正确。在顺序存储中，插入和删除结点需要移动大量元素，效率较低，III的描述刚好相反。顺序存储结构既能随机存取又能顺序存取，而链式结构只能进行顺序存取，IV正确。

### 单选 2.3-02

原书第 41 页 · [返回本题](../chapters/02-linear-lists.md#单选-23-02)

B

首先直接排除A和D。散列存储通过散列函数映射到物理空间，不能反映数据之间的逻辑关系，排除C。链式存储能方便地表示各种逻辑关系，且插入和删除操作的时间复杂度为。(1)。

### 单选 2.3-03

原书第 41 页 · [返回本题](../chapters/02-linear-lists.md#单选-23-03)

C

对n个元素进行排序的时间复杂度最小也要O(m)(初始有序时)，通常为O(nlog2〃)或0(/),通过第8章学习后会更理解。B和D显然错误。顺序表支持按序号的随机存取(读写)方式。

### 单选 2.3-04

原书第 41 页 · [返回本题](../chapters/02-linear-lists.md#单选-23-04)

D

顺序存储方式同样适合图和树，I错误。线性表采用顺序存储时II错误。III是静态链表的特点。有序单链表只能依次查找插入位置，时间复杂度为0("), IV正确。队列需要在表头删除元素，

表尾插入元素，采用带尾指针的循环链表较为方便，插入和删除的时间复杂度都为O(1), V正确。

### 单选 2.3-05

原书第 41 页 · [返回本题](../chapters/02-linear-lists.md#单选-23-05)

A

对于A,在单链表和顺序表上实现的时间复杂度都为0(”)，但后者要移动很多元素，因此在单链表上实现效率更高。对于B和D,顺序表的效率更高。C无区别。

### 单选 2.3-12

原书第 42 页 · [返回本题](../chapters/02-linear-lists.md#单选-23-12)

C

双链表能很方便地访问前驱和后继，故删除和插入数据较为方便。A显然错误。B表中第一个元素和最后一个元素不满足题设要求。D未考虑顺序存储的情况。

## 原题号索引

### 2.1.4 答案与解析

单项选择题　[01](../answers/02-linear-lists.md#单选-21-01) · [02](../answers/02-linear-lists.md#单选-21-02) · [03](../answers/02-linear-lists.md#单选-21-03)

### 2.2.4 答案与解析

单项选择题　[01](../answers/02-linear-lists.md#单选-22-01) · [02](../answers/02-linear-lists.md#单选-22-02) · [03](../answers/02-linear-lists.md#单选-22-03) · [04](../answers/02-linear-lists.md#单选-22-04) · [05](../answers/02-linear-lists.md#单选-22-05) · [06](../answers/02-linear-lists.md#单选-22-06) · [07](../answers/02-linear-lists.md#单选-22-07) · [08](../answers/02-linear-lists.md#单选-22-08) · [09](../answers/02-linear-lists.md#单选-22-09) · [10](../answers/02-linear-lists.md#单选-22-10) · [11](../answers/02-linear-lists.md#单选-22-11)

综合应用题　[01](../answers/02-linear-lists.md#综合-22-01) · [02](../answers/02-linear-lists.md#综合-22-02) · [03](../answers/02-linear-lists.md#综合-22-03) · [04](../answers/02-linear-lists.md#综合-22-04) · [05](../answers/02-linear-lists.md#综合-22-05) · [06](../answers/02-linear-lists.md#综合-22-06) · [07](../answers/02-linear-lists.md#综合-22-07) · [08](../answers/02-linear-lists.md#综合-22-08) · [09](../answers/02-linear-lists.md#综合-22-09) · [10](../answers/02-linear-lists.md#综合-22-10) · [11](../answers/02-linear-lists.md#综合-22-11) · [12](../answers/02-linear-lists.md#综合-22-12) · [13](../answers/02-linear-lists.md#综合-22-13) · [14](../answers/02-linear-lists.md#综合-22-14)

### 2.3.8 答案与解析

单项选择题　[01](../answers/02-linear-lists.md#单选-23-01) · [02](../answers/02-linear-lists.md#单选-23-02) · [03](../answers/02-linear-lists.md#单选-23-03) · [04](../answers/02-linear-lists.md#单选-23-04) · [05](../answers/02-linear-lists.md#单选-23-05) · [06](../answers/02-linear-lists.md#单选-23-06) · [07](../answers/02-linear-lists.md#单选-23-07) · [08](../answers/02-linear-lists.md#单选-23-08) · [09](../answers/02-linear-lists.md#单选-23-09) · [10](../answers/02-linear-lists.md#单选-23-10) · [11](../answers/02-linear-lists.md#单选-23-11) · [12](../answers/02-linear-lists.md#单选-23-12) · [13](../answers/02-linear-lists.md#单选-23-13) · [14](../answers/02-linear-lists.md#单选-23-14) · [15](../answers/02-linear-lists.md#单选-23-15) · [16](../answers/02-linear-lists.md#单选-23-16) · [17](../answers/02-linear-lists.md#单选-23-17) · [18](../answers/02-linear-lists.md#单选-23-18) · [19](../answers/02-linear-lists.md#单选-23-19) · [20](../answers/02-linear-lists.md#单选-23-20) · [21](../answers/02-linear-lists.md#单选-23-21) · [22](../answers/02-linear-lists.md#单选-23-22) · [23](../answers/02-linear-lists.md#单选-23-23) · [24](../answers/02-linear-lists.md#单选-23-24) · [25](../answers/02-linear-lists.md#单选-23-25) · [26](../answers/02-linear-lists.md#单选-23-26)

综合应用题　[01](../answers/02-linear-lists.md#综合-23-01) · [02](../answers/02-linear-lists.md#综合-23-02) · [03](../answers/02-linear-lists.md#综合-23-03) · [04](../answers/02-linear-lists.md#综合-23-04) · [05](../answers/02-linear-lists.md#综合-23-05) · [06](../answers/02-linear-lists.md#综合-23-06) · [07](../answers/02-linear-lists.md#综合-23-07) · [08](../answers/02-linear-lists.md#综合-23-08) · [09](../answers/02-linear-lists.md#综合-23-09) · [10](../answers/02-linear-lists.md#综合-23-10) · [11](../answers/02-linear-lists.md#综合-23-11) · [12](../answers/02-linear-lists.md#综合-23-12) · [13](../answers/02-linear-lists.md#综合-23-13) · [14](../answers/02-linear-lists.md#综合-23-14) · [15](../answers/02-linear-lists.md#综合-23-15) · [16](../answers/02-linear-lists.md#综合-23-16) · [17](../answers/02-linear-lists.md#综合-23-17) · [18](../answers/02-linear-lists.md#综合-23-18) · [19](../answers/02-linear-lists.md#综合-23-19) · [20](../answers/02-linear-lists.md#综合-23-20) · [21](../answers/02-linear-lists.md#综合-23-21) · [22](../answers/02-linear-lists.md#综合-23-22) · [23](../answers/02-linear-lists.md#综合-23-23) · [24](../answers/02-linear-lists.md#综合-23-24) · [25](../answers/02-linear-lists.md#综合-23-25)
