Principle of Keccak

# Overview
## Keccak 簡介：
Keccak 是一種海綿函式，而 Keccak 之所以稱為海棉函式，是因為運作模式包含 Absorbing 吸入 input ， Squeezing 擠出 output

![](https://i.imgur.com/rSjdxeG.png)

### Keccak 支援 SHA-3 的種類：
- n = 224: Keccak [ r = 1152 ,c = 448 ]
- **n = 256: Keccak [ r = 1088 ,c = 512 ]** (在此使用的是 Keccak 256, 256 的意思是 output 長度為 256 bits)
- n = 384: Keccak [ r = 832 ,c = 768 ]
- n = 512: Keccak [ r = 576 ,c = 1024 ]

**備註：**

n 為 output length , r 為 bitrate （中間處理 message 的長度）, c 為 capacity （與 security 相關）


![](https://i.imgur.com/GGQTXdg.png)

Keccak是一個海綿函式，
 
# Definition

# Structure
## State Memory
## Transforms Function
## Padding Function

# Process
## Absorbs
## Squeezed Out