####  Master作成

インターフェスを静的にIP設定
```
nmcli connection modify enp0s9 ipv4.method manual
```

IPテーブルの設定
```
sh -c "cat <<EOF > /etc/sysctl.d/j8s.conf
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
EOF
"
```

IPテーブルを設定したのでカーネルパラメータの再読み込み
```
sysctl --system
```

yum関連のパッケージを管理するソフトのインストール
```
yum install -y yum-utils
```

ca認証のパッケージインストール
```
yum install -y ca-certificates
```

ドッカーインストールのためのリポジトリの追加
```
sudo yum-config-manager \
    --add-repo \
    https://download.docker.com/linux/centos/docker-ce.repo
```

コンテナインストール
```
yum install -y containerd
```

コンテナディレクトリ作成
```
mkdir /etc/containerd
```
コンテナ設定
```
containerd config default | sudo tee /etc/containerd/config.toml
```
コンテナ設定
```
sh -c "cat <<EOF > /etc/modules-load.d/containerd.conf
overlay
br_netfilter
EOF
"
```

k8sのリポジトリ設定
```
cat <<EOF | sudo tee /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=https://pkgs.k8s.io/core:/stable:/v1.33/rpm/
enabled=1
gpgcheck=1
gpgkey=https://pkgs.k8s.io/core:/stable:/v1.33/rpm/repodata/repomd.xml.key
EOF
```

kubectlインストール
```
sudo yum install -y kubectl
```

yumパッケージ更新
```
yum -y update
```

kubeletインストール
```
yum install -y kubelet kubeadm kubectl
```

コンテナサービスの起動確認
```
systemctl status containerd
```

コンテナサービスの起動
```
systemctl start containerd
```

自動起動
```
systemctl enable containerd
```

crictlでプロセス確認<br/>
Warning 無視<br/>
ソケットの場所を設定ファイルに記載もしくは毎回指定してあげる必要がある<br/>
kubeadmでinitやjoinの時に指定しないとエラーになる<br/>


```
crictl ps
```


swap設定確認
```
swapon --show
```

swapオフにする
```
swapoff -a
```

/etc/fstab の中にある swap 項目をコメントアウトするためのワンライナー
```
sed -i '/ swap / s/^\(.*\)$/#\1/' /etc/fstab
```

swap確認
```
swapon --show
```

kubelet起動
```
systemctl start kubelet
```

自動起動
```
systemctl enable kubelet
```

InitConfiguration (ノードの個別設定)
```
このセクションは、特に kubeletExtraArgs を通じて、ノードエージェント（kubelet）の動作に関する重要なパラメータを設定しています。

cgroup-driver: systemd:

なぜ必要か: コンテナランタイム（containerd）と kubelet が、リソース管理のために使用する cgroup ドライバーを systemd に統一するために必要です。Linuxディストリビューションの多く（AlmaLinux, CentOS, RHELなど）では systemd が標準的な cgroup 管理を行っており、containerd のデフォルトも systemd です。これを明示的に指定することで、kubeletとコンテナランタイム間の不一致による起動エラー（以前の問題の原因の一つ）を防ぎます。

2. ClusterConfiguration (クラスター全体の設定)
このセクションは、クラスター全体の設定、特に API サーバーとネットワークに関する必須のパラメータを定義します。

certSANs: ["192.168.7.7"]:

なぜ必要か: Kubernetes の API サーバーは、TLS 証明書を使用して安全な通信を行います。この証明書には、API サーバーにアクセスするための**代替ホスト名（Subject Alternative Names: SANs）**をリストする必要があります。

IPアドレスの指定: コントロールプレーンノードの IP アドレス (192.168.7.7) を含めることで、他のノードやユーザーが IP アドレス経由で API サーバーに安全に接続できるようにします。これがないと、API サーバーへの接続が証明書エラーで拒否されます。

podSubnet: "10.244.0.0/16":

なぜ必要か: クラスター内で Pod に割り当てられる IP アドレスの範囲（CIDR）を定義します。これは、Flannel などのネットワークプラグイン（CNI）が、Pod 間の通信を正しくルーティングするために必須の情報です。
```

```
cat <<EOF | tee kubeadm-config.yaml
apiVersion: kubeadm.k8s.io/v1beta3
kind: InitConfiguration
nodeRegistration:
  kubeletExtraArgs:
    cgroup-driver: systemd
---
apiVersion: kubeadm.k8s.io/v1beta3
kind: ClusterConfiguration
apiServer:
  # !!!!!! ここにご自身のマスターノードのIPアドレスを記入 !!!!!!
  certSANs:
  - "192.168.7.7”
networking:
  podSubnet: "10.244.0.0/16"
controllerManager: {}
scheduler: {}
EOF
```

マスターとして初期化
```
kubeadm init \
--pod-network-cidr=10.244.0.0/16 \
--cri-socket /var/run/containerd/containerd.sock \
--token-ttl 0 \
--apiserver-advertise-address=192.168.7.7
```

ステータス確認
```
systemctl status kubelet
```

ディレクトリ作成
```
mkdir -p $HOME/.kube
```

コピー
```
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
```

所有者現在のユーザに
```
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

コンテナ確認<br/>
apiやetcd起動していないと接続失敗する
```
crictl ps -a

```

スワップオフでないこと、メモリ
```
free -h
```

ノード確認
```
kubectl get node
```

特定のpodリスト
```
kubectl get pods -n kube-system -o wide
```

flannelのpodを立てる、gitのymlから
```
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml

```

ノードリスト
```
kubectl get node
```


kube-systemのpodリスト
```
kubectl get pods -n kube-system -o wide
```

kube-flannelのpodリスト
```
kubectl get pods -n kube-flannel -o wide
```

IP一覧
```
ip add
```

firewall確認
```
systemctl status firewalld
```

firewallオフ<br/>
マスターにワーカがアクセスできないので
```
systemctl stop sfirewalld
```

firewall自動起動しない
```
systemctl disable firewalld
```


#### Worker
kubeclt kubeadm kubeletまでインストールしたものを複製<br/>
IPを変える<br/>

ホスト名変更<br/>
```
sudo hostnamectl set-hostname worker1
```

コンテナ起動
```
systemctl start containerd
```

kubelet起動
```
systemctl start kubelet
```

新しいシェルを開く
```
exec bash
```

マスターに参加、ソケット指定する
```
sudo kubeadm join 192.168.7.7:6443 --token w2u3g8.0i5irunmob5obpan \
	--discovery-token-ca-cert-hash sha256:a74693ed6b8fb81a7c03257349df1dd416faad0acde134a34ae04778e74d3bf5 \
	--cri-socket unix:///run/containerd/containerd.sock
```


