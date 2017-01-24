WMV(H264+AAC or MP3)配信のやり方  
  
需要  
WMV(H264+AAC)配信をWMPで再生できるコーデックを見つけました  
2ちゃんねるのなんでも実況V板にある【ﾃﾝﾌﾟﾚ】鏡募集、実況ﾃｽﾄ、質問、代行ｽﾚ【必読】のスレにコーデックのURLがあります  
AXIS H.264 Video Decoder（最新verは5.0.12.0だけどQuick Syncで表示がバグるみたいだから4.0.0.0を推奨）と  
AAC ACM Codec（AXIS AAC Audio Decoder（最新verは4.0.0.0）と違ってHE-AACが再生可能）です  
両方ともインストールをすれば、WMPでWMV(H264+AAC)配信が視聴することが出来ます。  
MP3についてはコーデックをインストールしなくても視聴することが出来ます。  
ちゃんとKagamin2でリレーが出来るし動画のキャッシュも溜まらず配信がループすることもありません。  
WMP以外だとpcwmpとかPeerstPlayerでも再生することが出来ます  
コーデックを入れなくてもDirectShowベースのプレイヤー(HE-AAC再生可能。プレイヤーはPCRPlayerとかGesPlayerとか)とか  
Silverlight(HE-AAC再生不可能)とかVLC(HE-AAC再生可能)とかmpv(HE-AAC再生可能)でも再生することが出来ます  

AAC ACM Codec（x64（64-bit）版ではなくx86（32-bit）版をインストールして下さい）  
http://gral.y0.pl/~fcchandler/AACACM/

x264vfwを改造してWMVコンテナのH264の配信を再生出来るデコーダーを作りました※要ビルド  
https://github.com/shinji3/x264vfw

x265vfwを改造してWMVコンテナのH265の配信を再生出来るデコーダーを作りました※要ビルド  
https://github.com/shinji3/x265vfw

AndroidはMX Playerで再生することが出来ます  
https://play.google.com/store/apps/details?id=com.mxtech.videoplayer.ad  

※右上のメニューからネットワークストリームを選んで  
http://をmmsh://に変えて配信URLを開けば再生出来ます  

iOSはVLC for Mobileで再生することが出来ます  
https://itunes.apple.com/jp/app/vlc-for-mobile/id650377962  

※左のメニューからネットワークストリームを選んで  
http://をmmsh://かmms://に変えて配信URLを開けば再生出来ます  

コーデックを入れなくてもSilverlightを使えば再生出来ます  
下のサイトでSilverlightのプレイヤーでなん実の配信を再生することが出来るサイトです  
http://shinji3.github.io/  

WMV(H264+AAC)配信をする時は配信URLと一緒にこんな感じの  
URLを貼りつければコーデックを入れてない人でも再生が出来ます  
http://shinji3.github.io/?url=URLエンコードをした配信URL  

AXIS H.264 Video Decoderのアンインストール方法

コマンドプロンプトを管理者として実行して下のコマンドを実行

64bit OSの場合は  
regsvr32 /u "C:\Program Files (x86)\Axis Communications\Components\AxH264Dec.dll"  
del "C:\Program Files (x86)\Axis Communications\Components\AxH264Dec.dll"

32bit OSの場合は  
regsvr32 /u "C:\Program Files\Axis Communications\Components\AxH264Dec.dll"  
del "C:\Program Files\Axis Communications\Components\AxH264Dec.dll"

AXIS AAC Audio Decoderのアンインストール方法

コマンドプロンプトを管理者として実行して下のコマンドを実行

64bit OSの場合は  
regsvr32 /u "C:\Program Files (x86)\Axis Communications\Components\AxAacDec.dll"  
del "C:\Program Files (x86)\Axis Communications\Components\AxAacDec.dll"

32bit OSの場合は  
regsvr32 /u "C:\Program Files\Axis Communications\Components\AxAacDec.dll"  
del "C:\Program Files\Axis Communications\Components\AxAacDec.dll"

コーデックのバージョン情報の確認はWMPのバージョン情報からテクニカル サポート情報をクリックして  
ビデオ コーデックの欄にあるAXIS H.264 Video Decoderの所にバージョン情報が書いてあります。  
オーディオ コーデックの欄にあるAAC ACM Codecの所にバージョン情報が書いてあります。  

ステップ1  
必要なものをダウンロードしよう  
  
Open Broadcaster Software※略称はOBSです。個人的にはClassicの方がオススメ  
https://obsproject.com/  
  
RTMPDumpが含まれていないffmpeg※下のリンクのffmpegはRTMPDumpが含まれていません  
https://sourceforge.net/projects/mplayer-win32/files/FFmpeg/  
  
tsukasa.exe  
https://github.com/shinji3/tsukasa.exe/releases  
  
Kagamin2 v2.1.15  
http://kgm.fam.cx/index.php?%B6%C0%C3%D6%A4%AD%BE%ECv2  
  
ステップ2  
初期設定をしよう  
  
tsukasa.exeの圧縮ファイルを解凍する  
ffmpegの圧縮ファイルを解凍してtsukasa.exeと同じフォルダにffmpeg.exeを置く  
※7zの圧縮ファイルは7-Zipで解凍できます  
https://sevenzip.osdn.jp/
  
Kagamin2の圧縮ファイルを解凍する  
Kagamin2の設定で「Push配信有効」にチェックを入れる  
Kagamin2の設定で「使用ポートの登録」を8888から8080に変える

OBSをインストールする  
OBSの放送設定の設定は  
サーバー：rtmp://127.0.0.1:1935/live  
プレイパス/ストリームキー：livestream   
  
AXIS H.264 Video Decoderの話  
ビデオのエンコーダーはx264だと最新のデコーダーでも4.0.0.0のデコーダーでも大丈夫です。  
QuickSyncだと最新のデコーダーだと画面がバグります。デコーダーは4.0.0.0を使いましょう。  
Nvidia NVENCはハードウェアが無いので未確認です。誰か教えてください。
  
AXIS AAC Audio DecoderとSilverlightの話  
HE-AACには対応していません。OBS Classicでは気にする必要はありませんが、  
OBS StudioではiTunesもしくはQuickTimeをインストールしてるときに  
音声ビットレートが80もしくは64以下だとHE-AACになってWMPで音声を再生出来ません  
解決方法は音声ビットレートを72もしくは96以上にするとAAC-LCになってWMPで音声を再生出来ます  
もしくはiTunesとQuickTimeをアンインストールしましょう。そうすれば、どのビットレートでもWMPで音声を再生出来ます  

Silverlightの話  
例えばIPが127.0.0.1でポートが8080でKagamin2で配信してる場合は  
こんな感じのURLをSilverlightのプレイヤーに読み込ませれば再生出来ます  
mms://127.0.0.1:8080/?stream-switch  

/?stream-switchが重要でこれが無いとKagamin2で再生することが出来ない  

ステップ3  
配信をしよう  

その1  
Kagamin2を起動してURLを入れるテキストボックスを空欄にして接続ボタンを押す※IM状態がPUSH配信待機中になれば成功  

その2  
tsukasa.batを実行する
  
その3  
OBSを起動して配信開始※IM状態が正常になれば成功  
  
その4  
http://localhost:8080/のURLで配信が視聴できます。  

PeerCastの話  
PeerCast Stationを使ってる場合は最新の安定板か開発版を使わないと配信できません  
WMV(H264+AAC or MP3)配信の配信はFLVと同時配信も簡単に出来ます  

OBSの放送設定の設定は  
サーバー：rtmp://127.0.0.1:1936/live  
プレイパス/ストリームキー：livestream   

にして

tsukasa.batをメモ帳で開いて  
ffmpeg -f live_flv -listen 1 -i rtmp://127.0.0.1:1935/live/livestream -c copy -bsf:v h264_mp4toannexb -f asf_stream -map a -map v - | tsukasa http://127.0.0.1:8080/  
こうなってるのを  
ffmpeg -f live_flv -listen 1 -i rtmp://127.0.0.1:1936/live/livestream -c copy -f flv rtmp://localhost/live/livestream -c copy -bsf:v h264_mp4toannexb -f asf_stream -map a -map v - | tsukasa http://127.0.0.1:8080/  
こうして下さい

あとはPeerCast StationでソースはRTMP Source  
ストリームURLはrtmp://localhost/live/livestream  
でFLV配信の設定をしてステップ3の配信のやり方で配信できます  

ffmpegのみでの配信方法※上級者向け  
ffmpeg -v error -stats -rtbufsize 100M -f dshow -video_size 640x480 -framerate ntsc -i video="動画デバイス":audio="音声デバイス" -c:v libx264 -vtag H264 -x264-params repeat-headers=1 -preset veryfast -b:v 1000k -maxrate 1000k -bufsize 1000k -c:a aac -b:a 128k -f asf_stream -map a -map v - | tsukasa.exe http://localhost:8080  

-vtag H264と-x264-params repeat-headers=1が無いとWMPとSilverlightで再生できないことがあります  
video="動画デバイス":audio="音声デバイス"を自分の環境に合わせて設定してください  
-b:vは動画のビットレートです。-maxrateと-bufsizeも-b:vと同じ値に設定します。これを設定しないとビットレートが暴走します。  
-b:aは音声のビットレートです。-video_sizeは解像度です。-framerateはfpsです。  

技術的な情報  
WMPエンジンでMMSプロトコルを使用した配信はDirectShowで再生出来ません  
WMPエンジンを使わないでDirectShowを直接扱うプレイヤーを作ればMMSプロトコルでDirectShowで再生出来ます  
WMPエンジンでMMSプロトコルを使用した配信を再生したい場合はDMOかVFWかACMのコーデックが必要です  
WMPエンジンでMMSプロトコルを使用した配信をVFWで再生するにはICM_DECOMPRESSEX系の命令に対応する必要があります  

MMSプロトコルに対応している動画コーデック一覧  
AXIS H.264 Video Decoder　※ソースなし、DMO  
UtVideoDMO ※ソースあり、DMO、VFWはMMSに対応していない、FFMPEGでエンコードとデコードが出来る  
https://github.com/umezawatakeshi/utvideo  
VP3 ※ソースあり、VFW、FFMPEGでデコードが出来る  
http://www.free-codecs.com/download/vp3.htm  
https://svn.xiph.org/releases/vp3/  
https://svn.xiph.org/trunk/vp32  
https://svn.xiph.org/branches/vp32/vp32/  
VP6 ※ソースなし、VFW、FFMPEGでデコードが出来る  
http://web.archive.org/web/20041212110911/http://www.on2.com/software/vp6_vfw_codec.exe  
VP7 ※ソースなし、VFW、FFMPEGでデコードが出来る  
http://www.free-codecs.com/download/vp7.htm  
AVIzlib ※ソースなし、VFW、FFMPEGでエンコードとデコードが出来る  
https://web.archive.org/web/20060228075216/http://www.geocities.co.jp/Playtown-Denei/2837/LRC.htm  
AVImszh ※ソースなし、VFW、FFMPEGでデコードが出来る  
https://web.archive.org/web/20060228075216/http://www.geocities.co.jp/Playtown-Denei/2837/LRC.htm  

MMSプロトコルに対応している音声コーデック一覧  
AXIS AAC Audio Decoder　※ソースなし、DMO、HE-AACには対応していない  
AAC ACM Codec　※ソースあり、ACM、HE-AACにも対応している  
http://gral.y0.pl/~fcchandler/AACACM/  
AC3 ACM Codec　※ソースあり、ACM  
http://gral.y0.pl/~fcchandler/AC3ACM/  
