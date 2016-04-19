# **Lab7 Preview Report**

## **Topics**

1. Source code debugger
2. System emulator (e.g., QEMU)

## **Introduction**

　　Debug是寫程式一定會碰到的問題，在嵌入式系統中也不例外。雖然在compile時，如果有錯誤的語法，compiler會告訴你，然而如果是邏輯上的錯誤，這個就得靠自己去發現了。而debugger可以透過例如監看變數的情形，或是執行到特定的階段時暫停，讓我們更容易找到bug所在。

　　由於嵌入式系統與PC是不同的平台，所以如果要在PC上面對其code debug，emulator可以幫助我們模擬板子的環境，如此便可執行板子上的code來debug。

## **Related part of the lab**

　　我們會利用GDB這個debugger來為一些example code進行debug，並嘗試一些基本的功能。之後透過QEMU來在板子上為code debug。

## **Questions about the topic or our lab**

　　有點搞不太清楚emulator模擬的關係，希望可以解釋一下。