Welcome to the putty(scope) wiki!

# Project name: puttyscope

# Description: 
這是一個基於PuTTY加入類似示波器(scope)觸發訊號功能的專案,
可用於一般韌體或驅動程式開發,將debug message當作訊號波形,並設定觸發條件(特定字串與觸發模式),
使terminal的顯示停留在符合觸發條件時的畫面,讓開發者可較容易精準的查看所需的debug message.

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
