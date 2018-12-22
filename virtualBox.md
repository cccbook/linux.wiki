# VirtualBox

## 在 Windows 中安裝 VirtualBox 後再安裝 Ubuntu

安裝好之後，剪貼板沒辦法用 (沒辦法剪貼進去和複製出來)

方法：

1. 需要在 Ubuntu 中安裝 Guest Addition
    * sudo apt-get install virtualbox-guest-dkms
2. 需要設定《設定值/進階/共用剪貼簿》為雙向
