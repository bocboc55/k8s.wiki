# Kubernetesアーキテクチャ

Kubernetes clusterはひとつのcontrol planeと複数のworker nodeで構成されている。<br>
control planeはworker nodeとpodを管理する。<br>
worker nodeはアプリケーションのワークロードを構成するpodをホストする。

## control plane

### kube-apiserver
Kubernetes APIを外部に提供するためのフロントエンド。

### etcd
Kubernetesのcluster情報を保存する場所。

### kube-scheduler
新しく作成されたpodにnodeが割り当てられているかを監視する。<br>
割り当てられていなかった場合、podを実行するnodeを選択する。

### kube-controller-manager
複数のコントローラープロセスを実行する。
Nodeがダウンしたときの検知と対応など。

## Worker Node
### kubelet
Pod内でコンテナを動かす

### kube-proxy
各Nodeで動作しているネットワークプロキシ。
clusterの内部/外部からpodへのネットワーク通信を制御する。


## スケール
アクセス数が増加してpodが増えるときのながれ

```mermaid
flowchart LR

    HPA["HPA
    (Pod数を決定)"]

    RS["ReplicaSet
    (Pod作成)"]

    SCH["Scheduler
    (Node選択)"]

    K["kubelet
    (Pod起動)"]

    C["containerd
    (コンテナ実行)"]

    N["Node"]

    HPA --> RS
    RS --> SCH
    SCH --> N
    N --> K
    K --> C
```