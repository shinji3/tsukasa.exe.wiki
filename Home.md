WMV(H264+AAC or MP3)配信のやり方  
  
需要  
WMV(H264+AAC)配信をWMPで再生できるコーデックを見つけました。  
AXIS H.264 Video Decoder（最新verは5.0.12.0だけどQuick Syncで表示がバグるみたいだから4.0.0.0を推奨）と  
AXIS AAC Audio Decoder（最新verは4.0.0.0）です  
両方ともインストールをすれば、WMPでWMV(H264+AAC)配信が視聴することが出来ます。  
MP3についてはコーデックをインストールしなくても視聴することが出来ます。  
ちゃんとKagamin2でリレーが出来るし動画のキャッシュも溜まらず配信がループすることもありません。  
WMP以外だとpcwmpとかPeerstPlayerでも再生することが出来ます  
コーデックを入れなくてもVLCとかmpvでも再生することが出来ます  

コーデックを入れなくてもSilverlightを使えば再生出来ます  
下のサイトでSilverlightのプレイヤーでなん実の配信を見ることが出来るサイトです  
http://shinji3.github.io/  

WMV(H264+AAC)配信をする時は配信URLと一緒にこんな感じの  
URLを貼りつければコーデックを入れてない人でも再生が出来ます  
http://shinji3.github.io/?url=配信URL  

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
オーディオ コーデックの欄にあるAXIS AAC Audio Decoderの所にバージョン情報が書いてあります。  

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
PeerCast Stationを使ってる場合は開発版を使わないと配信できません。次に出る安定板なら配信できます  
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

これでWMV(H264+AAC or MP3)配信の配信方法の説明は終わりです  
ここから下はtsukasa.exeでこういうことも出来るよ的な感じのオマケです  

コーデックをインストールしなくても見れるWMV(mpeg4+MP3)でも配信が出来ます。  
以下は配信例。画質と重さのバランス的には配信例6がオススメです。

設定例0  
ffmpeg -rtbufsize 100M -f dshow -video_size 640x480 -framerate ntsc -i video="動画デバイス":audio="音声デバイス" -c:v mpeg4 -b:v 1000k -maxrate 1000k -bufsize 2000k -g 300 -vtag M4S2 -flags +global_header+mv4+aic -me_range 128 -me_method epzs -qcomp 0.6 -qdiff 6 -i_qfactor -0.6 -rc_eq "1+(tex/avgTex-1)*qComp" -mpeg_quant 1 -mbd rd -mpv_flags +naq+skip_rd+qp_rd -last_pred 5 -cmp 2 -subcmp 2 -precmp 2 -dia_size -1 -pre_dia_size -1 -preme 2 -lumi_mask 0.3 -dark_mask 0.3 -tcplx_mask 0.1 -scplx_mask 0.3 -threads 0 -sws_flags lanczos+accurate_rnd -s 640x480 -r ntsc -c:a libmp3lame -q:a 6 -f asf_stream -map 0:a -map 0:v - | tsukasa http://127.0.0.1:8080/

設定例1  
ffmpeg -rtbufsize 100M -f dshow -video_size 640x480 -framerate ntsc -i video="動画デバイス":audio="音声デバイス" -c:v mpeg4 -b:v 1000k -maxrate 1000k -bufsize 2000k -g 300 -vtag M4S2 -flags +global_header+mv4+aic -me_range 128 -me_method epzs -qcomp 0.6 -qdiff 6 -i_qfactor -0.6 -rc_eq "1+(tex/avgTex-1)*qComp" -mpeg_quant 1 -mbd rd -mpv_flags +skip_rd -last_pred 5 -cmp 2 -subcmp 2 -precmp 2 -dia_size -1 -pre_dia_size -1 -preme 2 -lumi_mask 0.3 -dark_mask 0.3 -tcplx_mask 0.1 -scplx_mask 0.3 -threads 0 -sws_flags lanczos+accurate_rnd -s 640x480 -r ntsc -c:a libmp3lame -q:a 6 -f asf_stream -map 0:a -map 0:v - | tsukasa http://127.0.0.1:8080/

設定例2  
ffmpeg -rtbufsize 100M -f dshow -video_size 640x480 -framerate ntsc -i video="動画デバイス":audio="音声デバイス" -c:v mpeg4 -b:v 1000k -maxrate 1000k -bufsize 2000k -g 300 -vtag M4S2 -flags +global_header+mv4+aic -me_range 128 -me_method epzs -qcomp 0.6 -qdiff 6 -i_qfactor -0.6 -rc_eq "1+(tex/avgTex-1)*qComp" -mpeg_quant 1 -mbd rd -mpv_flags +skip_rd -last_pred 5 -cmp 2 -subcmp 2 -dia_size -1 -preme 2 -lumi_mask 0.3 -dark_mask 0.3 -tcplx_mask 0.1 -scplx_mask 0.3 -threads 0 -sws_flags lanczos+accurate_rnd -s 640x480 -r ntsc -c:a libmp3lame -q:a 6 -f asf_stream -map 0:a -map 0:v - | tsukasa http://127.0.0.1:8080/

設定例3  
ffmpeg -rtbufsize 100M -f dshow -video_size 640x480 -framerate ntsc -i video="動画デバイス":audio="音声デバイス" -c:v mpeg4 -b:v 1000k -maxrate 1000k -bufsize 2000k -g 300 -vtag M4S2 -flags +global_header+mv4+aic -me_range 128 -me_method epzs -qcomp 0.6 -qdiff 6 -i_qfactor -0.6 -rc_eq "1+(tex/avgTex-1)*qComp" -mpeg_quant 1 -mbd rd -mpv_flags +skip_rd -last_pred 5 -subcmp 2 -dia_size -1 -preme 2 -lumi_mask 0.3 -dark_mask 0.3 -tcplx_mask 0.1 -scplx_mask 0.3 -threads 0 -sws_flags lanczos+accurate_rnd -s 640x480 -r ntsc -c:a libmp3lame -q:a 6 -f asf_stream -map 0:a -map 0:v - | tsukasa http://127.0.0.1:8080/

設定例4  
ffmpeg -rtbufsize 100M -f dshow -video_size 640x480 -framerate ntsc -i video="動画デバイス":audio="音声デバイス" -c:v mpeg4 -b:v 1000k -maxrate 1000k -bufsize 2000k -g 300 -vtag M4S2 -flags +global_header+aic -me_range 128 -me_method epzs -qcomp 0.6 -qdiff 6 -i_qfactor -0.6 -rc_eq "1+(tex/avgTex-1)*qComp" -mpeg_quant 1 -mbd rd -mpv_flags +skip_rd -last_pred 5 -subcmp 2 -dia_size -1 -preme 2 -lumi_mask 0.3 -dark_mask 0.3 -tcplx_mask 0.1 -scplx_mask 0.3 -threads 0 -sws_flags lanczos+accurate_rnd -s 640x480 -r ntsc -c:a libmp3lame -q:a 6 -f asf_stream -map 0:a -map 0:v - | tsukasa http://127.0.0.1:8080/

設定例5  
ffmpeg -rtbufsize 100M -f dshow -video_size 640x480 -framerate ntsc -i video="動画デバイス":audio="音声デバイス" -c:v mpeg4 -b:v 1000k -maxrate 1000k -bufsize 2000k -g 300 -vtag M4S2 -flags +global_header+aic -me_range 128 -me_method epzs -qcomp 0.6 -qdiff 6 -i_qfactor -0.6 -rc_eq "1+(tex/avgTex-1)*qComp" -mpeg_quant 1 -mbd rd -mpv_flags +skip_rd -last_pred 5 -subcmp 2 -dia_size -1 -lumi_mask 0.3 -dark_mask 0.3 -tcplx_mask 0.1 -scplx_mask 0.3 -threads 0 -sws_flags lanczos+accurate_rnd -s 640x480 -r ntsc -c:a libmp3lame -q:a 6 -f asf_stream -map 0:a -map 0:v - | tsukasa http://127.0.0.1:8080/

設定例6  
ffmpeg -rtbufsize 100M -f dshow -video_size 640x480 -framerate ntsc -i video="動画デバイス":audio="音声デバイス" -c:v mpeg4 -b:v 1000k -maxrate 1000k -bufsize 2000k -g 300 -vtag M4S2 -flags +global_header+aic -me_range 128 -me_method epzs -qcomp 0.6 -qdiff 6 -i_qfactor -0.6 -rc_eq "1+(tex/avgTex-1)*qComp" -mpeg_quant 1 -mbd rd -mpv_flags +skip_rd -last_pred 5 -subcmp 2 -lumi_mask 0.3 -dark_mask 0.3 -tcplx_mask 0.1 -scplx_mask 0.3 -threads 0 -sws_flags lanczos+accurate_rnd -s 640x480 -r ntsc -c:a libmp3lame -q:a 6 -f asf_stream -map 0:a -map 0:v - | tsukasa http://127.0.0.1:8080/

設定例7  
ffmpeg -rtbufsize 100M -f dshow -video_size 640x480 -framerate ntsc -i video="動画デバイス":audio="音声デバイス" -c:v mpeg4 -b:v 1000k -maxrate 1000k -bufsize 2000k -g 300 -vtag M4S2 -flags +global_header+aic -me_range 128 -me_method epzs -qcomp 0.6 -qdiff 6 -i_qfactor -0.6 -rc_eq "1+(tex/avgTex-1)*qComp" -mpeg_quant 0 -mbd rd -subcmp 2 -lumi_mask 0.3 -dark_mask 0.3 -tcplx_mask 0.1 -scplx_mask 0.3 -threads 0 -sws_flags lanczos+accurate_rnd -s 640x480 -r ntsc -c:a libmp3lame -q:a 6 -f asf_stream -map 0:a -map 0:v - | tsukasa http://127.0.0.1:8080/

設定例8  
ffmpeg -rtbufsize 100M -f dshow -video_size 640x480 -framerate ntsc -i video="動画デバイス":audio="音声デバイス" -c:v mpeg4 -b:v 1000k -maxrate 1000k -bufsize 2000k -g 300 -vtag M4S2 -flags +global_header+aic -me_range 128 -me_method epzs -qcomp 0.6 -qdiff 6 -i_qfactor -0.6 -rc_eq "1+(tex/avgTex-1)*qComp" -mpeg_quant 0 -mbd rd -lumi_mask 0.3 -dark_mask 0.3 -tcplx_mask 0.1 -scplx_mask 0.3 -threads 0 -sws_flags lanczos+accurate_rnd -s 640x480 -r ntsc -c:a libmp3lame -q:a 6 -f asf_stream -map 0:a -map 0:v - | tsukasa http://127.0.0.1:8080/

設定例9  
ffmpeg -rtbufsize 100M -f dshow -video_size 640x480 -framerate ntsc -i video="動画デバイス":audio="音声デバイス" -c:v mpeg4 -b:v 1000k -maxrate 1000k -bufsize 2000k -g 300 -vtag M4S2 -flags +global_header -me_range 128 -me_method epzs -qcomp 0.6 -qdiff 6 -i_qfactor -0.6 -rc_eq "1+(tex/avgTex-1)*qComp" -mpeg_quant 0 -mbd rd -lumi_mask 0.3 -dark_mask 0.3 -tcplx_mask 0.1 -scplx_mask 0.3 -threads 0 -sws_flags lanczos+accurate_rnd -s 640x480 -r ntsc -c:a libmp3lame -q:a 6 -f asf_stream -map 0:a -map 0:v - | tsukasa http://127.0.0.1:8080/

設定例10  
ffmpeg -rtbufsize 100M -f dshow -video_size 640x480 -framerate ntsc -i video="動画デバイス":audio="音声デバイス" -c:v mpeg4 -b:v 1000k -maxrate 1000k -bufsize 2000k -g 300 -vtag M4S2 -flags +global_header -me_range 128 -me_method epzs -qcomp 0.6 -qdiff 6 -i_qfactor -0.6 -rc_eq "1+(tex/avgTex-1)*qComp" -mpeg_quant 0 -lumi_mask 0.3 -dark_mask 0.3 -tcplx_mask 0.1 -scplx_mask 0.3 -threads 0 -sws_flags lanczos+accurate_rnd -s 640x480 -r ntsc -c:a libmp3lame -q:a 6 -f asf_stream -map 0:a -map 0:v - | tsukasa http://127.0.0.1:8080/