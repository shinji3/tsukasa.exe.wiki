WMV(H264+AAC or MP3)配信のやり方  

需要  
WMV(H264+AAC or MP3)配信をWMPで再生する方法を見つけました  

Kagamin2がhttptとhttpuに対応してる場合  
配信URLのhttp:// をhttpt:// かhttpu:// に変えてWMPで開くと再生が出来ます  

Kagamin2がhttptとhttpuに対応してない場合はWMV-Codec-Packをインストールして配信URLをWMPで開くと再生が出来ます  

WMV-Codec-Pack  
https://github.com/shinji3/WMV-Codec-Pack/releases  

ちゃんとKagamin2でリレーが出来るし動画のキャッシュも溜まらず配信がループすることもありません  
WMP以外だとpcwmpとかPeerstPlayerとかPCRPlayerとかVLCとかmpvでも再生することが出来ます  

AndroidはVLC for Androidで再生することが出来ます  
https://play.google.com/store/apps/details?id=org.videolan.vlc  

※左のメニューからMRLを開くを選んで  
http:// をmmsh:// かmms:// に変えて配信URLを開けば再生出来ます  

iOSはVLC for Mobileで再生することが出来ます  
https://itunes.apple.com/jp/app/vlc-for-mobile/id650377962  

※左のメニューからネットワークストリームを選んで  
http:// をmmsh:// かmms:// に変えて配信URLを開けば再生出来ます  

ステップ1  
必要なものをダウンロードしよう  

Open Broadcaster Software※略称はOBSです  
https://obsproject.com/  

librtmp(RTMPDump)が含まれていないffmpeg  
https://ffmpeg.zeranoe.com/builds/  

tsukasa.exe  
https://github.com/shinji3/tsukasa.exe/releases  

httptとhttpuに対応したKagamin2  
https://github.com/shinji3/kagamin2/releases  

ステップ2  
初期設定をしよう  

tsukasa.exeの圧縮ファイルを解凍する  
ffmpegの圧縮ファイルを解凍してtsukasa.exeと同じフォルダにffmpeg.exeを置く  

Kagamin2の圧縮ファイルを解凍する  
Kagamin2の設定で「Push配信有効」にチェックを入れる  
Kagamin2の設定で「使用ポートの登録」を8080にする  

OBSをインストールする  
OBSの放送設定の設定は  
サーバー：rtmp://127.0.0.1:1935/live  
プレイパス/ストリームキー：livestream   

ステップ3  
配信をしよう  

その1  
Kagamin2を起動してURLを入れるテキストボックスを空欄にして接続ボタンを押す※IM状態が待機中になれば成功  

その2  
tsukasa.batを実行する

その3  
OBSを起動して配信開始※IM状態が正常になれば成功  

その4  
http://127.0.0.1:8080/ のURLで配信が再生できます。  

WMPと古いVLCプレイヤーでカクつく問題  
最新のVLCはカクつくことはありませんがWMPと古いVLCだとBフレームを使うとカクつくことがあります  

OBS Studioの対処法は「設定」の「出力」の所で設定をします  
「エンコーダ」が「x264」で「出力モード」が「基本」の時は「高度なエンコーダの設定を有効にする」にチェックして「エンコーダのカスタム設定」で「bframes=0」を指定して下さい  
「エンコーダ」が「x264」で「出力モード」が「詳細」の時は「x264オプション」で「bframes=0」を指定して下さい  
「エンコーダ」が「Quick Sync」の時は「出力モード」を「詳細」にして「プロファイル」で「baseline」を指定して下さい  
「エンコーダ」が「NVENC」の時は「出力モード」を「詳細」にして「B-フレーム」で「0」を指定して下さい  


OBS Classicの対処法は「設定」の「エンコード」の所で「エンコーダー」によって違った設定をします  

「エンコーダー」が「Quick Sync」の時は「設定」の「詳細設定」にある「カスタム Quick Sync エンコーダー設定」にチェックして「bframes=0」を指定して下さい  
「エンコーダー」が「NVENC」の時は「設定」の「エンコード」にある「CBRを有効にする」にチェックして下さい  

OBSを使わずffmpegで配信してる時の対処法は「-bf 0」をコマンドに追加するだけです  

OBSを使わないffmpegとKagamin2を使った配信方法※上級者向け  

※video="動画デバイス":audio="音声デバイス"は自分にあったものを入力して下さい  
ffmpegで使えるデバイスの一覧を出力させるコマンドです  
ffmpeg -list_devices true -f dshow -i dummy 2> dshow.txt  

H264+AACの配信方法  
ffmpeg -rtbufsize 100M -f dshow -itsoffset 300 -video_size 640x480 -framerate ntsc -i video="動画デバイス":audio="音声デバイス" -c:v libx264 -tag:v H264 -flags:v -global_header -preset ultrafast -b:v 1000k -maxrate 1000k -bufsize 1000k -c:a aac -b:a 128k -f asf_stream -copyts -start_at_zero -map a -map v - | tsukasa http://127.0.0.1:8080/  

-tag:v H264 -flags:v -global_headerが無いとWMPで再生できません  
-b:vは動画のビットレートです。-maxrateと-bufsizeも-b:vと同じ値に設定します。これを設定しないとビットレートが暴走します。  
-b:aは音声のビットレートです。-video_sizeは解像度です。-framerateはfpsです。  
ハードウェアエンコードしたい場合はlibx264の代わりにh264_amfかh264_nvencかh264_qsvをお使いください。  

H264+AAC以外の配信方法  

Windows10だとhttptとhttpuはH264とAAC以外にもHEVCとVP9とVP8とOpusを再生出来ます  
ただしHEVCの場合は下のURLのコーデックをインストールする必要があります  
https://www.microsoft.com/ja-jp/store/p/hevc-video-extension/9n4wgh0z6vhq

Windows10未満でもWMPとかpcwmpとかPeerstPlayerならWMV-Codec-PackをインストールすればHEVCを再生出来ます  
PCRPlayerならLAVFiltersをインストールすればHEVCとVP9とVP8を再生出来ます  
VLCならHEVCとVP9とVP8を再生出来ます  
mpvはVP9とVP8を再生出来ます  

HEVC+Opusの配信方法  
ffmpeg -rtbufsize 100M -f dshow -itsoffset 300 -video_size 640x480 -framerate ntsc -i video="動画デバイス":audio="音声デバイス" -c:v libx265 -tag:v HEVC -flags:v -global_header -x265-params bframes=0 -preset ultrafast -b:v 1000k -maxrate 1000k -bufsize 1000k -c:a libopus -tag:a 0x704F -b:a 128k -f asf_stream -copyts -start_at_zero -map a -map v - | tsukasa http://127.0.0.1:8080/

-tag:v HEVC -flags:v -global_headerが無いとWMPで再生できません  
libx265の場合は-x265-params bframes=0が無いとhttptとhttpuで再生した時にカクつきます  
-b:vは動画のビットレートです。-maxrateと-bufsizeも-b:vと同じ値に設定します。これを設定しないとビットレートが暴走します。  
-b:aは音声のビットレートです。-video_sizeは解像度です。-framerateはfpsです。  
ハードウェアエンコードしたい場合はlibx265の代わりにhevc_amfかhevc_nvencかhevc_qsvをお使いください。  

VP9+Opusの配信方法  
ffmpeg -rtbufsize 100M -itsoffset 300 -f dshow -video_size 640x480 -framerate ntsc -i video="動画デバイス":audio="音声デバイス" -c:v libvpx-vp9 -tag:v VP90 -flags:v +global_header -b:v 1000k -maxrate 1000k -bufsize 1000k -c:a libopus -tag:a 0x704F -b:a 128k -f asf_stream -copyts -start_at_zero -map a -map v - | tsukasa http://127.0.0.1:8080/  

-tag:v VP90 -flags:v +global_headerは念のために付けてください  
-b:vは動画のビットレートです。-maxrateと-bufsizeも-b:vと同じ値に設定します。これを設定しないとビットレートが暴走します。  
-b:aは音声のビットレートです。-video_sizeは解像度です。-framerateはfpsです。  

VP8+Opusの配信方法  
ffmpeg -rtbufsize 100M -itsoffset 300 -f dshow -video_size 640x480 -framerate ntsc -i video="動画デバイス":audio="音声デバイス" -c:v libvpx -tag:v VP80 -flags:v +global_header -b:v 1000k -maxrate 1000k -bufsize 1000k -c:a libopus -tag:a 0x704F -b:a 128k -f asf_stream -copyts -start_at_zero -map a -map v - | tsukasa http://127.0.0.1:8080/  

-tag:v VP80 -flags:v +global_headerは念のために付けてください  
-b:vは動画のビットレートです。-maxrateと-bufsizeも-b:vと同じ値に設定します。これを設定しないとビットレートが暴走します。  
-b:aは音声のビットレートです。-video_sizeは解像度です。-framerateはfpsです。  

技術的な情報  
WMPでMMSプロトコルを使用した配信はURLをhttpt:// かhttpu:// にすればMediaFoundationで再生出来ます  
WMPでMMSプロトコルを使用した配信はLAVFiltersをインストールしてURLをmmsh:// にすればDirectShowで再生出来ます※ただし音ズレします  
WMPを使わないでDirectShowを直接扱うプレイヤーを作ればMMSプロトコルでDirectShowで再生出来ます  
WMPでMMSプロトコルを使用した配信を再生したい場合はDMOかVFWかACMのコーデックが必要です  
WMPでMMSプロトコルを使用した配信をVFWで再生するにはICM_DECOMPRESSEX系の命令に対応する必要があります  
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
AAC    0x00FF  
MP3    0x0055  

参考  
https://github.com/FFmpeg/FFmpeg/blob/master/libavformat/riff.c  
https://github.com/videolan/vlc/blob/master/include/vlc_codecs.h  
https://github.com/videolan/vlc/blob/master/include/vlc_fourcc.h  
https://github.com/videolan/vlc/blob/master/src/misc/fourcc_list.h  
https://msdn.microsoft.com/ja-jp/library/windows/desktop/aa370819(v=vs.85).aspx  
https://msdn.microsoft.com/ja-jp/library/windows/desktop/aa372553(v=vs.85).aspx  
C:\Program Files (x86)\Windows Kits\10\Include\version\um\mfapi.h  
C:\Program Files (x86)\Windows Kits\10\Include\version\shared\mmreg.h  

他に開発の役に立ちそうな資料  
http://www.ernzo.com/blogs/mpeg4-dmo  
https://bitbucket.org/kazssym/mp2enc/  
