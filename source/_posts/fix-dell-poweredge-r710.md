---
title: R710 修復記錄
katex: false
mathjax: false
mermaid: false
categories:
  - 雜七雜八
tags:
  - server
excerpt: 記錄如何更換 R710 的 iDRAC 模組
date: 2026-10-31 23:23:58
updated: 2026-10-31 23:23:58
index_img:
banner_img:
---


# 前言

幾個月前機房的一台 R710 出現了 E1000 和 E122E 錯誤，並且無法開機

根據查到的一些資料，這個錯誤應該是主機板的供電部分有點問題， Reddit 上有人說可以更換 CPU 旁邊的供電小板[^1]，不過我是沒有看到這個東西

但是剛好機房內有一台 R710 是 iDRAC 損壞但是可以正常開機的備件(iDRAC 沒有 IP，開機也進不去，開機後風扇維持最高轉速，這些是 iDRAC 無法溝通的症狀)

因此就趁著離開台南前把這兩台半壞的機器重新組合成一台好的 R710

# 操作

可以參考影片[^5][^6]

機殼打開後大概長這樣

![開啟機殼](open_case.jpg)

右下角是陣列卡區域

![陣列卡](raid_card.jpg)

iDRAC Express 在陣列卡底下，需要先拆除陣列卡

![拆除陣列卡](remove_raid_card.jpg)

被一個鐵絲扣住的就是 iDRAC Express

iDRAC 分為 Express 和 Enterprise 兩張， Enterprise 是選用的，可以提供一個單獨的 RJ45 給 iDRAC 用，不用共用機器本身的網路孔

![拆除 iDRAC Express](remove_idrac_express.jpg)

iDRAC Enterprise 在後面板，拆除需要一點巧勁

![拆除 iDRAC Enterprise](remove_idrac_enterprise.jpg)

將兩台機器的兩個模塊互換後就成功復活一台 R710 了

## 參考

[^1]: [Dell R710 - E1000 & E122E Error : r/homelab](https://www.reddit.com/r/homelab/comments/kr49yl/dell_r710_e1000_e122e_error/)
[^2]: [Weird power issues with Dell r710 : r/homelab](https://www.reddit.com/r/homelab/comments/lnm4cm/weird_power_issues_with_dell_r710/)
[^3]: [‎PE R710 Rack Server - Error E1000 & E122E | DELL Technologies](https://www.dell.com/community/en/conversations/poweredge-hardware-general/pe-r710-rack-server-error-e1000-e122e/647f5757f4ccf8a8de158976)
[^4]: [‎Move iDRAC6 Enterprise from r710 to another r710 | DELL Technologies](https://www.dell.com/community/en/conversations/systems-management-general/move-idrac6-enterprise-from-r710-to-another-r710/647f3ee9f4ccf8a8de65b1b2)
[^5]: [Velocity Tech Solutions - iDRAC Express Replacement in PowerEdge R710 Server](https://www.youtube.com/watch?v=w4uW2BV_Kfo)
[^6]: [Dell R710 Idrac6 Upgrade - Express to Enterprise](https://www.youtube.com/watch?v=RgsHmk4b32k)
