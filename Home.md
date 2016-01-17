WMV配信(H.264+AAC or MP3)のやり方  
  
需要  
WMV配信(H.264+AAC)をWMPで再生できるコーデックを見つけました。  
AXIS H.264 Video Decoder（最新verは5.0.12.0）と  
AXIS AAC Audio Decoder（最新verは4.0.0.0）です  
両方ともインストールをすれば、WMPでWMV配信(H.264+AAC)が視聴することが出来ます。  
MP3についてはコーデックをインストールしなくても視聴することが出来ます。  
ちゃんとKagamin2でリレーが出来るし動画のキャッシュも溜まらずループもしません。  
WMP以外だとpcwmpとかVLCとかmpvでも視聴することが出来ます。
  
ステップ1  
必要なものをダウンロードしよう  
  
Open Broadcaster Software※略称はOBS  
https://obsproject.com/  
  
ffmpeg  
http://ffmpeg.zeranoe.com/builds/  
  
tsukasa.exe  
https://github.com/shinji3/tsukasa.exe/releases  
  
Kagamin2 v2.1.15  
http://kgm.fam.cx/index.php?%B6%C0%C3%D6%A4%AD%BE%ECv2  
  
nginx 1.7.12.1 ※最新のnginxはrtmpモジュールが使えません  
http://nginx-win.ecsds.eu/download/nginx%201.7.12.1%20Lizard.zip  
  
ステップ2  
初期設定をしよう  
  
OBSをインストールする  
nginxの圧縮ファイルを解凍する  
  
tsukasa.exeの圧縮ファイルを解凍して  
nginxのconfフォルダの中にnginx.confを置く  
nginx.exeと同じフォルダにnginx-start.batとnginx-stop.batを置く  
  
ffmpegの圧縮ファイルを解凍してtsukasa.exeと同じフォルダにffmpeg.exeを置く  
  
Kagamin2の圧縮ファイルを解凍する  
Kagamin2の設定で「Push配信有効」にチェックを入れる  
Kagamin2の設定で「使用ポートの登録」を8888から8080に変える
  
OBSの放送設定の設定は  
サーバー：rtmp://127.0.0.1:1935/live  
プレイパス/ストリームキー：livestream   
  
ビデオのエンコーダーはx264を使いましょう。  
QuickSyncだとKagamin2で配信は出来ますがKagamin2でリレーが出来ません。  
Nvidia NVENCは未確認。※なんでも実況で配信する場合の話でPeercastで配信する場合はどれでも大丈夫だと思う  
  
ステップ3  
配信をしよう  
  
その1  
nginx-start.batを実行してnginxを起動する※nginxの終了はnginx-stop.bat  
  
その2  
OBSを起動して配信開始  
  
その3  
Kagamin2を起動してURLを入れるテキストボックスを空欄にして接続ボタンを押す※IM状態がPUSH配信待機中になれば成功  
  
その4  
FLV2WMV.batを実行する※IM状態が正常になれば成功  
  
その5  
http://localhost:8080/のURLで配信が視聴できます。  
