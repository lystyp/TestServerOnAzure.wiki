1.
步驟都在這裡囉
https://peterli.website/%E5%A6%82%E4%BD%95%E5%9C%A8azure%E4%B8%8A%E4%BD%BF%E7%94%A8azure-web-app%E9%83%A8%E7%BD%B2%E4%B8%80%E5%80%8Bweb%E6%87%89%E7%94%A8%E7%A8%8B%E5%BC%8F/
有個重點!
請確定您的應用程式正在 PORT 環境變數所提供的連接埠：process.env.PORT 上進行接聽。
Azure在找node.js的入口點，應該是找app.js，或是找pakeage.json用npm start之類的吧?

2.
要怎麼在Azure上安裝套件?
https://www.youtube.com/watch?v=BA0XsiWOTrA&list=PL5S9BJ3mvUsLOHCcKJXLe-rX58qrnb546&index=7