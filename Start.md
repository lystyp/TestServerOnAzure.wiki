1.
步驟都在這裡囉
https://peterli.website/%E5%A6%82%E4%BD%95%E5%9C%A8azure%E4%B8%8A%E4%BD%BF%E7%94%A8azure-web-app%E9%83%A8%E7%BD%B2%E4%B8%80%E5%80%8Bweb%E6%87%89%E7%94%A8%E7%A8%8B%E5%BC%8F/
有個重點!
請確定您的應用程式正在 PORT 環境變數所提供的連接埠：process.env.PORT 上進行接聽。
Azure在找node.js的入口點，應該是找app.js，或是找pakeage.json用npm start之類的吧?

2.
要怎麼在Azure上安裝套件?
https://docs.microsoft.com/zh-tw/azure/app-service/deploy-local-git
看起來是，如果是Azure支援的語言，他會幫我自動build並裝library，
所以像nodejs的話，就要放package.json讓他去找，他才會npm install 跟 npm start，
其他語言也類似，網站裡有寫各種語言要auto build的話要有哪些檔案才行，
他auto build貌似是透過 Kudu
To get automatic builds from Azure App Service Kudu build server, make sure that your repository root has the correct files in your project.

如果是Azure不支援的語言呢?
就要自己寫docker image，自己在docker image裡決定自己要怎麼build，
然後告訴App service要去call 什麼指令來跑我的image
 
3.
影片教學
https://www.youtube.com/watch?v=BA0XsiWOTrA&list=PL5S9BJ3mvUsLOHCcKJXLe-rX58qrnb546&index=7

4.
Deployment Slot只有S1以上的plan才有，先跳過吧
版本控管，可在新版舊版之間切換

5.
喔喔喔!
configuration那邊可以設一些環境變數!!
像帳號密碼之類就可以丟那邊了
切換Deployment Slot的時候，有的環境變數是每個slot各自有自己的(像不同的DB路徑，DEV or stage)，有的是全部slot共用就好了(像是token之類)，這可以自己選要哪個設定
https://docs.microsoft.com/zh-tw/azure/app-service/containers/configure-language-nodejs#access-environment-variables

6.
Advanced Tool 那邊就可以看一些，VM的資訊，像是環境變數啦，log啦之類
還可以用cmd進VM做事情