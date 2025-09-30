# Wikiみたいなもの
Virtual box上でのk8s構築手順   
修正含めて設定コマンド<br/><br/>

**Master設定**<br/><br/>
インターフェスを静的にIP設定
```
nmcli connection modify enp0s9 ipv4.method manual
```
<br/>

IPテーブルの設定
```
sh -c "cat <<EOF > /etc/sysctl.d/j8s.conf
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
EOF
"
```
<br/>

IPテーブルを設定したのでカーネルパラメータの再読み込み    
```
sysctl --system
```
<br/>

yum関連のパッケージを管理するソフトのインストール<br/>
```
yum install -y yum-utils
```
<br/>

ca認証のパッケージインストール<br/>
```
yum install -y ca-certificates
```
<br/>

ドッカーインストールのためのリポジトリの追加
```
sudo yum-config-manager \
    --add-repo \
    https://download.docker.com/linux/centos/docker-ce.repo
```
<br/>

コンテナインストール
```
yum install containerd
```
<br/>

コンテナディレクトリ作成
```
mkdir /etc/containerd
```
<br/>

コンテナ設定
```
containerd config default | sudo tee /etc/containerd/config.toml
```
<br/>

コンテナ設定
```
sh -c "cat <<EOF > /etc/modules-load.d/containerd.conf
overlay
br_netfilter
EOF
"
```
<br/>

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
<br/>

kubectlインストール
```
sudo yum install -y kubectl
```
<br/>

yumパッケージ更新
```
yum -y update
```
<br/>

kubeletインストール
```
yum install -y kubelet kubeadm kubectl
```
<br/>

コンテナサービスの起動確認
```
systemctl status containned
```
<br/>

コンテナサービスの起動
```
systemctl start containerd
```
<br/>

コンテナサービスの起動確認
```
systemctl status containerd
```
<br/>

crictlでプロセス確認
```
crictl ps
```
<br/>

swap設定確認
```
swapon --show
```
```
出力
NAME      TYPE      SIZE USED PRIO
/dev/dm-1 partition   2G   0B   -2
```
<br/>

swapオフにする
```
swapoff -a
```
<br/>

/etc/fstab の中にある swap 項目をコメントアウトするためのワンライナー
```
sed -i '/ swap / s/^\(.*\)$/#\1/' /etc/fstab
```
<br/>

swap確認
```
swapon --show
```

```
出力
[root@localhost ~]#
```
<br/>

kubeletステータス確認
```
systemctl start kubelet
```

実行結果
```
systemctl status kubelet
● kubelet.service - kubelet: The Kubernetes Node Agent
     Loaded: loaded (/usr/lib/systemd/system/kubelet.service; disabled; preset: disabled)
    Drop-In: /usr/lib/systemd/system/kubelet.service.d
             mq10-kubeadm.conf
     Active: activating (auto-restart) (Result: exit-code) since Sat 2025-08-23 16:37:07 JST; 1s ago
       Docs: https://kubernetes.io/docs/
    Process: 15441 ExecStart=/usr/bin/kubelet $KUBELET_KUBECONFIG_ARGS $KUBELET_CONFIG_ARGS $KUBELET_KUBEADM_ARGS $KUBELET_EXTRA_ARGS (code=exited, status=1/FAILURE)
   Main PID: 15441 (code=exited, status=1/FAILURE)
        CPU: 79ms

Aug 23 16:37:07 localhost.localdomain systemd[1]: kubelet.service: Main process exited, code=exited, status=1/FAILURE
Aug 23 16:37:07 localhost.localdomain systemd[1]: kubelet.service: Failed with result 'exit-code'.
[root@localhost ~]# q
-bash: q: command not found
```
<br/>

kubeadmでinit
```
修正前
kubeadm init \
--pod-network-cidr=10.244.0.0/16 \
--cri-socket /var/run/containerd/containerd.sock \
--token-ttl 0
```
↓
修正後
こうすべき
```
kubeadm init \
--pod-network-cidr=10.244.0.0/16 \
--cri-socket /var/run/containerd/containerd.sock \
--token-ttl 0 \
--apiserver-advertise-address=192.168.7.4
```
<br/>

initしたのでステータス確認
```
systemctl kubelet status
```

実行結果
```
Unknown command verb kubeket.
[root@localhost ~]# systemctl status kubelet
● kubelet.service - kubelet: The Kubernetes Node Agent
     Loaded: loaded (/usr/lib/systemd/system/kubelet.service; disabled; preset: disabled)
    Drop-In: /usr/lib/systemd/system/kubelet.service.d
             mq10-kubeadm.conf
     Active: active (running) since Sat 2025-08-23 16:37:29 JST; 1min 37s ago
       Docs: https://kubernetes.io/docs/
   Main PID: 15890 (kubelet)
      Tasks: 12 (limit: 11064)
     Memory: 36.4M
        CPU: 16.265s
     CGroup: /system.slice/kubelet.service
             mq15890 /usr/bin/kubelet --bootstrap-kubeconfig=/etc/kubernetes/bootstrap-kubelet.conf --kubeconfig=/etc/kubernetes/kubelet.conf --config=/var/lib/kubelet/config.yaml --container-runtime-endpoint=unix:///var/run/containerd/>

Aug 23 16:38:59 localhost.localdomain kubelet[15890]: I0823 16:38:59.920946   15890 status_manager.go:895] "Failed to get status for pod" podUID="851c253969b9d47119d7a8194cc39b9f" pod="kube-system/etcd-localhost.localdomain" err="Get \">
Aug 23 16:38:59 localhost.localdomain kubelet[15890]: I0823 16:38:59.921157   15890 status_manager.go:895] "Failed to get status for pod" podUID="f07271d9-d331-4725-a772-19e1544d2537" pod="kube-system/kube-proxy-f46zm" err="Get \"https:>
Aug 23 16:38:59 localhost.localdomain kubelet[15890]: I0823 16:38:59.921347   15890 status_manager.go:895] "Failed to get status for pod" podUID="7a184fb0f5ba83bf1b2b03eeb6b01838" pod="kube-system/kube-controller-manager-localhost.local>
Aug 23 16:38:59 localhost.localdomain kubelet[15890]: I0823 16:38:59.921768   15890 status_manager.go:895] "Failed to get status for pod" podUID="2d7e634d218d3abbed893660d094010d" pod="kube-system/kube-apiserver-localhost.localdomain" e>
Aug 23 16:38:59 localhost.localdomain kubelet[15890]: I0823 16:38:59.921884   15890 status_manager.go:895] "Failed to get status for pod" podUID="8b6349297b2f667d5c0e2315dbc8ed8f" pod="kube-system/kube-scheduler-localhost.localdomain" e>
Aug 23 16:38:59 localhost.localdomain kubelet[15890]: I0823 16:38:59.921989   15890 status_manager.go:895] "Failed to get status for pod" podUID="851c253969b9d47119d7a8194cc39b9f" pod="kube-system/etcd-localhost.localdomain" err="Get \">
Aug 23 16:38:59 localhost.localdomain kubelet[15890]: I0823 16:38:59.922093   15890 status_manager.go:895] "Failed to get status for pod" podUID="f07271d9-d331-4725-a772-19e1544d2537" pod="kube-system/kube-proxy-f46zm" err="Get \"https:>
Aug 23 16:39:01 localhost.localdomain kubelet[15890]: E0823 16:39:01.019094   15890 controller.go:145] "Failed to ensure lease exists, will retry" err="Get \"https://192.168.3.18:6443/apis/coordination.k8s.io/v1/namespaces/kube-node-lea>
Aug 23 16:39:04 localhost.localdomain kubelet[15890]: I0823 16:39:04.743987   15890 scope.go:117] "RemoveContainer" containerID="72dcde15d679237e362dc9dfd47ff0f7562933a43a14019356a90d5cca4bb094"
Aug 23 16:39:06 localhost.localdomain kubelet[15890]: I0823 16:39:06.543392   15890 status_manager.go:895] "Failed to get status for pod" podUID="7a184fb0f5ba83bf1b2b03eeb6b01838" pod="kube-system/kube-controller-manager-localhost.local>
[root@localhost ~]#
```
<br/>

ホームディレクトリにkubernetesのファイル作成
```
mkdir -p $HOME/.kube
```
<br/>

設定ファイルコピー
```
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
```
<br/>

権限変更
```
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```
<br/>

コンテナ起動しているか確認
```
crictl ps -a
```

```
CONTAINER           IMAGE               CREATED              STATE               NAME                      ATTEMPT             POD ID              POD                                             NAMESPACE
921c917ddcce2       358ab71c1a1ea       23 seconds ago       Running             kube-controller-manager   6                   3769e4ce00148       kube-controller-manager-localhost.localdomain   kube-system
888803da30f7d       1b2ea5e018dbb       41 seconds ago       Running             kube-proxy                3                   b299c2ca12552       kube-proxy-f46zm                                kube-system
dd5081f308e22       ab4ad8a84c3c6       About a minute ago   Exited              kube-scheduler            6                   a925d47670eec       kube-scheduler-localhost.localdomain            kube-system
4f18e71e48e58       1b2ea5e018dbb       2 minutes ago        Exited              kube-proxy                2                   82c96061c9b11       kube-proxy-f46zm                                kube-system
9870f698c3655       1f41885d0a911       3 minutes ago        Exited              kube-apiserver            4                   3fabccbbda4f6       kube-apiserver-localhost.localdomain            kube-system
671da03e78ad7       358ab71c1a1ea       3 minutes ago        Exited              kube-controller-manager   5                   87fb0e18924b6       kube-controller-manager-localhost.localdomain   kube-system
ba4f6fb08c22c       499038711c081       4 minutes ago        Running             etcd                      4                   5cfb1d453d669       etcd-localhost.localdomain                      kube-system
bd3b2b2a49144       499038711c081       4 minutes ago        Exited              etcd                      3                   6856ebb192947       etcd-localhost.localdomain                      kube-system
```
<br/>

スワップ確認
```
free -h
```

```
               total        used        free      shared  buff/cache   available
Mem:           1.7Gi       565Mi       252Mi       7.0Mi       1.1Gi       1.2Gi
Swap:             0B          0B          0B
```
<br/>

コンテナを自動起動にする
```
systemctl enable containerd
```
<br/>

kubeletを自動起動にする
```
systemctl enable kubelet
```
<br/>

コンテナ起動確認うまく起動しないので推移確認
```
crictl ps -a
```

```
CONTAINER           IMAGE               CREATED              STATE               NAME                      ATTEMPT             POD ID              POD                                             NAMESPACE
136308aad2e60       499038711c081       15 seconds ago       Running             etcd                      5                   b3df1a83f9b0f       etcd-localhost.localdomain                      kube-system
133459e3a1359       358ab71c1a1ea       38 seconds ago       Exited              kube-controller-manager   7                   c7275a69cf24e       kube-controller-manager-localhost.localdomain   kube-system
6232b61820be1       1b2ea5e018dbb       47 seconds ago       Running             kube-proxy                4                   cb2dc65d03116       kube-proxy-f46zm                                kube-system
46494230d6b88       1f41885d0a911       About a minute ago   Running             kube-apiserver            5                   0759acadb8089       kube-apiserver-localhost.localdomain            kube-system
ee05268835708       ab4ad8a84c3c6       2 minutes ago        Exited              kube-scheduler            7                   4f7e7adb42c4b       kube-scheduler-localhost.localdomain            kube-system
888803da30f7d       1b2ea5e018dbb       3 minutes ago        Exited              kube-proxy                3                   b299c2ca12552       kube-proxy-f46zm                                kube-system
9870f698c3655       1f41885d0a911       5 minutes ago        Exited              kube-apiserver            4                   3fabccbbda4f6       kube-apiserver-localhost.localdomain            kube-system
ba4f6fb08c22c       499038711c081       6 minutes ago        Exited              etcd                      4                   5cfb1d453d669       etcd-localhost.localdomain                      kube-system

[root@localhost ~]# crictl ps -a
CONTAINER           IMAGE               CREATED             STATE               NAME                      ATTEMPT             POD ID              POD                                             NAMESPACE
136308aad2e60       499038711c081       21 seconds ago      Running             etcd                      5                   b3df1a83f9b0f       etcd-localhost.localdomain                      kube-system
133459e3a1359       358ab71c1a1ea       44 seconds ago      Exited              kube-controller-manager   7                   c7275a69cf24e       kube-controller-manager-localhost.localdomain   kube-system
6232b61820be1       1b2ea5e018dbb       53 seconds ago      Running             kube-proxy                4                   cb2dc65d03116       kube-proxy-f46zm                                kube-system
46494230d6b88       1f41885d0a911       2 minutes ago       Running             kube-apiserver            5                   0759acadb8089       kube-apiserver-localhost.localdomain            kube-system
ee05268835708       ab4ad8a84c3c6       2 minutes ago       Exited              kube-scheduler            7                   4f7e7adb42c4b       kube-scheduler-localhost.localdomain            kube-system
888803da30f7d       1b2ea5e018dbb       3 minutes ago       Exited              kube-proxy                3                   b299c2ca12552       kube-proxy-f46zm                                kube-system
9870f698c3655       1f41885d0a911       5 minutes ago       Exited              kube-apiserver            4                   3fabccbbda4f6       kube-apiserver-localhost.localdomain            kube-system
ba4f6fb08c22c       499038711c081       6 minutes ago       Exited              etcd                      4                   5cfb1d453d669       etcd-localhost.localdomain                      kube-system
[root@localhost ~]#

[root@localhost ~]# crictl ps -a
CONTAINER           IMAGE               CREATED             STATE               NAME                      ATTEMPT             POD ID              POD                                             NAMESPACE
136308aad2e60       499038711c081       22 seconds ago      Running             etcd                      5                   b3df1a83f9b0f       etcd-localhost.localdomain                      kube-system
133459e3a1359       358ab71c1a1ea       45 seconds ago      Exited              kube-controller-manager   7                   c7275a69cf24e       kube-controller-manager-localhost.localdomain   kube-system
6232b61820be1       1b2ea5e018dbb       54 seconds ago      Running             kube-proxy                4                   cb2dc65d03116       kube-proxy-f46zm                                kube-system
46494230d6b88       1f41885d0a911       2 minutes ago       Running             kube-apiserver            5                   0759acadb8089       kube-apiserver-localhost.localdomain            kube-system
ee05268835708       ab4ad8a84c3c6       2 minutes ago       Exited              kube-scheduler            7                   4f7e7adb42c4b       kube-scheduler-localhost.localdomain            kube-system
888803da30f7d       1b2ea5e018dbb       3 minutes ago       Exited              kube-proxy                3                   b299c2ca12552       kube-proxy-f46zm                                kube-system
9870f698c3655       1f41885d0a911       5 minutes ago       Exited              kube-apiserver            4                   3fabccbbda4f6       kube-apiserver-localhost.localdomain            kube-system
ba4f6fb08c22c       499038711c081       6 minutes ago       Exited              etcd                      4                   5cfb1d453d669       etcd-localhost.localdomain                      kube-system

[root@localhost ~]# kubectl get node
^C
[root@localhost ~]#

[root@localhost ~]# crictl ps -a
CONTAINER           IMAGE               CREATED              STATE               NAME                      ATTEMPT             POD ID              POD                                             NAMESPACE
136308aad2e60       499038711c081       About a minute ago   Running             etcd                      5                   b3df1a83f9b0f       etcd-localhost.localdomain                      kube-system
133459e3a1359       358ab71c1a1ea       About a minute ago   Exited              kube-controller-manager   7                   c7275a69cf24e       kube-controller-manager-localhost.localdomain   kube-system
6232b61820be1       1b2ea5e018dbb       About a minute ago   Exited              kube-proxy                4                   cb2dc65d03116       kube-proxy-f46zm                                kube-system
46494230d6b88       1f41885d0a911       2 minutes ago        Running             kube-apiserver            5                   0759acadb8089       kube-apiserver-localhost.localdomain            kube-system
ee05268835708       ab4ad8a84c3c6       2 minutes ago        Exited              kube-scheduler            7                   4f7e7adb42c4b       kube-scheduler-localhost.localdomain            kube-system
9870f698c3655       1f41885d0a911       6 minutes ago        Exited              kube-apiserver            4                   3fabccbbda4f6       kube-apiserver-localhost.localdomain            kube-system
ba4f6fb08c22c       499038711c081       7 minutes ago        Exited              etcd                      4                   5cfb1d453d669       etcd-localhost.localdomain                      kube-system
```
<br/>

コンテナ起動していないので一度リセット
```
sudo kubeadm reset -f
```
<br/>

設定値リセット
```
sudo ip link delete cni0 2>/dev/null
```
<br/>

設定値リセット
```
sudo ip link delete flannel.1 2>/dev/null
```
<br/>

設定ファイル削除
```
sudo rm -rf /var/lib/etcd
```
<br/>

iptables のルールをすべて初期化（クリア）
```
sudo iptables -F && sudo iptables -t nat -F && sudo iptables -t mangle -F && sudo iptables -X
```
<br/>

ディレクトリ作成
```
sudo mkdir -p /etc/containerd
```
<br/>

設定
```
containerd config default | sudo tee /etc/containerd/config.toml
```
<br/>

設置値変更
```
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
```
<br/>

再起動
```
sudo systemctl restart containerd
```
<br/>


設定追記
```
cat <<EOF | tee kubeadm-config.yaml
apiVersion: kubeadm.k8s.io/v1beta3
kind: InitConfiguration
# ↓↓↓↓↓ ここから追加 ↓↓↓↓↓
localAPIEndpoint:
  advertiseAddress: 192.168.7.4
# ↑↑↑↑↑ ここまで追加 ↑↑↑↑↑
nodeRegistration:
  kubeletExtraArgs:
    cgroup-driver: systemd
---
apiVersion: kubeadm.k8s.io/v1beta3
kind: ClusterConfiguration
apiServer:
  certSANs:
  - "192.168.7.4"
networking:
  podSubnet: "10.244.0.0/16"
controllerManager: {}
scheduler: {}
EOF
```
<br/>

初期化
```
sudo kubeadm init --config kubeadm-config.yaml
```
<br/>

ディレクトリ作成
```
mkdir -p $HOME/.kube
```
<br/>

コピー
```
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
```
<br/>

所有権を現在のユーザに変更
```
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```
<br/>

ノード取得できるか確認
```
kubectl get node
```
<br/>

取得できている出力
```
NAME                    STATUS     ROLES           AGE     VERSION
localhost.localdomain   NotReady   control-plane   2m35s   v1.33.4
```
<br/>

コンテナ取得できるか
```
kubectl get pods -n kube-system -o wide
```

```
NAME                                            READY   STATUS    RESTARTS   AGE     IP             NODE                    NOMINATED NODE   READINESS GATES
coredns-674b8bbfcf-8tppx                        0/1     Pending   0          2m28s   <none>         <none>                  <none>           <none>
coredns-674b8bbfcf-gg7wp                        0/1     Pending   0          2m28s   <none>         <none>                  <none>           <none>
etcd-localhost.localdomain                      1/1     Running   6          2m33s   192.168.3.18   localhost.localdomain   <none>           <none>
kube-apiserver-localhost.localdomain            1/1     Running   6          2m33s   192.168.3.18   localhost.localdomain   <none>           <none>
kube-controller-manager-localhost.localdomain   1/1     Running   9          2m33s   192.168.3.18   localhost.localdomain   <none>           <none>
kube-proxy-b7cns                                1/1     Running   0          2m29s   192.168.3.18   localhost.localdomain   <none>           <none>
kube-scheduler-localhost.localdomain            1/1     Running   8          2m33s   192.168.3.18   localhost.localdomain   <none>           <none>
```
<br/>

```flannel適用
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
```

正常に作られた出力
```
namespace/kube-flannel created
serviceaccount/flannel created
clusterrole.rbac.authorization.k8s.io/flannel created
clusterrolebinding.rbac.authorization.k8s.io/flannel created
configmap/kube-flannel-cfg created
daemonset.apps/kube-flannel-ds created
```
<br/>

ノード取得
```
kubectl get node
```

```
正常出力
NAME                    STATUS   ROLES           AGE     VERSION
localhost.localdomain   Ready    control-plane   5m44s   v1.33.4
```
<br/>

pod取得
```
kubectl get pods -n kube-system -o wide
```

```
正常な出力
NAME                                            READY   STATUS    RESTARTS   AGE     IP             NODE                    NOMINATED NODE   READINESS GATES
coredns-674b8bbfcf-8tppx                        1/1     Running   0          5m50s   10.244.0.3     localhost.localdomain   <none>           <none>
coredns-674b8bbfcf-gg7wp                        1/1     Running   0          5m50s   10.244.0.2     localhost.localdomain   <none>           <none>
etcd-localhost.localdomain                      1/1     Running   6          5m55s   192.168.3.18   localhost.localdomain   <none>           <none>
kube-apiserver-localhost.localdomain            1/1     Running   6          5m55s   192.168.3.18   localhost.localdomain   <none>           <none>
kube-controller-manager-localhost.localdomain   1/1     Running   9          5m55s   192.168.3.18   localhost.localdomain   <none>           <none>
kube-proxy-b7cns                                1/1     Running   0          5m51s   192.168.3.18   localhost.localdomain   <none>           <none>
kube-scheduler-localhost.localdomain            1/1     Running   8          5m55s   192.168.3.18   localhost.localdomain   <none>           <none>
```
<br/>

特定のpodのデーモンセット
```
kubectl get daemonset -n kube-flannel
```

出力
```
NAME              DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR   AGE
kube-flannel-ds   1         1         1       1            1           <none>          49s
```
<br/>

特定のpod<br/>
```
kubectl get pods -n kube-flannel -o wide

```

```
出力
NAME                    READY   STATUS    RESTARTS   AGE   IP             NODE                    NOMINATED NODE   READINESS GATES
kube-flannel-ds-qhss4   1/1     Running   0          81s   192.168.3.18   localhost.localdomain   <none>           <none>
```
<br/>

ifconfig. 

出力
```
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:4e:fa:1b brd ff:ff:ff:ff:ff:ff
    inet 192.168.3.18/24 brd 192.168.3.255 scope global dynamic noprefixroute enp0s3
       valid_lft 85603sec preferred_lft 85603sec
    inet6 2400:2410:af61:8f00:a00:27ff:fe4e:fa1b/64 scope global dynamic noprefixroute
       valid_lft 86241sec preferred_lft 14241sec
    inet6 fe80::a00:27ff:fe4e:fa1b/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
3: enp0s8: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:ef:d6:9c brd ff:ff:ff:ff:ff:ff
    inet 192.168.7.4/24 brd 192.168.7.255 scope global noprefixroute enp0s8
       valid_lft forever preferred_lft forever
    inet6 fe80::ddd9:78a1:9642:378a/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
4: flannel.1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue state UNKNOWN group default
    link/ether f6:4a:bd:1e:71:97 brd ff:ff:ff:ff:ff:ff
    inet 10.244.0.0/32 scope global flannel.1
       valid_lft forever preferred_lft forever
    inet6 fe80::f44a:bdff:fe1e:7197/64 scope link
       valid_lft forever preferred_lft forever
5: cni0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue state UP group default qlen 1000
    link/ether d2:c7:ef:09:e4:60 brd ff:ff:ff:ff:ff:ff
    inet 10.244.0.1/24 brd 10.244.0.255 scope global cni0
       valid_lft forever preferred_lft forever
    inet6 fe80::d0c7:efff:fe09:e460/64 scope link
       valid_lft forever preferred_lft forever
6: veth54a1557e@if2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue master cni0 state UP group default qlen 1000
    link/ether ae:41:56:29:ea:fa brd ff:ff:ff:ff:ff:ff link-netns cni-0c818f62-e7e6-4c9b-ab30-dfdb9cd395a3
    inet6 fe80::ac41:56ff:fe29:eafa/64 scope link
       valid_lft forever preferred_lft forever
7: veth685973da@if2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue master cni0 state UP group default qlen 1000
    link/ether 72:54:9e:8f:71:47 brd ff:ff:ff:ff:ff:ff link-netns cni-76140a16-51a8-6f83-6f9b-e0ccc63183e3
    inet6 fe80::7054:9eff:fe8f:7147/64 scope link
       valid_lft forever preferred_lft forever
```
<br/>

ファイアウォールアクセス許可
```
systemctl status firewalld
```
```
systemctl start firewalld
```
```
systemctl eneble firewalld
```

**Workerの設定**
Worker. 
kubeletのインストールまでした仮想マシンを複製する. 

workerで有効にする. 
```
systemclt start containerd
```
<br/>

swapオフ  
```
sudo swapoff -a
```
<br/>

```
sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab  
```
<br/>

```
systemctl start kubelet  
```
<br/>

```
systemctl enable kubelet
```
<br/>

```
systemctl enable containerd
```
<br/>

masterと名前重複すると登録できない. 
```
sudo hostnamectl set-hostname worker1
``` 
<br/>

新しいシェルを開く. 
```
exec bash
```
<br/>

workerをmasterに参加させる. 
```
kubeadm join 192.168.7.4:6443 --token i2nj1a.nnr6g6o4ef57khgi \
        --discovery-token-ca-cert-hash sha256:8fbfaff03c187af972445f2e2986a298789af803da675d7e3ce9292bd7dbe136
```
<br/>

pod作成
対象にするノードの名前確認
```
kubectl get node
```

```
NAME                    STATUS   ROLES           AGE     VERSION
localhost.localdomain   Ready    control-plane   15m     v1.33.4
worker1                 Ready    <none>          3m38s   v1.33.4
```
<br/>

**podを立てる**<br/>
マスターでファイル作成  
vi nginx-pod-worker.yaml. 

```
apiVersion: v1
kind: Pod
metadata:
  name: nginx-test-pod
spec:
  containers:
  - name: nginx-container
    image: nginx
  nodeSelector:
    # ここに、ステップ1で確認したワーカーノードのホスト名を正確に記入
    kubernetes.io/hostname: worker1
```
<br/>

マスターで作成. 
```
kubectl apply -f nginx-pod-worker.yaml
```

```
出力
pod/nginx-test-pod created
```
<br/>

マスターで確認. 
```
kubectl get pods -o wide
```

```
NAME             READY   STATUS    RESTARTS      AGE   IP           NODE      NOMINATED NODE   READINESS GATES
nginx-test-pod   1/1     Running   1 (22s ago)   36s   10.244.1.3   worker1   <none>           <none>
```
<br/>

worker1に作成されていることが確認できる

