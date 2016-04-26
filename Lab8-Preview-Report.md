# **Lab8 Preview Report**

## **Topics**

1. Linux device driver
2. GPIO and I2C

## **Introduction**

　　Device driver是kernel的一部分，主要分成Block device driver與Character device driver(char device)。前者是以固定的長度來傳輸資料，主要用在可以隨機存取的裝置，如硬碟機等等。後者傳輸的資料長度則不定，主要是用在須循序漸進讀取的裝置，如光碟機等等。至於scull，他讓使用者可以把一塊記憶當作char device來使用。

　　GPIO是可以讀取input或決定output為0或1的pin角，他沒有預設的功用，而是靠designer來決定其功用，例如控制LED的亮暗等等。然而因為其過於簡單，所以一般在製造時，會幫他加上一些額外的功能，像是I2C。I2C(Inter-Integrated Circuit)是內部整合電路的稱呼，是一種串列通訊匯流排，由Philips公司在1980年代為了讓主機板、手機及嵌入式系統用以連接低速周邊裝置而發展，主要應用在board-to-board，它的設計並不能應用到長距離裝置的通訊，不過I2C bus 可以被應用在各種控制架構上。

## **Related part of the lab**

　　我們會在PC與板子上操作scull的基本指令，之後，會測試一些在板子上的GPIO，去看他的結果。

## **Questions about the topic or our lab**

　　想了解一下.ko這個副檔名有什麼特殊的意思？