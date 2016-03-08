# **Lab4 Preview Report**

## **Topics**

1. Network file systems (do not limited to NFS only)

## **Introduction**

　　NFS是Network FileSystem的縮寫，最早是由sun這家公司所開發。而其主要的目的在於可以透過網路分享檔案在不同的機器，或者作業系統等上面。只要將目標資料夾掛載到自己的機器上，就可以像是在使用一個磁碟分割槽一樣的使用他。而要真正實現分享檔案，還必須透過RPC(Remote Procedure Call)來與server端聯繫。在client端傳送指令後，會透過RPC給server端確認權限，之後再回報給client端對應的port。而關於NFS的設定檔案，則是在/etc/exports。

## **Related part of the lab**

　　我們首先建立一個NFS的server，而後利用NFS將檔案掛載到板子上，接著再利用掛載的檔案啟動板子。

## **Questions about the topic or our lab**

　　有點不太了解在我們這次lab中對應到的地方。