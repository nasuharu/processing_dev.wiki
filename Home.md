Welcome to the processing_dev wiki!  
#### 金沢工業大学proxyの設定  
git config --global http.proxy 'http://wwwproxy.kanazawa-it.ac.jp:8080/'  
git config --global https.proxy 'https://wwwproxy.kanazawa-it.ac.jp:8080/'  
#### プロキシの削除  
git config --global https.proxy ''  
git config --global http.proxy ''  