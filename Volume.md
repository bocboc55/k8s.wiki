# Volume

## Persistent Volume
ストレージを抽象化する。

様々なストレージ（AWS EBS、NFSなど）を設定の違いをPVCを通じて意識せずにCluster内に提供できる。

## Persistent Volume Claim
PVに利用要求をする。

ストレージサイズやアクセスモードを指定し、PVを割り当てる。

割り当てられたPVはコンテナ内でvolumeとしてマウントされ利用可能になる。

## Storage Class
ストレージの具体的な設定や利用方針を管理する。

PVCの要求に応じたPVを作る、動的プロビジョニングを可能にする。

PVとPVCは基本的に1対1の関係。

例えばPVが100GiBあるのに対して、PVCが10GiBの場合、bindが成立してしまい、PVの90GiBは無駄になる。

これを防ぐためにStorage Classで動的プロビジョニングを行う。


