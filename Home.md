Welcome to the putty(scope) wiki!

# Project name: puttyscope

# Description: 
這是一個基於PuTTY將message當作訊號波形,加入類似各種儀器之功能,輔助使用者快速有效地得到所需訊息.  
* 如類似示波器scope觸發訊號功能  
將message當作訊號波形,並設定觸發條件(特定字串與觸發模式),
使terminal的顯示停留在符合觸發條件時的畫面,可較容易精準的查看所需的訊息,讓使用者免去盯著畫面人工查看.  
例如設定特定字串為"error",則畫面停留在有error發生處.
* protocol analyzer的filter功能(未實作)  
可設定顯示或不顯示message中包含特定字串的行.  
例如設定只顯示有"error"的行,或是在開發G sensor driver時設定只顯示包含"G-Sensor"的行.  
甚至可提供計數功能直接分析發生次數等.
* pattern generator發送訊號功能(未實作)  
例如debug port提供console功能時,可讓使用者自訂常用的指令,可按UI中的按鍵直接發送,  
像是自訂AT command方便對通訊模組或driver進行debug.  
* 綜合以上之功能某程度上,可減少開發者為了查看有效的訊息而須修改程式,編譯,下載,開機等等的時間  

# Build:
目前改在scope branch 上的GTK版本,build的方式如下

執行mkfiles.pl產生unix/Makefile.gtk檔, 再以Makefile.gtk make產生putty執行檔

    ./mkfiles.pl

    cd unix

    make -f Makefile.gtk

# Usage
在執行並完成config頁面後出現的主畫面右方會有觸發控制面板,
輸入特定字串與觸發模式後即可.

**single**模式
顯示畫面更新至觸發條件處,直到按下run button等待下一個觸發條件

**normal**模式
顯示畫面更新至觸發條件處,當有新的觸發條件發生時則更新畫面

**stop button**
手動停止畫面更新

# 其它
因為尚未了解PuTTY架構,以及不知該架構是否容易完成所需功能,所以目前嘗試先克難的將功能實做,以保留與傳達該功能的概念,暫不考慮可能破壞原架構,效能影響,介面美觀等問題.