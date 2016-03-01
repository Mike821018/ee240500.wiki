# **Lab3 Preview Report**

## **Topics**

1. Cross-compiler toolchain
2. CMake

## **Introduction**

　　Cross-compiler是指可以產生讓別的平台可以執行之程式的編譯器。若想將多平台整合於一台機器上面，這種編譯器是不可或缺的，尤其是整合那些沒有OS的平台，例如微處理機、或這堂課所用到的嵌入式系統。另外使用這種跨平台的編譯器還有一個好處是，通常編譯需要大量的時間，因此在原生平台編譯可能會讓整個作業變得非常困難。但利用這種跨平台的編譯器，我們可以在快速的，例如x86機器上去編譯，這樣便可節省大量的時間。

　　CMake是一個跨平台、免費、且open-source的軟體，目的是用來管理軟體的建置過程。由於CMake不直接產生最終的程式，而是先產生標準的建構檔後，再根據開發環境去建置最後的軟體，因此可以很容易地達到跨平台的目的。

## **Related part of the lab**

　　我們會利用GCC這個cross-compiler，將Helloworld這個code轉到我們的板子上面去執行，並且利用他去修改板子上的Kernel與root filesystem。而後會利用CMake將OpenCV跨平台到板子上。

## **Questions about the topic or our lab**

　　PRJROOT的意義是什麼？跟Linux系統下的root有什麼差別呢？