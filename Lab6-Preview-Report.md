# **Lab6 Preview Report**

## **Topics**

1. Root file system build tools (do not limited to Linux or Yocto)

## **Introduction**

　　我們在前面的實驗學到root filesystem在linux的系統是很重要的一環，它包含了linux開機所需要的資料。因此，如何建立root filesystem，尤其是用來啟動嵌入式系統的root filesystem，便是一門有趣的課題。幸好，linux在嵌入式系統上的運用已經行之有年，對於如何寫出root filesystem也有很多工具來幫助。例如這次實驗所用到的Yocto，便是專門為嵌入式系統開發的tools。它提供了跨平台工具、metadata以及一些程序，以利於快速和可複製的開發Linux嵌入式系統。

## **Related part of the lab**

　　我們會利用Yocto來把source code轉成image檔，之後再把新的rootfs/kernel透過NFS掛載到板子上開啟板子。

## **Questions about the topic or our lab**

　　