# serviceにうまくバラけさせられているのか？
どっちかというとribbon clientの話になるけど、どういうようにバラけさせているのか。

## 環境
以下の環境で作成
* eureka server: 1台(11801)
* eureka client: 1台(10001)
* eureka service: 3台(10101~10103)

■client
* Feign + Ribbon Loadbalance
* 0.5秒ごとにclientがリクエストすると過程

## 結果
10103-10102-10101という順番でバランシングされていた

## 残る疑問点
* LoadBalanceされているがこれはRibbonClientを直に使った場合でも同じか？
