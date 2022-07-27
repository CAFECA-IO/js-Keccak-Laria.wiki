Principle of Keccak

# Overview
## Keccak 簡介
Keccak 是一種 Hash 函式，而所謂的 Hash 函式具有單向特性，也就是輸入值經由 Hash 函式產生出來的輸出有不可回推的特性。據分類來說，Keccak 為 Hash 函式中的密碼雜湊函式（Cryptographic Hash Function)，這種類型的函式所得出的輸出值不會有衝突 (collision) 的情況，因此區塊鏈中，都是使用密碼雜湊函式來進行 Hash 相關的運算。

在密碼雜湊函式中，有幾個常見的系列：MD5、SHA 系列，而此處提到的 Keccak 屬於 SHA-3(第三代）的系列之一。之所以採取 Keccak 是因為 Keccak 採用了海綿函式，相較上一代的 SHA-2 更為快速，除此之外，Keccak 也已經可以抵禦最小複雜度為 2n 的攻擊，相對來說是較為安全的密碼雜湊函式。

### Keccak 支援 SHA-3 的種類
- n = 224: Keccak [ r = 1152 ,c = 448 ]
- **n = 256: Keccak [ r = 1088 ,c = 512 ]** (在此使用的是 Keccak 256, 256 的意思是 output 長度為 256 bits)
- n = 384: Keccak [ r = 832 ,c = 768 ]
- n = 512: Keccak [ r = 576 ,c = 1024 ]

**備註：**

n 為 output length ， r 為 bitrate（中間處理 message 的長度）， c 為 capacity （與 security 相關）
 
# Definition
Keccak 是一種海綿函式，而之所以稱為海棉函式，是因為運作模式包含 Absorbing 吸入 input message bits， Squeezing 擠出 output 作為最後的 Hash value
![](https://i.imgur.com/wjy8EJC.png)

由上圖可知，過程中我們會經歷三個階段： 

(Notes: 以下用到的 n 為 output length ， r 為 bitrate（中間處理 message 的長度）, c 為 capacity（與 security 相關))

1. Padding Message 階段：  
   * 將 Message pad 成 100...01 的格式，並且將 Message 分割成一個一個 r bit 的 P block

2. Absorbing 階段：
   * 產生一個 r + c = 1600 bits 的 State ， 而 State 的格式為 0000..000 (全部為 0, 共 1600 bits)
   * 將所有 P block pad 0 到滿足 r + c = 1600 bits
   * 針對每個 P block 和 State 做 XOR 運算
   * 將 State 放入 function f 中進行運算

3. Squeezing 階段：
   * Output 產生前 r bits 的 State 作為 Z0
   * 如果 Z0 的長度 > output length n -> 將 Output 出的 State 的前 n bits 的字串作為 Hash value
   * 反之，如果 Z0 的長度 < output length n -> 將 State 重新放入 function f 做計算，再產生一個 State 作為 Z1
     * 若此時產生的 State length >= n bits 就將 Output 出的 State 的前 n bits 的字串作為 Hash value
     * 若無則再將 State 放入 function f 中 ， 直到產生 n bits 以上的 State 為止

若轉換成 pseudo code 則為如下：

![](https://i.imgur.com/Z6NLCAC.png)

中間會進行的 F function 如下：
There are 7 Kђѐѐюј-f permutations, indicated by Kђѐѐюј-f [b], where b = 25 × 2
ℓ and ℓ
ranges from 0 to 6. Kђѐѐюј-f [b] is a permutation over Zb
2
, where the bits of s are numbered
7 / 69
The Kђѐѐюј reference 1. Kђѐѐюј specifications
from 0 to b − 1. We call b the width of the permutation.
The permutation Kђѐѐюј-f [b] is described as a sequence of operations on a state a that
is a three-dimensional array of elements of GF(2), namely a[5][5][w], with w = 2
ℓ
. The
expression a[x][y][z] with x, y ∈ Z5 and z ∈ Zw, denotes the bit in position (x, y, z). It
follows that indexing starts from zero. The mapping between the bits of s and those of a is
s[w(5y + x) + z] = a[x][y][z]. Expressions in the x and y coordinates should be taken modulo
5 and expressions in the z coordinate modulo w. We may sometimes omit the [z] index, both
the [y][z] indices or all three indices, implying that the statement is valid for all values of the
omiĴed indices.
Kђѐѐюј-f [b] is an iterated permutation, consisting of a sequence of nr rounds R, indexed
with ir from 0 to nr − 1. A round consists of five steps:
![](https://i.imgur.com/bJqgVtf.png)



# Structure
![](https://i.imgur.com/GGQTXdg.png)

一個 Keccak 函式需要 input r , c , padding function, f function (以下稱為 Transforms function)

## State Memory
## Transforms Function
## Padding Function

# Process
## Absorbs
## Squeezed Out

# Reference

keccak 官方文件 3.0 版本： https://keccak.team/files/Keccak-reference-3.0.pdf

keccak summary 文件： https://keccak.team/keccak_specs_summary.html