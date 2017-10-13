WMV(HEVC or H264 or MPEG4+AAC or MP3)配信のやり方  
  
需要  
WMV(HEVC or H264 or MPEG4+AAC or MP3)配信をWMPで再生できるコーデックを作りました  

WMV-Codec-Pack  
https://github.com/shinji3/WMV-Codec-Pack/releases

WMV-Codec-Packをインストールをすれば、WMPでWMV(HEVC or H264 or MPEG4+AAC or MP3)配信が視聴することが出来ます  
WMV-Codec-PackはHEVCにも対応してますがOBSで配信は出来ません。ffmpegで-vtag HEVC -flags +loop-global_headerを付けて配信して下さい  
MPEG4とMP3についてはコーデックをインストールしなくても視聴することが出来ます  
ちゃんとKagamin2でリレーが出来るし動画のキャッシュも溜まらず配信がループすることもありません  
WMP以外だとpcwmpとかPeerstPlayerでも再生することが出来ます  
コーデックを入れなくてもDirectShowベースのプレイヤー(プレイヤーはPCRPlayerとかGesPlayerとか)とか  
VLCとかmpvでも再生することが出来ます  
Silverlightでも再生は出来ますがHE-AACを再生出来ないので非推奨です  

Androidはmpvで再生することが出来ます※ハードウェアデコードだと再生がおかしくなることもある  
https://play.google.com/store/apps/details?id=is.xyz.mpv  

※右上のメニューからOpen URLを選んで  
http:// をmmsh:// かmms:// に変えて配信URLを開けば再生出来ます  

iOSはVLC for Mobileで再生することが出来ます  
https://itunes.apple.com/jp/app/vlc-for-mobile/id650377962  

※左のメニューからネットワークストリームを選んで  
http:// をmmsh:// かmms:// に変えて配信URLを開けば再生出来ます  

HE-AACを再生出来ないので非推奨ですがコーデックを入れなくてもSilverlightを使えば再生出来ます  
下のサイトでSilverlightのプレイヤーでなん実の配信を再生することが出来るサイトです  
http://shinji3.github.io/  

WMV(H264+AAC)配信をする時は配信URLと一緒にこんな感じの  
URLを貼りつければコーデックを入れてない人でも再生が出来ます  
http://shinji3.github.io/?url=URLエンコードをした配信URL  

コーデックの確認はWMPのバージョン情報からテクニカル サポート情報をクリックして  
ビデオ コーデックの欄にあるx264vfw - H.264/MPEG-4 AVC codecの所に書いてあります。  
ビデオ コーデックの欄にあるx265vfw - H.265/MPEG-H codecの所に書いてあります。  
オーディオ コーデックの欄にあるAAC ACM Codecの所に書いてあります。  

ステップ1  
必要なものをダウンロードしよう  
  
Open Broadcaster Software※略称はOBSです  
https://obsproject.com/  
  
RTMPDumpが含まれていないffmpeg  
※下のリンクのffmpegはRTMPDumpが含まれていません  
※OBSを使わずffmpegだけで配信する場合は別のffmpegでも大丈夫です  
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
  
Silverlightの話  
HE-AACには対応していません。OBS Classicでは気にする必要はありませんが、  
OBS StudioではiTunesもしくはQuickTimeをインストールしてるときに  
音声ビットレートが80もしくは64以下だとHE-AACになってSilverlightで音声を再生出来ません  
解決方法は音声ビットレートを72もしくは96以上にするとAAC-LCになってSilverlightで音声を再生出来ます  
もしくはiTunesとQuickTimeをアンインストールしましょう。そうすれば、どのビットレートでもSilverlightで音声を再生出来ます  

ステップ3  
配信をしよう  

その1  
Kagamin2を起動してURLを入れるテキストボックスを空欄にして接続ボタンを押す※IM状態がPUSH配信待機中になれば成功  

その2  
tsukasa.batを実行する
  
その3  
OBSを起動して配信開始※IM状態が正常になれば成功  
  
その4  
http://localhost:8080/ のURLで配信が視聴できます。  

VLCとかSilverlightなどのプレイヤーでカクつく問題  
WMV-Codec-Packを入れたWMPだとカクつくことはありませんが  
プレイヤーよってはBフレームを使うとカクつくことがあります  
これはプレイヤーのバグなのでVLCだとバグ報告すれば直ると思いますが  
SilverlightはMSに見捨てられている感じなのでバグ報告しても直らないと思います  
対処法としてはBフレームを無効にすれば解決しますがその分画質が悪くなります  

OBS Studioの対処法は「設定」の「出力」の所で設定をします  
「エンコーダ」が「x264」で「出力モード」が「基本」の時は「高度なエンコーダの設定を有効にする」にチェックして「エンコーダのカスタム設定」で「bframes=0」を指定して下さい  
「エンコーダ」が「x264」で「出力モード」が「詳細」の時は「x264オプション」で「bframes=0」を指定して下さい  
「エンコーダ」が「Quick Sync」の時は「出力モード」を「詳細」にして「プロファイル」で「baseline」を指定して下さい  
「エンコーダ」が「NVENC」の時は「出力モード」を「詳細」にして「B-フレーム」で「0」を指定して下さい  

OBS Classicの対処法は「設定」の「エンコード」の所で「エンコーダー」によって違った設定をします  
「エンコーダー」が「x264」の時は「設定」の「詳細設定」にある「x264の詳細設定」にチェックして「bframes=0」を指定して下さい  
「エンコーダー」が「Quick Sync」の時は「設定」の「詳細設定」にある「カスタム Quick Sync エンコーダー設定」にチェックして「bframes=0」を指定して下さい  
「エンコーダー」が「NVENC」の時は「設定」の「エンコード」にある「CBRを有効にする」にチェックして下さい  

OBSを使わずffmpegで配信してる時の対処法は「-bf 0」をコマンドに追加するだけです  

PeerCastの話  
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

OBSを使わないffmpegとKagamin2を使った配信をするなら下のページのffmpegがオススメ  
https://ffmpeg.zeranoe.com/builds/  

※video="動画デバイス":audio="音声デバイス"は自分にあったものを入力して下さい  
ffmpegで使えるデバイスの一覧を出力させるコマンドです  
ffmpeg -list_devices true -f dshow -i dummy 2> dshow.txt  

OBSを使わないffmpegとKagamin2を使ったH264配信方法※上級者向け  
ffmpeg -v error -stats -rtbufsize 100M -f dshow -video_size 640x480 -framerate ntsc -i video="動画デバイス":audio="音声デバイス" -c:v libx264 -vtag H264 -flags +loop-global_header -preset veryfast -b:v 1000k -maxrate 1000k -bufsize 1000k -c:a aac -b:a 128k -f asf_stream -map a -map v - | tsukasa.exe http://localhost:8080  

-vtag H264 -flags +loop-global_headerが無いとPCRPlayer(※OS標準のコーデック)とSilverlightで再生できません  
-b:vは動画のビットレートです。-maxrateと-bufsizeも-b:vと同じ値に設定します。これを設定しないとビットレートが暴走します。  
-b:aは音声のビットレートです。-video_sizeは解像度です。-framerateはfpsです。  
ハードウェアエンコードしたい場合はlibx264の代わりにh264_nvencかh264_qsvをお使いください。  

OBSを使わないffmpegとKagamin2を使ったHEVC配信方法※上級者向け  
ffmpeg -v error -stats -rtbufsize 100M -f dshow -video_size 640x480 -framerate ntsc -i video="動画デバイス":audio="音声デバイス" -c:v libx265 -vtag HEVC -flags +loop-global_header -preset ultrafast -b:v 1000k -maxrate 1000k -bufsize 1000k -c:a aac -b:a 128k -f asf_stream -map a -map v - | tsukasa.exe http://localhost:8080

HEVCで配信したい場合は-vtag HEVC -flags +loop-global_headerを付けて配信をして下さい  
PCRPlayer(※OS標準のコーデック)でHEVCを再生できるか試して見ましたが出来ませんでした  
ですが、-vtag HEVCを指定しているとLAVFiltersをインストールしていれば再生出来ます  
ハードウェアエンコードしたい場合はlibx265の代わりにhevc_nvencかhevc_qsvをお使いください。  

OBSを使わないffmpegとKagamin2を使ったMPEG4配信方法※上級者向け  
ffmpeg -v error -stats -rtbufsize 100M -f dshow -video_size 640x480 -framerate ntsc -i video="動画デバイス":audio="音声デバイス" -c:v mpeg4 -vtag M4S2 -flags +global_header -me_range 128 -g 300 -b:v 1000k -maxrate 1000k -bufsize 1000k -c:a libmp3lame -b:a 128k -f asf_stream -map a -map v - | tsukasa.exe http://localhost:8080

MPEG4で配信したい場合は-vtag M4S2 -flags +global_headerを付けて配信をして下さい  
MPEG4とMP3の組み合わせならコーデックが無くてもWMP12で再生することが出来ます  
-me_range 128を付けると画質が下がる代わりにWMP11(VistaとXP)でも再生できるようになりますがOSのサポート終了してるので無くても問題はありません  
-g 300はキーフレームの間隔です。30fpsだと10秒に一回キーフレームになるという計算です。fpsに合わせて-gを設定して下さい  

技術的な情報  
WMPエンジンでMMSプロトコルを使用した配信はDirectShowで再生出来ません  
WMPエンジンを使わないでDirectShowを直接扱うプレイヤーを作ればMMSプロトコルでDirectShowで再生出来ます  
WMPエンジンでMMSプロトコルを使用した配信を再生したい場合はDMOかVFWかACMのコーデックが必要です  
WMPエンジンでMMSプロトコルを使用した配信をVFWで再生するにはICM_DECOMPRESSEX系の命令に対応する必要があります  
コーデックを作る場合、動画は BITMAPINFOHEADER 音声は WAVEFORMATEX を使って処理します  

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

デフォのWMPに対応してるffmpegのコーデック一覧  
rawvideo ※ロスレス  
cinepak  
msvideo1  
msmpeg4v2  
msmpeg4v3  
wmv1  
wmv2  
mpeg4  

pcm_u8 ※ロスレス  
pcm_s16le ※ロスレス  
pcm_s24le ※ロスレス  
pcm_s32le ※ロスレス  
adpcm_ms  
pcm_mulaw  
adpcm_ima_wav  
gsm_ms ※ -ac 1 -ar 8000 -b:a 13000 が必須  
wmav1  
wmav2  
mp3

Silverlightの話  
例えばIPが127.0.0.1でポートが8080でKagamin2で配信してる場合は  
こんな感じのURLをSilverlightのプレイヤーに読み込ませれば再生出来ます  
mms://127.0.0.1:8080/?stream-switch  

/?stream-switchが重要でこれが無いとKagamin2で再生することが出来ない  

WMVのコーデックID  

動画  
AV1   'AV01'  
VP9   'VP90'  
VP8   'VP80'  
HEVC  'HEVC'  
H264  'H264'  
mpeg4 'M4S2'  

音声  
OPUS   0x704F  
VORBIS 0x566F  
AAC    0x00FF  
MP3    0x0055  

参考  
https://github.com/FFmpeg/FFmpeg/blob/master/libavformat/riff.c  
https://msdn.microsoft.com/ja-jp/library/windows/desktop/aa370819(v=vs.85).aspx  
https://msdn.microsoft.com/ja-jp/library/windows/desktop/aa372553(v=vs.85).aspx  
C:\Program Files (x86)\Windows Kits\10\Include\version\um\mfapi.h  
C:\Program Files (x86)\Windows Kits\10\Include\version\shared\mmreg.h  
