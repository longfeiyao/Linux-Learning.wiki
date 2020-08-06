* Linux就是一套作業系統。Linux就是核心與系統呼叫介面那兩層。

![](http://linux.vbird.org/linux_basic/0110whatislinux/os_01.gif)
作業系統的角色

* 所有的程式或系統裝置都是檔案。不管建構編輯器還是附屬檔案，所寫的程式只有一個目的，且要有效的完成目標。

* Linux的核心版本編號有點類似如下的樣子：
3.10.0-123.el7.x86_64
主版本.次版本.釋出版本-修改版本
從 3.0 版開始，核心主要依據主線版本 (MainLine) 來開發，開發完畢後會往下一個主線版本進行。 例如 3.10 就是在 3.9 的架構下繼續開發出來的新的主線版本。

* 這個『Kernel + Softwares + Tools + 可完整安裝程序』的咚咚，我們稱之為Linux distribution， 一般中文翻譯成可完整安裝套件，或者Linux發佈商套件等。

![](http://linux.vbird.org/linux_basic/0110whatislinux/distribution.gif)
Linux可完整安裝發佈套件

* 為了讓所有的Linux distributions開發不致於差異太大，且讓這些開發商在開發的時候有所依據，還有Linux Standard Base (LSB)等標準來規範開發者，以及目錄架構的File system Hierarchy Standard (FHS)標準規範！ 唯一差別的，可能就是該開發者自家所開發出來的管理工具，以及套件管理的模式吧！ 所以說，基本上，每個Linux distributions除了架構的嚴謹度與選擇的套件內容外， 其實差異並不太大啦！

* 事實上distributions主要分為兩大系統，一種是使用RPM方式安裝軟體的系統，包括Red Hat, Fedora, SuSE等都是這類； 一種則是使用Debian的dpkg方式安裝軟體的系統，包括Debian, Ubuntu, B2D等等。