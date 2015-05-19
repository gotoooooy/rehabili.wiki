======================================
NWSP試験対策：低レイヤプロトコルの理解
======================================

秋にネットワークスペシャリストを目指すぜ！というメンバが３人いたので、
プログラム練習兼用の以下の問題作ってみました。等幅フォントで見てね。

問題
----
PC,Hub,Cableなどネットワークの構成要素をJava/Ruby/Python等の
クラスとして実装する。

設問で与えられた[構成図]を[モデル化]し、[入力]に対して[出力]が
得られるようにせよ

### 問1

PC,Hub,Cableを実装せよ

[構成図]

```
+-----+    +-----+    +-----+
| pc1 |----| hub |----| pc2 |
+-----+    +-----+    +-----+

[モデル化/Java]
Pc pc1 = new PC("pc1","A");
Pc pc2 = new PC("pc2","B");

Cable cable1 = new Cable;
Cable cable2 = new Cable;

cable1.connect(pc1,hub);
cable2.connect(pc2,hub);

[入力/Java]
pc1.send(new String[] {"B","hello"});
pc1.send(new String[] {"C","hello"});

[モデル化/Ruby]
pc1 = PC.new name: "pc1", mac_addr: "A"
pc2 = PC.new name: "pc2", mac_addr: "B"
hub = Hub.new name: "hub"

Cable.connect pc1,hub
Cable.connect pc2,hub

[入力/Ruby]
pc1.send ["B","hello"]
pc1.send ["C","hello"]

[出力]
pc1: send packet ["B","hello"] 
hub: recv packet  ["B","hello"]
hub: send packet  ["B","hello"]
pc2: recv packet ["B",hello]
pc1: send packet ["C","hello"] 
hub: recv packet  ["C","hello"]
hub: send packet  ["C","hello"]
pc2: reject packet ["C",hello]
```

### 問題２

ループ構成によるブロードキャストストーム発生の確認


```
[構成図]

+-----+    +-----+    +-----+    +-----+    +-----+
| pc1 |----| hub1|----| hub2|----| hub3|----| pc2 |
+-----+    +-----+    +-----+    +-----+    +-----+
              |                     |
              +---------------------+

[入力]
pc1.send ["B","hello"]

[出力]
stack level too deep等で異常終了することを確認
```

### 問題３

STPの仕組みを調べ、同じ考えのプロトコルの実装により
ループ構成を回避せよ


### 問題４

VLANを実装せよ


```

[構成図]

+-----+    +-----+    +-----+    +-----+
| pc1 |----| hub1|----| hub2|----| pc2 |
+-----+    +-----+    +-----+    +-----+
              |          |                     
           +-----+    +-----+
           | pc3 |    | pc4 |
           +-----+    +-----+
```
hub1とhub2はトランク（タグVLAN）接続
pc1,pc4の接続ポートのVLAN-IDは100
pc2,pc3の接続ポートのVLAN-IDは200

pc1 <-> pc4が通信できること
pc2 <-> pc3が通信できること
pc1 <-> pc3が通信できないこと
pc2 <-> pc4が通信できないこと
また、その時のhub1,hub2の挙動を確認
