# Manifest

Kubernetesの構成を定義するファイル。

Kubernetesは宣言型APIであり、リソースが「どのような状態になっているべきか」をマニュフェスに記述する。

YAML形式で記述し、PodやDeployment、ServiceなどのKubernetesリソースを作成・管理する。

マニュフェストには`kind`フィールドがあり、そのYAMLで定義するKubernetesリソースに種類を指定する。

各リソースで利用できるフィールドや記述方法はKubernetes公式リファレンスを参照。

様々なリソースがあるが、実際に使用するのはdeploymentとserviceくらい？

例えば、下記の場合、Deploymentリソースを作成することを意味している。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
name: sample-deployment
```

## 必須フィールド

- apiVersion
使用するkubernetesAPIのバージョン
- kind
どの種類のオブジェクトを作成するか
  - deployment
  - service
  - pod
- metadata
オブジェクトを一意に特定するための情報
  - name
  - UID
  Kubernetesが生成する文字列
  - namespace
  複数のユーザーの間でクラスターリソースを分割する方法。
- spec
リソースの望ましい状態
リソースによって特有のフィールドがある。

## フィールド一覧

### 全オブジェクト共通
| フィールド | 説明 | 例 |
|---|---|---|
| apiVersion | 使用するk8sのAPIバージョン | app/v1 |
| kind | リソース種別 | Deployment |
| metadata | メタ情報 | - |
| matadata.name | リソース名 | api-deployment |

### Pod
podの設定。
実際はmanifestはほとんど書かない。
| フィールド | 説明 |
|---|---|
| containers | コンテナ一覧 |
| container.name | コンテナ名 |
| container.image | コンテナイメージ |
| containers.ports.containerPort | 公開ポート |
| containers.env | 環境変数 |
| containers.command | 起動コマンド |
| containers.args | 起動引数 |
| containers.resources | CPU・メモリ設定 |
| restartPolicy | 再起動ポリシー |
| volumes | ボリューム定義 |

### ReplicaSet
維持するpodの数を指定する。
manifestで管理することはほとんどない。

### Service
4つのタイプがある。
| タイプ | 説明 | 外部からのアクセス |
|---|---|---|
| ClusterIP | デフォルトのサービスタイプ | k8s内部ネットワークでのみアクセス可能 |
| NodePort | cluster内共通で一つのポート(30000-32767)を各nodeに割り当てる<br>（各nodeに同じポートが割り当てられる）| 可能 |
| LoadBalancer | cloudProviderのロードバランサーをプロビジョニングする | 可能　|
| ExternalName | サービス名を指定された外部ドメイン名に解決するDNSエイリアス<br>外部エンドポイントのIPアドレスに解決されるため、ClusterIPやポートは設定しない | - |

### Ingress
ServiceへHTTPやHTTPSで通信できるルートを公開する。

トラフィックをServiceに渡すルーティングルールを管理する。

外部からのリクエストをルーティングルールに従ってServiceに流す。

### deployment
ReplicaSetの管理

Deploymentの定義に応じて新しいReplicaSetを作成、変更する。

管理対象のReplicaSetのreplica数を自動で調整する。

これを設定することで、システムダウンさせることなくコンテナイメージを入れえることが可能になる。（ローリングアップデート）