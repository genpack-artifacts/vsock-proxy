# vsock-proxy

ゲストVM上で動作しているサービスにVSOCKを使ってホストからアクセスする道筋の検証をするために作成したgenpackアーティファクト

## 説明

systemd-socket-proxydというものがsystemdに付属していて、これ呼び出すためのサービステンプレートを作成して有効にするだけでゲスト（サービス提供）側は完了。このアーティファクトでは例として80番ポートのApacheをVSOCKで外にエクスポートしている。

ホスト（サービス利用）側は socatを使ってUNIXドメインソケットやTCPポートをVSOCKにProxyする
```
# UNIXドメインソケット
socat UNIX-LISTEN:/tmp/vsock-proxy@80.sock,fork,group=apache,mode=0660 VSOCK-CONNECT:<CID>:80
# TCP(8080)
socat TCP-LISTEN:8080,fork,reuseaddr VSOCK-CONNECT:<CID>:80
```

curlでUNIXドメインソケットにHTTPアクセスする例
```
curl --unix-socket /tmp/vsock-proxy\@80.sock http://localhost/
```

## ホスト側ApacheからReverse Proxyする試み

ApacheはアップストリームにUNIXドメインソケットを指定できる

```
<VirtualHost *:80>
        ServerName vsock-proxy.localhost

        ProxyPass        / unix:/tmp/vsock-proxy@80.sock|http://localhost/
        ProxyPassReverse / unix:/tmp/vsock-proxy@80.sock|http://localhost/
</VirtualHost>
```

ただしソケットにはApacheの実行権限でRWアクセスできる必要がある。また、systemdでPrivateTmpを有効にしてApacheが起動されている場合は/tmp以下に作成したソケットにはアクセスできないことに注意

``
systemctl edit apache2.service
```

```
[Service]
PrivateTmp=false
```



