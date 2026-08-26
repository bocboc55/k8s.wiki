# kubectl

Kubernetesオブジェクトを管理するためのインターフェース。
コマンドを打つと、認証情報などを付与してkube-api serverにリクエストを送信する。
kubeconfigで複数のcluster、user、contextを切り替えることができる。

## 宣言的管理と命令的管理

kubectlは`kubectl apply`を使用した宣言的管理を推奨している。
宣言的管理とはAPIが「どのような状態でいるべきか」で管理する。
`kubectl create`、`kubectl run`は命令的管理と呼ばれる。再現や監査が困難になるので使用は開発、実験に留めるべき。
