# Master<br/>
## enp0s8<br/>
192.168.3.9<br/>
ブリッジネットワーク<br/>
VirtualboxのDHCP<br/>
ネット通信用<br/>
IPは変わる、ネットワークによって<br/><br/>

## enp0s9<br/>
192.168.7.7<br/>
Natネットワーク<br/>
DHCPオフ<br/>
静的VM内で設定<br/>
内部VM通信用<br/>
k8sAPI通信用<br/><br/>

# Worker<br/>
## enp0s8<br/>
192.168.3.18<br/>
ブリッジネットワーク<br/>
VirtualboxのDHCP<br/>
ネット通信用<br/>
IPは変わる、ネットワークによって<br/>

## enp0s9<br/>
192.168.7.8<br/>
Natネットワーク<br/>
DHCPオフ<br/>
静的VM内で設定<br/>
内部VM通信用<br/>
k8sAPI用<br/>
